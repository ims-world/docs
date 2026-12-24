---
title: "Politique de sauvegarde"
description: "Ce qui est sauvegardé, où, quand et avec quelle rétention ; ce qui ne l'est pas ; comment sauvegarder à la main avant une intervention."
icon: "shield-check"
iconType: "duotone"
last_reviewed: "2026-11-08"
---

## Principes

- Les invités sont sauvegardés au niveau de l'hyperviseur par le [PBS](/infrastructure/ims-pbs) : système, configuration et volumes Docker compris. Aucune application ne gère sa propre sauvegarde.
- Un pool Proxmox, `backup`, désigne les machines sauvegardées. Un seul job, sans restriction de nœud, sauvegarde tout le pool. Ajouter une machine revient à l'ajouter au pool ([ADR-014](/history/adr/adr-014-sauvegarde-par-pool-unique)).
- Le NAS et le PBS ne sont pas dans le pool : le datastore est sur le NAS et géré par le PBS, ils ne peuvent pas se sauvegarder eux-mêmes.
- Les échecs sont notifiés sur Ntfy, par Proxmox VE et par le PBS. Une sauvegarde qui n'a pas lieu est signalée par [Grafana](/services/monitoring#alertes).

## Couverture

| Machine | Sauvegarde | Restauration |
| --- | --- | --- |
| VM 104 `ims-coolify` | Pool `backup`, chaque nuit | Depuis le PBS |
| LXC 105 worker Coolify | Pool `backup`, chaque nuit | Depuis le PBS |
| VM 106 Home Assistant | Pool `backup`, chaque nuit | Depuis le PBS |
| VM 102 Windows | Pool `backup`, chaque nuit (depuis le 01/11/2026) | Depuis le PBS |
| VM 107 `lab-elo` | Pool `backup`, chaque nuit (depuis le 03/11/2026), y compris éteinte | Depuis le PBS |
| LXC 103 `ims-pbs` | Locale, chaque nuit sur le stockage `local` du nœud | Archive locale, ou réinstallation et rattachement du datastore |
| LXC 100 `ims-nas` | Manuelle, avant intervention | Ou recréation à l'identique |
| Nœuds `pve` et `pve-macmini` | Aucune | Réinstallation |

`just backup-list` affiche l'état réel du pool.

### Fichiers des applications

Depuis le 15/12/2026, le NAS envoie chaque nuit à 01:00 une sauvegarde de fichiers au PBS (`proxmox-backup-client`, groupe `host/ims-nas` dans `pve-ssd`), répliquée ensuite sur le DH2300 :

| Archive | Dossier | Exclusions |
| --- | --- | --- |
| `immich.pxar` | `/mnt/storage-hot/immich-data` | `thumbs/`, `encoded-video/` (régénérés par Immich) |
| `paperless.pxar` | `/mnt/storage-hot/paperless` | — |
| `forgejo.pxar` | `/mnt/storage-hot/forgejo-data` | — |

Les bases de données de ces applications sont sur la VM 104, sauvegardée avec le pool.

Au 23/12/2026, seule l'archive `immich.pxar` contient des données (349 Gio). `paperless.pxar` ne contient qu'un fichier : Paperless-ngx n'a presque aucun document. `forgejo.pxar` est vide : le dossier l'est, et aucun conteneur Forgejo ne tourne. Le journal de `sauvegarde-fichiers` donne la taille de chaque archive (`had to backup <x> of <total>`).

Chaque nuit, le PBS journalise trois `TASK ERROR: connection error: not connected`, une par archive. Elles ne viennent pas de la sauvegarde, toujours terminée sans erreur, mais des tâches de lecture (`reader`) ouvertes sur le snapshot de la veille : en mode `metadata`, le client y lit l'index des métadonnées (`.mpxar.didx`) pour ne renvoyer que les fichiers modifiés, puis coupe la connexion sans fermer la session. Le PBS classe alors la lecture en erreur. Ces lignes sont exclues des compteurs d'échecs de Grafana ; le journal du tableau « Sauvegardes » les montre toujours. Détail de la mise en place dans [ims-nas](/infrastructure/ims-nas#sauvegarde-et-reprise).

### Ce qui n'est pas sauvegardé

| Données | Emplacement | Conséquence d'une perte |
| --- | --- | --- |
| Médiathèque HomeFlix | HDD du NAS | Se retélécharge |
| Originaux PhotoPrism, rushs Insta360 et DJI | Dossier `rushs` du [DH2300](/infrastructure/ims-dh2300) (depuis le 16/12/2026) | Perte définitive : risque accepté (données non critiques, pas de disque pour une seconde copie) |
| Dossier `commun` du [DH2300](/infrastructure/ims-dh2300) | HDD 4 To du DH2300 | Instantanés quotidiens (14 jours) dans le même disque : perte définitive si le disque lâche |

### Copies des sauvegardes PBS

Le datastore principal `pve-ssd` est sur le SSD du NAS, dans le même boîtier que les invités qu'il protège. Depuis le 15/12/2026, une synchronisation PBS en copie chaque nuit le contenu dans `pve-replique`, sur le [NAS DH2300](/infrastructure/ims-dh2300) : la perte du SSD ou du MS-01 laisse une copie sur une autre machine. Les deux copies restent dans le même logement ; la copie hors site et la protection des données du NAS sont suivies dans la [feuille de route](/roadmap).

## Planification

| Heure | Tâche | Où |
| --- | --- | --- |
| 02:00 chaque jour | Sauvegarde du pool `backup`, mode snapshot | Proxmox VE (**Datacenter → Backup**) |
| 03:00 chaque jour | Sauvegarde locale de LXC 103, mode snapshot, 4 sauvegardes conservées | Proxmox VE, stockage `local` |
| Chaque jour | Élagage : 7 quotidiennes, 4 hebdomadaires, 3 mensuelles | PBS |
| Samedi 03:00 | Nettoyage des blocs inutilisés | PBS |
| Dimanche 04:00 | Vérification d'intégrité : sauvegardes pas encore vérifiées, et revérification après 30 jours | PBS (**Datastore → Verify Jobs**) |
| 05:00 chaque jour | Copie vers la réplique `pve-replique` (DH2300), puis élagage (6 mensuelles), nettoyage le samedi à 06:00, vérification mensuelle | PBS, détail dans [ims-pbs](/infrastructure/ims-pbs#tâches-planifiées) |

La rétention est portée par le PBS, pas par le job Proxmox.

## Mise en place du job

Faite une fois, le 24/10/2026, sur un nœud Proxmox :

```bash
pveum pool add backup --comment "Sauvegarde quotidienne vers le PBS (ims-ops)"
pveum pool modify backup --vms 104,105,106
pvesh create /cluster/backup --schedule 02:00 --storage pbs-coolify --mode snapshot \
  --pool backup --enabled 1 --notes-template '{{guestname}}' \
  --notification-mode notification-system --comment "Pool backup vers PBS (ims-ops)"
```

Le 15/12/2026, le job a été redirigé vers le datastore du SSD : `pvesh set /cluster/backup/<id-job> --storage pbs-ssd`. Dans ims-ops, la variable `backup_storage` suit ce stockage.

Notifications, dans l'interface de Proxmox VE puis du PBS : cible webhook `ntfy` (`POST https://ntfy.ims-world.fr/ims-alerts`, en-tête `Authorization: Bearer {{ secrets.token }}`, secret `token` égal au jeton Ntfy de l'outil), et règle `echecs-ntfy` sur les sévérités `error` et `warning`. Sur le PBS, le datastore est en mode de notification **Notification System**.

## Sauvegarder à la main avant une intervention

<Steps>
  <Step title="Sauvegarder la machine dans le PBS">
    Depuis le poste, avec ims-ops : `just backup-now <nom|vmid>`. Ou dans Proxmox VE : sélectionner la machine, **Backup → Backup now**, stockage `pbs-ssd`. En ligne de commande, depuis le nœud :

    ```bash
    vzdump <vmid> --storage pbs-ssd --mode snapshot
    ```
  </Step>
  <Step title="Pour le NAS : sauvegarde locale">
    `just backup-now ims-nas`, ou depuis `pve` :
    ```bash
    vzdump 100 --mode stop --compress zstd --storage local
    ```
    Les disques de données sont exclus (`backup=0`).
  </Step>
  <Step title="Pour Coolify : exporter aussi sa base et sa clé">
    Depuis la VM 104 :

    ```bash
    mkdir -p ~/sauvegarde-coolify && cd ~/sauvegarde-coolify
    docker exec coolify-db pg_dump -U coolify -d coolify -F c > coolify-$(date +%F).dump
    sudo cp /data/coolify/source/.env coolify-env-$(date +%F)
    ```
    Le fichier `.env` contient la clé d'application : sans elle, une base restaurée ne peut pas déchiffrer les secrets de Coolify.
  </Step>
  <Step title="Pour une base applicative précise">
    ```bash
    # PostgreSQL (Authentik, Immich, Forgejo, Zipline…)
    docker exec -t <conteneur-db> pg_dump -U <utilisateur> -d <base> -F c > <base>-$(date +%F).dump
    # MariaDB (PhotoPrism)
    docker exec -t <conteneur-db> mariadb-dump -u <utilisateur> -p <base> > <base>-$(date +%F).sql
    ```
  </Step>
</Steps>

## Pièges connus

| Symptôme | Cause | Solution |
| --- | --- | --- |
| `wrong content type` en sauvegardant vers `local-lvm` | Un stockage LVM-Thin n'accepte pas les archives | Utiliser `local` (`/var/lib/vz`) |
| `namespace not found` | Le datastore ne répond plus (NFS périmé), ou un namespace inexistant est configuré sur `pbs-ssd` | Vérifier le montage sur le PBS, puis le champ **Namespace** du stockage (vide) |
| Sauvegarde nocturne de la VM 104 longue (plus de 20 minutes) | Volume de blocs modifiés dans la journée (ligne `dirty-bitmap status` du journal vzdump) et débit d'écriture du datastore (sur HDD jusqu'au 15/12/2026) | Identifier les conteneurs qui écrivent le plus (voir [VM Coolify](/infrastructure/vm-coolify#sauvegarde-et-reprise)) ; journal : `grep -E "dirty-bitmap|transferred" /var/log/vzdump/qemu-104.log` sur `pve` |
| `ESTALE: Stale file handle` | Montage NFS du datastore périmé | `umount -l /mnt/pbs-ssd && mount /mnt/pbs-ssd`, puis `systemctl restart proxmox-backup-proxy proxmox-backup` |

## Voir aussi

- [Plan de reprise](/procedures/plan-reprise-activite-pra)
- [ims-pbs](/infrastructure/ims-pbs)
