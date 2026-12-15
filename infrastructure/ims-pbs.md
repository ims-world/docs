---
title: "ims-pbs (LXC 103)"
description: "Proxmox Backup Server du homelab : sauvegardes dédupliquées des invités du pool backup, stockées sur le SSD du NAS."
icon: "shield-halved"
iconType: "duotone"
last_reviewed: "2026-10-25"
---

import { ips } from "/snippets/variables.mdx";

## Fiche

Le PBS reçoit chaque nuit les sauvegardes des invités du pool `backup`. Son datastore principal est sur le SSD du NAS, pas dans le conteneur.

| Propriété | Valeur |
| --- | --- |
| Type | Conteneur LXC privilégié, fonctionnalité `mount=nfs` (montage NFS direct) |
| Nœud et VMID | `pve`, 103 |
| Noms | Proxmox `ims-pbs` · inventaire `ims-pbs` · tailnet `ims-pve-103-pbs` |
| OS | Debian, Proxmox Backup Server |
| CPU et RAM | 2 cœurs · 1 Go |
| Disques | Système local ; datastore sur NFS |
| IP LAN | <code>{ips.pbsLan}</code> ; réseau interne `vmbr1` : `10.10.10.3` |
| IP tailnet | <code>{ips.pbs}</code> |
| Sauvegarde | Hors pool `backup` ; archive locale chaque nuit à 03:00 sur le stockage `local` de `pve` (4 conservées) |
| Statut | En service |

<CardGroup cols={2}>
  <Card color="#3B82F6" title="Interface web (tailnet)" icon="globe" href={`https://${ips.pbs}:8007`}>
    <code>https://{ips.pbs}:8007</code>
  </Card>
  <Card color="#3B82F6" title="Interface web (LAN)" icon="house" href={`https://${ips.pbsLan}:8007`}>
    <code>https://{ips.pbsLan}:8007</code>
  </Card>
</CardGroup>

## Datastore

Deux datastores, montés en NFS depuis le NAS. Depuis le 15/12/2026, la sauvegarde de nuit écrit dans `pve-ssd`. `pve-backups` ne reçoit plus rien : il garde l'historique antérieur et sera retiré après une semaine sans échec.

| Propriété | `pve-ssd` (principal) | `pve-backups` (ancien, à retirer) |
| --- | --- | --- |
| Chemin | `/mnt/pbs-ssd` | `/mnt/pbs-datastore` |
| Source | `10.10.10.1:/mnt/storage-hot/pbs-datastore` (SSD du NAS) | `10.10.10.1:/mnt/storage/backups` (HDD du NAS) |
| Stockage côté Proxmox VE | `pbs-ssd` | `pbs-coolify` |

Le dossier `pbs-datastore` du SSD appartient à l'UID 34 (`backup` dans le PBS).

```text
# /etc/fstab
10.10.10.1:/mnt/storage-hot/pbs-datastore  /mnt/pbs-ssd        nfs  defaults,nofail,_netdev,vers=3  0 0
10.10.10.1:/mnt/storage/backups            /mnt/pbs-datastore  nfs  defaults,nofail,_netdev,vers=3  0 0
```

<Note>
Le montage reste en NFS v3 : ce choix contournait un problème de MergerFS, retiré depuis. Le retour en v4.2 est possible mais non nécessaire.
</Note>

## Tâches planifiées

La sauvegarde est lancée par Proxmox VE ; l'entretien des datastores est fait par le PBS, avec les mêmes réglages pour les deux.

<Steps>
  <Step title="Sauvegarde du pool backup, chaque jour à 02:00">
    Lancée par Proxmox VE (**Datacenter → Backup**). Voir la [politique de sauvegarde](/procedures/politique-sauvegardes).
  </Step>
  <Step title="Élagage, chaque jour">
    Conserve 7 sauvegardes quotidiennes, 4 hebdomadaires et 3 mensuelles.
  </Step>
  <Step title="Nettoyage, le samedi à 03:00">
    Libère les blocs qui ne sont plus référencés (garbage collection).
  </Step>
  <Step title="Vérification, le dimanche à 04:00">
    Relit les blocs pour détecter une corruption silencieuse.
  </Step>
</Steps>

Les échecs sont notifiés sur Ntfy, depuis Proxmox VE et depuis le PBS (mode de notification du datastore : **Notification System**).

## Particularités

Ce qui distingue ce conteneur des autres hôtes du parc.

- Le PBS ne sauvegarde ni le NAS ni lui-même : il en dépend pour fonctionner.
- DNS `9.9.9.9` déclaré dans Proxmox ; Tailscale sans le DNS du tailnet (corrigé le 10/11/2026, [incident](/history/incidents/2026-11-10-dns-worker-105)).
- Le stockage `pbs-ssd` se connecte encore avec `root@pam`. Le remplacement par un utilisateur PBS limité à la sauvegarde est suivi dans la [feuille de route](/roadmap).
- Administrer le PBS en SSH (<code>ssh cmolotkoff@{ips.pbsLan}</code>). Dans un shell ouvert par `pct enter 103`, les binaires Proxmox (`proxmox-backup-manager`, `proxmox-tape`) refusent de démarrer avec `cannot execute: required file not found`, alors qu'ils fonctionnent en SSH et par systemd (constaté le 15/12/2026, cause non identifiée).
- En cas d'erreur `namespace not found` ou `ESTALE` à la sauvegarde, le datastore ne répond plus : remonter le partage et redémarrer les services PBS (voir [Dépannage](/procedures/depannage-courant)).
- Écarts au [socle commun](/infrastructure/socle-commun) : envoi Alloy par `10.10.10.2` ; `zfs-mount` et `zfs-share` masqués (le paquet PBS installe ZFS, inutilisable dans un conteneur).

## Sauvegarde et reprise

En cas de perte du conteneur, réinstaller un PBS, remonter le partage NFS et rattacher le datastore existant : les sauvegardes sont sur le NAS, pas dans le conteneur. Voir le [plan de reprise](/procedures/plan-reprise-activite-pra).

## Supervision

Agent Alloy, collecteur `hwmon` désactivé. Notifications PBS sur Ntfy.

## Voir aussi

<CardGroup cols={2}>
  <Card color="#8B5CF6" title="ims-nas" icon="hard-drive" href="/infrastructure/ims-nas">Partages NFS et SMB.</Card>
  <Card color="#DC2626" title="Incident du 23/10/2026" icon="triangle-exclamation" href="/history/incidents/2026-10-23-estale-nfs-mergerfs-backups-et-homeflix">Sauvegardes en échec par ESTALE.</Card>
</CardGroup>
