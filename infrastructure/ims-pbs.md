---
title: "ims-pbs (LXC 103)"
description: "Proxmox Backup Server du homelab : sauvegardes dédupliquées des invités du pool backup, stockées sur le SSD du NAS et répliquées sur le NAS DH2300."
icon: "shield-halved"
iconType: "duotone"
last_reviewed: "2026-10-25"
---

import { ips } from "/snippets/variables.mdx";

## Fiche

Le PBS reçoit chaque nuit les sauvegardes des invités du pool `backup`. Son datastore principal est sur le SSD du NAS, pas dans le conteneur ; une réplique est copiée chaque nuit sur le [NAS DH2300](/infrastructure/ims-dh2300).

| Propriété | Valeur |
| --- | --- |
| Type | Conteneur LXC privilégié, fonctionnalité `mount=nfs` (montage NFS direct) |
| Nœud et VMID | `pve`, 103 |
| Noms | Proxmox `ims-pbs` · inventaire `ims-pbs` · tailnet `ims-pve-103-pbs` |
| OS | Debian 13, Proxmox Backup Server 4 (depuis le 15/12/2026) |
| CPU et RAM | 2 cœurs · 1 Go |
| Disques | Système local de 16 Go ; datastores sur NFS |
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

## Datastores

Deux datastores, montés en NFS. Les sauvegardes arrivent dans `pve-ssd` ; `pve-replique` en reçoit une copie chaque nuit par une synchronisation locale. Jusqu'au 15/12/2026, le datastore `pve-backups` était sur le HDD (`/mnt/storage/backups`, stockage `pbs-coolify`) ; son historique a été recopié dans `pve-ssd` avant son retrait.

| Propriété | Principal | Réplique |
| --- | --- | --- |
| Nom | `pve-ssd` | `pve-replique` |
| Chemin | `/mnt/pbs-ssd` | `/mnt/pbs-replique/datastore` (montage sur `/mnt/pbs-replique`) |
| Source | `10.10.10.1:/mnt/storage-hot/pbs-datastore` (SSD du NAS) | `192.168.1.53:/volume2/pbs-replique` (HDD 2 To du [DH2300](/infrastructure/ims-dh2300)) |
| Stockage côté Proxmox VE | `pbs-ssd` (cible du job de nuit) | `pbs-replique` (restauration seule, aucun job ne l'utilise) |

Les deux dossiers appartiennent à l'UID 34 (`backup` dans le PBS).

Le datastore de la réplique est dans un sous-dossier, pas à la racine du partage : UGOS réapplique à tout moment ses propres droits sur la racine d'un dossier partagé (mode `0`), ce qui empêche `backup` d'y écrire ses verrous. La première synchronisation a échoué ainsi le 15/12/2026 (`Permission denied` sur les verrous et les chunks) ; le contenu a été déplacé dans `datastore/` et le chemin corrigé dans `/etc/proxmox-backup/datastore.cfg`.

```text
# /etc/fstab
10.10.10.1:/mnt/storage-hot/pbs-datastore  /mnt/pbs-ssd       nfs  defaults,nofail,_netdev,vers=3  0 0
192.168.1.53:/volume2/pbs-replique         /mnt/pbs-replique  nfs  defaults,nofail,_netdev,vers=3  0 0
```

<Note>
Le montage de `pve-ssd` reste en NFS v3 : ce choix contournait un problème de MergerFS, retiré depuis. Le retour en v4.2 est possible mais non nécessaire. Celui de `pve-replique` est en v3, la version la plus récente proposée par UGOS.
</Note>

## Tâches planifiées

La sauvegarde est lancée par Proxmox VE ; la réplique et l'entretien des datastores sont faits par le PBS.

| Heure | Tâche | Datastore |
| --- | --- | --- |
| 02:00 chaque jour | Sauvegarde du pool `backup`, lancée par Proxmox VE (**Datacenter → Backup**, voir la [politique de sauvegarde](/procedures/politique-sauvegardes)) | `pve-ssd` |
| Chaque jour | Élagage `elagage-ssd` : 7 quotidiennes, 4 hebdomadaires, 3 mensuelles | `pve-ssd` |
| Samedi 03:00 | Nettoyage des blocs non référencés (garbage collection) | `pve-ssd` |
| Dimanche 04:00 | Vérification `verif-ssd` : nouvelles sauvegardes, et revérification après 30 jours | `pve-ssd` |
| 05:00 chaque jour | Synchronisation locale `replique-dh2300`, de `pve-ssd` vers `pve-replique`, sans suppression des sauvegardes disparues de la source | `pve-replique` |
| Chaque jour | Élagage `elagage-replique` : 7 quotidiennes, 4 hebdomadaires, 6 mensuelles | `pve-replique` |
| Samedi 06:00 | Nettoyage des blocs non référencés | `pve-replique` |
| Chaque mois | Vérification `verif-replique` : nouvelles sauvegardes, et revérification après 60 jours | `pve-replique` |

La réplique garde 6 sauvegardes mensuelles au lieu de 3 : elle sert aussi d'historique plus long.

Les échecs sont notifiés sur Ntfy, depuis Proxmox VE et depuis le PBS (mode de notification du datastore : **Notification System**).

## Particularités

Ce qui distingue ce conteneur des autres hôtes du parc.

- Le PBS ne sauvegarde ni le NAS ni lui-même : il en dépend pour fonctionner.
- DNS `9.9.9.9` déclaré dans Proxmox ; Tailscale sans le DNS du tailnet (corrigé le 10/11/2026, [incident](/history/incidents/2026-11-10-dns-worker-105)).
- Les stockages `pbs-ssd` et `pbs-replique` se connectent encore avec `root@pam`. Le remplacement par un utilisateur PBS limité à la sauvegarde est suivi dans la [feuille de route](/roadmap).
- Administrer le PBS en SSH (<code>ssh cmolotkoff@{ips.pbsLan}</code>). Dans un shell ouvert par `pct enter 103`, les binaires Proxmox (`proxmox-backup-manager`, `proxmox-tape`) refusent de démarrer avec `cannot execute: required file not found`, alors qu'ils fonctionnent en SSH et par systemd. Le défaut touche aussi `pct exec`, persiste après le passage en Debian 13 et vient donc de l'hôte (constaté le 15/12/2026, cause non identifiée).
- En cas d'erreur `namespace not found` ou `ESTALE` à la sauvegarde, le datastore ne répond plus : remonter le partage et redémarrer les services PBS (voir [Dépannage](/procedures/depannage-courant)).
- Écarts au [socle commun](/infrastructure/socle-commun) : envoi Alloy par `10.10.10.2` ; `zfs-mount`, `zfs-share` et `zfs-zed` masqués (le paquet PBS installe ZFS, inutilisable dans un conteneur ; `zfs-zed` est arrivé avec PBS 4.2 et échouait depuis le 15/12/2026).

## Sauvegarde et reprise

En cas de perte du conteneur, réinstaller un PBS, remonter les partages NFS et rattacher les datastores existants : les sauvegardes sont sur les NAS, pas dans le conteneur. Si le SSD du NAS est perdu, restaurer depuis le stockage `pbs-replique`. Voir le [plan de reprise](/procedures/plan-reprise-activite-pra).

## Supervision

Agent Alloy, collecteur `hwmon` désactivé. Notifications PBS sur Ntfy.

## Voir aussi

<CardGroup cols={2}>
  <Card color="#8B5CF6" title="ims-nas" icon="hard-drive" href="/infrastructure/ims-nas">Partages NFS et SMB.</Card>
  <Card color="#8B5CF6" title="ims-dh2300" icon="hard-drive" href="/infrastructure/ims-dh2300">NAS de la réplique.</Card>
  <Card color="#DC2626" title="Incident du 23/10/2026" icon="triangle-exclamation" href="/history/incidents/2026-10-23-estale-nfs-mergerfs-backups-et-homeflix">Sauvegardes en échec par ESTALE.</Card>
</CardGroup>
