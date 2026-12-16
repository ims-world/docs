---
title: "ims-dh2300 (NAS UGREEN)"
description: "NAS UGREEN DH2300 sous UGOS : partages de fichiers du foyer et réplique des sauvegardes PBS."
icon: "hard-drive"
iconType: "duotone"
last_reviewed: "2026-12-15"
---

import { ips, domains } from "/snippets/variables.mdx";

## Rôle

Boîtier NAS distinct du MS-01. Il porte les fichiers partagés du foyer, ouverts facilement depuis Windows, macOS, un navigateur ou un iPad, et la seconde copie des sauvegardes PBS. Une panne du MS-01 ou de son SSD laisse ainsi une copie des sauvegardes sur une autre machine.

## Fiche

| Propriété | Valeur |
| --- | --- |
| Type | Machine physique, UGREEN NASync DH2300 (2 baies) |
| Nœud et VMID | — |
| Noms | système `ims-dh2300` ; hors inventaire ims-ops (appliance) |
| OS | UGOS 1.22.1.0022 |
| Disques | HDD 4 To (Volume 1, Btrfs) · HDD 2 To (Volume 2, ext4) ; pas de RAID |
| IP LAN | <code>{ips.dh2300Lan}</code> (fixe, passerelle `192.168.1.254`, DNS `1.1.1.1` et `1.0.0.1`) |
| IP tailnet | — (joint par le routeur de sous-réseau `pve`) |
| Sauvegarde | Instantanés Btrfs du dossier `commun` ; aucune copie hors du boîtier |
| Statut | En service depuis le 15/12/2026 |

<CardGroup cols={2}>
  <Card color="#3B82F6" title="Interface web (tailnet)" icon="globe" href={`https://${domains.dh2300}`}>
    <code>https://{domains.dh2300}</code>
  </Card>
  <Card color="#3B82F6" title="Interface web (LAN)" icon="house" href={`http://${ips.dh2300Lan}:9999`}>
    <code>http://{ips.dh2300Lan}:9999</code>
  </Card>
</CardGroup>

## Volumes et dossiers partagés

| Volume | Système de fichiers | Dossier partagé | Usage |
| --- | --- | --- | --- |
| Volume 1 (4 To) | Btrfs | `commun` | Fichiers du foyer, en SMB. Corbeille activée, réservée aux administrateurs ; sous-dossiers masqués aux comptes sans droit |
| Volume 1 (4 To) | Btrfs | `rushs` | Originaux et métadonnées de [PhotoPrism](/services/photoprism) (`photoprism/`), vidéos Insta360 (`insta360/`) et DJI. Pas de corbeille ; non sauvegardé, risque accepté |
| Volume 2 (2 To) | ext4 | `pbs-replique` | Datastore `pve-replique` du [PBS](/infrastructure/ims-pbs#datastores), en NFS. Masqué dans « Réseau », sans corbeille ni instantané |

Le Volume 1 est en Btrfs pour les instantanés de l'app **Instantané** (UGOS ne les propose que sur Btrfs). Le Volume 2 reste en ext4 : le PBS déduplique et vérifie lui-même ses données.

Les dossiers partagés se gèrent dans l'app **Fichiers** (clic droit sur le dossier, **Propriétés** : permissions, permissions NFS), pas dans le Panneau de configuration.

## Partages

| Protocole | Cible | Règle |
| --- | --- | --- |
| SMB | `commun` | Comptes UGOS ; <code>smb://{ips.dh2300Lan}</code> sur le LAN, `smb://smb-nas.ims-world.fr` depuis le tailnet |
| NFS (v3 au plus) | `/volume1/rushs` | Client <code>{ips.coolifyLan}</code> seul (VM 104, montage `/mnt/dh2300-rushs`), lecture et écriture, aucun mappage, asynchrone |
| NFS (v3 au plus) | `/volume2/pbs-replique` | Client <code>{ips.pbsLan}</code> seul, lecture et écriture, aucun mappage (no_root_squash), asynchrone, port privilégié |

UGOS gère lui-même les droits de la racine d'un dossier partagé et les réapplique à tout moment (mode `0`, puis `777`) : un `chmod` depuis le client ne tient pas. Le datastore PBS est donc dans le sous-dossier `pbs-replique/datastore`, qui appartient à l'UID 34 (`backup` du PBS) et que UGOS ne modifie pas.

## Instantanés

App **Instantané**, dossier `commun` : un instantané par jour à 01:00, conservé 14 jours. Aucun instantané sur `pbs-replique`.

## Accès à distance

Rien n'est installé sur le NAS pour l'accès à distance, et rien n'est ouvert sur la Bbox.

| Usage | Chemin |
| --- | --- |
| Interface web | <code>https://{domains.dh2300}</code> : Traefik (VM 104) avec le middleware `vpn-only`, vers <code>http://{ips.dh2300Lan}:9999</code>. Enregistrement `extra_records` vers <code>{ips.coolify}</code> |
| SMB | `smb://smb-nas.ims-world.fr` : enregistrement `extra_records` vers <code>{ips.dh2300Lan}</code>, joint par la route `192.168.1.53/32` annoncée par `pve` ([Headscale](/reseau/headscale-headplane#routeur-de-sous-réseau)) |

`nas.ims-world.fr` ne sert que le web : Traefik ne relaie pas le port SMB (445). Sur macOS, l'option **Use Tailscale subnets** doit être active.

## Particularités

- **Cloud UGREEN coupé, internet conservé** : UGREENlink, DDNS, WebFind et le programme d'amélioration (télémétrie) sont désactivés ; le NAS garde l'accès à internet pour ses mises à jour.
- Pas de RAID : la capacité des deux disques ne le permet pas. La perte d'un disque fait perdre son volume.
- Hors gestion ims-ops : appliance administrée par son interface web, déclarée en commentaire dans `inventory/hosts.yml`. L'agent de supervision est installé à la main ([Supervision](#supervision)).
- Pas de Docker : UGREEN ne le prend pas en charge sur ce modèle.

## Sauvegarde et reprise

| Perte | Effet | Reprise |
| --- | --- | --- |
| Disque de 4 To | Dossiers `commun` et `rushs` perdus, instantanés compris ; PhotoPrism vide | Aucune copie de `commun` aujourd'hui (sauvegarde vers le MS-01 à mettre en place) ; `rushs` : perte acceptée |
| Disque de 2 To | Réplique PBS perdue ; le datastore principal `pve-ssd` reste intact | Remplacer le disque, recréer `pbs-replique` et sa règle NFS, recréer le datastore `pve-replique` et relancer la synchronisation |
| Boîtier | Les deux volumes inaccessibles | Idem, sur un nouveau boîtier |

## Supervision

Agent Alloy installé hors ims-ops depuis le 16/12/2026. Il envoie métriques et journal systemd à la VM 104 (`192.168.1.52`) sous l'étiquette `ims-dh2300`.

| Élément | Réglage |
| --- | --- |
| Agent | Service `alloy`, compte temporaire sans droits root, mémoire plafonnée à 700 Mo, tampon en mémoire (`/run/alloy`). Aucun port ouvert sur le LAN |
| SMART | Minuterie `smartmon.timer`, toutes les 5 minutes, avec le [script des nœuds](/services/monitoring#smart) ; un disque en veille n'est pas réveillé |
| Volumes | Images système d'UGOS (squashfs, toujours pleines à 100 %) exclues de la collecte |
| Kit d'installation | `~/supervision` du compte administrateur, sur le Volume 1 : binaire, configuration, unités systemd et `install.sh` |

Tableaux [Grafana](/services/monitoring#tableaux-de-bord) : Accueil, Disques, Système et Journaux. Une sonde [Uptime Kuma](/services/uptime-kuma) vérifie aussi le port de l'interface web, indépendamment de l'agent.

### Réinstaller l'agent

Une mise à jour d'UGOS peut effacer l'agent ; l'alerte « Host down » le signale. Activer SSH dans **Panneau de configuration → Terminal**, puis relancer le script, qui répare aussi une installation incomplète :

```bash
ssh -t <compte>@192.168.1.53 'sudo bash ~/supervision/install.sh'
```

L'option `--remove` retire l'agent et le relevé SMART. SSH ne sert pas à la supervision : il peut rester désactivé le reste du temps.

## Voir aussi

<CardGroup cols={2}>
  <Card color="#8B5CF6" title="ims-pbs" icon="shield-halved" href="/infrastructure/ims-pbs">Datastores et synchronisation vers la réplique.</Card>
  <Card color="#8B5CF6" title="Politique de sauvegarde" icon="shield-check" href="/procedures/politique-sauvegardes">Couverture et planification.</Card>
</CardGroup>
