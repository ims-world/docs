---
title: "Supervision (Grafana, Prometheus, Loki)"
description: "Métriques, journaux et alertes du homelab : agents Alloy sur chaque hôte, stockage dans Prometheus et Loki, tableaux de bord et alertes dans Grafana."
icon: "chart-line"
iconType: "duotone"
last_reviewed: "2026-11-08"
app_version: "v13.4.0"
---

## Accès

Grafana n'est joignable que depuis le tailnet, avec connexion Authentik.

<CardGroup cols={2}>
  <Card color="#16A34A" title="Grafana" icon="chart-line" href="https://monitoring.ims-world.fr">
    Tableaux de bord, exploration des journaux, règles d'alerte.
  </Card>
</CardGroup>

```bash
# Depuis la VM 104
cd /data/coolify/services/rrw19kmye6gng961igtzqpgw/ && docker compose logs -f --tail=100
# Sur un hôte
sudo systemctl status alloy
```

## Fiche

| Propriété | Valeur |
| --- | --- |
| Domaine | `monitoring.ims-world.fr` |
| Accès | Tailnet ; OIDC Authentik |
| Hôte | VM 104 |
| Coolify | UUID `rrw19kmye6gng961igtzqpgw`, chemin `/data/coolify/services/rrw19kmye6gng961igtzqpgw/` |
| Image | Grafana `13.4.0`, Loki `3.7.11`, Prometheus `v3.17.0` ; agents Alloy `1.18.1` |
| Données | Base Prometheus (rétention 1 an), Loki (30 jours), sur le disque local de la VM 104 |
| Sauvegarde | Avec la VM 104 |
| Supervision | Sonde Uptime Kuma sur Grafana |
| Mise en service | Août 2026 |

## Fonctionnement

Les agents poussent métriques et journaux ; Prometheus lit lui-même quelques sources ; Grafana affiche et alerte.

```mermaid
flowchart LR
  agents[Agents Alloy<br/>hôtes gérés] -->|écriture distante| prom[Prometheus<br/>9090]
  agents -->|journaux| loki[Loki<br/>3100]
  prom -->|lecture| kuma[Uptime Kuma<br/>/metrics]
  prom -->|lecture| traefik[Traefik<br/>:8080]
  prom -->|lecture| homeflix[Exporters HomeFlix<br/>qBittorrent, Jellyfin]
  prom --> grafana[Grafana]
  loki --> grafana
  grafana -->|alertes| ntfy[Ntfy]
  grafana -->|alertes| bark[Bark]
  class agents hote
  class prom,loki,grafana,kuma,traefik,homeflix,ntfy,bark service
  classDef hote fill:#e6eef6,stroke:#2f5d8a,color:#1b2129
  classDef service fill:#e8f3eb,stroke:#2e6b3f,color:#1b2129
```

<CardGroup cols={2}>
  <Card color="#16A34A" title="Agents Alloy" icon="satellite-dish">
    Envoi par écriture distante. Un agent par hôte géré, installé par ims-ops ; celui du [DH2300](/infrastructure/ims-dh2300#supervision) est installé à la main. Destination `10.10.10.2` pour le NAS, le PBS et la VM 104, `192.168.1.52` pour les autres ; jamais par le tailnet.
  </Card>
  <Card color="#16A34A" title="Uptime Kuma" icon="heart-pulse">
    Lu par Prometheus sur `/metrics`, avec authentification ; clé dans `config/uptime-kuma-api-key.txt`, montée en lecture seule.
  </Card>
  <Card color="#16A34A" title="Traefik" icon="route">
    Lu par Prometheus sur `coolify-proxy:8080`.
  </Card>
  <Card color="#16A34A" title="Exporters HomeFlix" icon="film">
    qBittorrent et Jellyfin, lus par Prometheus ([détail](#exporters-homeflix)).
  </Card>
  <Card color="#8B5CF6" title="SMART des disques" icon="hard-drive">
    Fichier texte lu par Alloy, écrit par `smartmon.sh` toutes les 5 minutes sur les deux nœuds et le DH2300.
  </Card>
</CardGroup>

Les collecteurs propres à certains hôtes (Docker, Traefik, SMART, `hwmon` désactivé dans les conteneurs) sont décrits dans le [socle commun](/infrastructure/socle-commun#supervision).

### SMART

```bash
# /etc/cron.d/smartmon (nœuds pve et pve-macmini)
*/5 * * * * root /usr/local/bin/smartmon.sh > /var/lib/node_exporter/textfile_collector/smartmon.prom.$$ && mv /var/lib/node_exporter/textfile_collector/smartmon.prom.$$ /var/lib/node_exporter/textfile_collector/smartmon.prom
```

Sur le DH2300, une minuterie systemd remplace cette tâche cron. Le script utilise `smartctl -n standby` : un disque en veille n'est pas réveillé (`smartmon_device_active = 0`), ce qui respecte la mise en veille du HDD après 30 minutes.

### Exporters HomeFlix

Deux conteneurs traduisent les API de qBittorrent et de Jellyfin en métriques. Chacun est dans la ressource Coolify de l'application qu'il mesure ([HomeFlix](/services/homeflix)), sans port publié, domaine ni routeur Traefik.

| Job Prometheus | Cible | Intervalle | Clé d'API (variable Coolify) | Mesures |
| --- | --- | --- | --- | --- |
| `qbittorrent` | `qbittorrent-exporter-hnvmipjmlpu1cn8zqxmccskr:8090` | 60 s | `QBITTORRENT_API_KEY` | `qbittorrent_*` : débits, volumes, ratio, état des torrents, détail par torrent |
| `jellyfin` | `jellyfin-exporter-vbz6zfdlioijpbuegfpjsr69:9594` | 30 s | `JELLYFIN_TOKEN` | `jellyfin_*` : lectures en cours, transcodage, sessions, taille de la médiathèque |

- **Trackers** : `ENABLE_TRACKER=false` doit rester en place. L'étiquette `url` de ces métriques contient les clés personnelles (passkeys) des trackers privés.
- **Adresses IP** : les étiquettes `ip_address` et `last_access` de Jellyfin sont retirées avant stockage (`labeldrop`).
- **Vie privée** : noms d'utilisateurs et titres regardés sont conservés un an, comme toutes les métriques.
- **Détail par torrent** : la seule étiquette est le nom. Les copies de cross-seed portent le même nom : l'exporter en remonte une seule, pas toujours la même, et la valeur varie d'un relevé à l'autre. Prendre un maximum sur 30 minutes (`max_over_time`) ; les totaux `qbittorrent_global_*` restent justes.
- **Images par seconde** : `jellyfin_transcoding_session_framerate` valait 0 pendant un transcodage réel ; ne pas s'y fier.

## Tableaux de bord

Les tableaux sont dans le dossier Grafana `default`. « Accueil — IMS-WORLD » est la page d'accueil de Grafana ; une barre de liens commune relie les tableaux maison entre eux.

| Tableau | Source | Contenu |
| --- | --- | --- |
| Accueil — IMS-WORLD | Maison | État général, nœuds physiques puis VM et conteneurs LXC |
| Réseau — IMS-WORLD | Maison | Internet, Bbox, VPN, cartes réseau, trafic et erreurs Traefik |
| CrowdSec — IMS-WORLD | Maison | Attaques, bannissements, pays, règles du pare-feu applicatif |
| Services — IMS-WORLD | Maison | Sondes Uptime Kuma et certificats |
| Conteneurs — IMS-WORLD | Maison | État et ressources des conteneurs Docker, VM 104 ou worker 105 au choix |
| HomeFlix — IMS-WORLD | Maison | Lectures en direct et transcodages, torrents, ratio, débits du VPN, acquisition, conteneurs |
| Disques — IMS-WORLD | Maison | Occupation des volumes, SMART, températures, activité |
| Sauvegardes — IMS-WORLD | Maison | Dernière sauvegarde par machine, durées, échecs, occupation des datastores |
| Journaux — IMS-WORLD | Maison | Sources en erreur, lecture des lignes, volume ; filtres par machine, source, niveau et texte |
| Système — IMS-WORLD | Maison | Processeur, mémoire, volumes, réseau, saturation et températures d'une machine au choix |
| Écran — IMS-WORLD | Maison, [écran](#écran-du-homelab) | Tuiles d'état (pannes, hôtes muets, Internet, sauvegardes, erreurs PBS, disque, certificat, Jellyfin), machines physiques, VM et LXC, alertes en cours |
| Écran HomeFlix et réseau — IMS-WORLD | Maison, [écran](#écran-du-homelab) | Lectures, débits de Jellyfin et du VPN, qBittorrent, espace libre des médias, latence |
| Plan du homelab — IMS-WORLD | Maison, [écran](#écran-du-homelab) | Schéma des nœuds et de leurs machines, chacune verte ou rouge selon qu'elle répond ; processeur des nœuds |

Les tableaux remplacés le 16/12/2026 sont conservés dans le dossier « Backup — anciens tableaux », dont « Node Exporter Full » (Grafana 1860), utile pour une mesure absente de « Système ». Ce dossier est à supprimer une fois copié dans ims-ops.

Les tuiles « Services en panne », « Volume le plus plein » et « Certificat le plus proche » sont des library panels, partagés par Accueil, Services et Disques : une modification s'applique aux trois tableaux.

Les tableaux et les alertes se modifient dans l'interface de Grafana. `just grafana-export`, dans le dépôt ims-ops, en écrit une copie dans `grafana/`, relue puis commitée (points de contact exclus : ils contiennent des clés).

Les comptages des sauvegardes sur 26 h (réussites, échecs, machines sauvegardées) sont précalculés toutes les 5 minutes par des recording rules (groupe `enregistrements`), qui écrivent les séries `ims:sauvegardes_reussies:26h`, `ims:echecs_sauvegarde:26h` et `ims:machines_sauvegardees:26h` dans Prometheus. Les tuiles de l'Écran, de l'Accueil et des Sauvegardes les lisent au lieu d'interroger Loki à chaque rafraîchissement, et ces séries gardent un historique d'un an.

Pour explorer sans écrire de requête, **Drilldown** (menu de gauche) parcourt les journaux par service avec leurs motifs de lignes (Logs) et les métriques par étiquette (Metrics). Les tableaux « Journaux » et « Système » y renvoient par un lien.

Lecture des tableaux « Système » et « Journaux » :

- Dans un conteneur LXC, la charge, la pression, les débits de disque et la durée de marche sont ceux du nœud Proxmox VE. « Système » ne les affiche pas pour un LXC : choisir son nœud.
- Le niveau d'une ligne de journal est déduit de son texte par Loki : le nombre d'erreurs est un ordre de grandeur. Les lignes d'accès de Traefik n'y sont pas comptées, car une adresse contenant « error » suffisait à les classer en erreur.
- Des repères verticaux situent les événements : sauvegardes Proxmox VE (violet) et démarrages de machines (rouge) sur Accueil, Système, Disques et Réseau ; démarrages de conteneurs (bleu) sur Système et Conteneurs, qui couvrent déploiements, mises à jour et redémarrages. Chaque type se masque en haut du tableau.
- « Écran HomeFlix et réseau » porte les repères de démarrage de Jellyfin, Gluetun et qBittorrent.
- Les repères orange « Opérations ims-ops » marquent les interventions d'ims-ops : mises à jour de paquets (`just update`, une plage par hôte) et d'images (`just app-update`). Sur « Système », seuls ceux de la machine choisie s'affichent.
- « HomeFlix » tire torrents, ratio, lectures et transcodages des [exporters](#exporters-homeflix), mesurés depuis le 17/12/2026. Les débits viennent du tunnel de Gluetun et de Traefik, l'historique des lectures des journaux de Jellyfin.
- « Source contient » accepte une partie du nom d'un conteneur ou d'un service systemd (`forgejo`, `ssh`).

## Alertes

Grafana évalue les règles chaque minute et les envoie à la fois à [Ntfy](/services/ntfy) et à [Bark](/services/bark). Le point de contact « Ntfy alerting », route par défaut, contient un webhook pour chacun. Le modèle de message de chaque webhook choisit la destination selon l'étiquette `severity` de la règle :

| Gravité | Étiquette | Topic Ntfy et groupe Bark | Priorité Ntfy | Niveau Bark |
| --- | --- | --- | --- | --- |
| Critique | `severity=critical` | `CRITICAL` | 5 (résolution : 3) | `critical` (résolution : `active`) |
| Ordinaire | Aucune | `ims-alerts` | 3 (résolution : 2) | `active` (résolution : `passive`) |

Les erreurs d'évaluation de Grafana (`DatasourceError`, `DatasourceNoData`) vont toujours sur `ims-alerts`.

| Règle | Déclenchement | Délai | Gravité |
| --- | --- | --- | --- |
| Host down | Aucune mesure d'un hôte depuis 180 s (sauf `lab-elo`) | 2 min | Critique |
| CPU élevé | > 90 % (sauf `ims-pbs`) | 5 min | Ordinaire |
| RAM élevée | > 90 % | 5 min | Ordinaire |
| Disque bientôt plein | Plein dans moins de 14 jours au rythme des 7 derniers jours, à partir de 70 % d'occupation | 2 h | Ordinaire |
| Disque plein | > 85 % | 10 min | Ordinaire |
| Disque critique | > 95 % | 5 min | Critique |
| Disque trop chaud | HDD > 50 °C, SSD SATA > 60 °C, SSD NVMe > 70 °C | 15 min | Ordinaire |
| Disque SMART dégradé | État SMART en échec | 1 min | Critique |
| Secteurs défectueux | Au moins 1 secteur réalloué, en attente ou illisible | 5 min | Critique |
| Relevé SMART arrêté | Aucun relevé depuis 1 h | 5 min | Ordinaire |
| Sauvegarde de machine absente | Aucune sauvegarde réussie d'une machine en 26 h | 5 min | Critique |
| Sauvegarde des fichiers du NAS absente | Aucune exécution réussie en 26 h | 5 min | Critique |
| Certificat bientôt expiré | < 14 jours | 1 h | Ordinaire |
| Container crash-loop | Plus de 2 redémarrages en 15 min, sur `ims-coolify` et `ims-coolify-worker` | 1 min | Ordinaire |
| Service systemd en échec | Au moins un échec dans l'heure, sur tout hôte suivi | 1 min | Ordinaire |
| Échec d'ingestion Paperless | Au moins une erreur d'ingestion dans l'heure | Immédiat | Ordinaire |
| Moteur CrowdSec arrêté | Prometheus ne lit plus [CrowdSec](/reseau/crowdsec) | 5 min | Critique |
| Blocage CrowdSec inactif | Le bouncer de Traefik n'a pas interrogé CrowdSec depuis 10 min | 5 min | Critique |
| Uptime Kuma muet | Aucune sonde lue sur `/metrics` | 5 min | Critique |
| Métriques Traefik absentes | Prometheus ne lit plus Traefik | 5 min | Ordinaire |
| Torrents en erreur | Au moins un torrent `error` ou `missingFiles` dans qBittorrent | 30 min | Ordinaire |
| qBittorrent déconnecté | qBittorrent n'est pas connecté (port de ProtonVPN non reporté, tunnel coupé) | 30 min | Ordinaire |

Les règles ordinaires sont coupées de 23:00 à 07:30 (plage de silence `nuit`, heure de Paris), sauf **Disque trop chaud**. Une alerte encore active à 07:30 est envoyée à ce moment-là. Les règles critiques ne sont jamais coupées.

Pendant `just update <hôte>`, ims-ops pose un silence sur les alertes de l'hôte (étiquette `host`), levé 10 minutes après la fin de la mise à jour : les redémarrages de services qu'elle provoque ne déclenchent pas d'alerte.

Chaque changement d'état d'une alerte est conservé dans Loki, avec la durée de conservation des journaux : **Alerting → History** montre quelles alertes ont sonné, combien de fois et combien de temps, ce qui aide à régler un seuil trop bavard. Les alertes en cours sont aussi écrites dans Prometheus (série `GRAFANA_ALERTS`), lisible par un tableau.

Particularités des requêtes :

- **Host down** compare l'heure à la dernière mesure reçue sur 7 jours : `time() - max by (host) (max_over_time(node_time_seconds{host!="lab-elo"}[7d]))`. Sans cette fenêtre, un hôte muet disparaît de la requête et l'alerte passe à « Résolu ».
- **Disque plein** et **Disque critique** ignorent les montages qui répètent un volume déjà suivi (`/mnt/disk1`, `/mnt/nas-storage`, `/mnt/pbs-ssd`, etc.). Les volumes du DH2300 sont suivis par son agent, pas par les montages NFS. Un nouveau montage de ce type s'ajoute à l'exclusion `mountpoint!~`.
- **Sauvegarde de machine absente** lit dans Loki les lignes `Finished Backup of VM` de Proxmox VE. Une machine retirée du pool déclenche l'alerte pendant 7 jours.
- **Disque bientôt plein** exige aussi une baisse sur les dernières 24 h, pour ne pas alerter après une grosse copie ponctuelle terminée.
- **Service systemd en échec** lit dans Loki les lignes `Failed with result` de systemd. L'alerte se résout une heure après le dernier échec, même si le service reste arrêté. Sur le DH2300, `apt-daily` et `apt-daily-upgrade` sont ignorés : UGOS n'a pas de dossier `/var/lib/apt`, ces tâches Debian y échouent à chaque passage.
- **Échec d'ingestion Paperless** lit les lignes `[ERROR] [paperless.consumer]` du conteneur ; un document en double la déclenche aussi.
- **Blocage CrowdSec inactif** et **Uptime Kuma muet** valent 0 quand la mesure manque (`or vector(0)`) : la disparition de la source déclenche l'alerte au lieu de la résoudre.
- **Torrents en erreur** et **qBittorrent déconnecté** restent silencieuses si l'exporter ne répond plus ; la sonde Uptime Kuma de Gluetun couvre ce cas.
- Les compteurs d'échecs de sauvegarde (Accueil, Sauvegardes, Écran) excluent `connection error: not connected` : chaque nuit, la [sauvegarde de fichiers du NAS](/procedures/politique-sauvegardes#fichiers-des-applications) en provoque trois sans être en échec.
- La synchronisation vers le DH2300 n'est pas couverte : le PBS ne journalise que ses échecs.

Les autres alertes du homelab ne passent pas par Grafana : échecs de sauvegarde (Proxmox VE et PBS), bannissements fail2ban, mises à jour d'images (WUD), indisponibilités (Uptime Kuma). Toutes arrivent sur le topic Ntfy `ims-alerts`, pas sur Bark.

<Note>
Ces alertes dépendent toutes de la VM 104. Une coupure de courant ou d'accès Internet est signalée par un service externe : les nœuds et la VM 104 envoient un battement de cœur à Healthchecks.io, qui alerte par courriel si le signal cesse ([ADR-015](/history/adr/adr-015-alerte-externe-battement-de-coeur)).
</Note>

État des trois battements de cœur (`pve`, `pve-macmini`, `ims-coolify`), lu en direct sur Healthchecks.io : <img src="https://healthchecks.io/badge/32b068b4-85d7-49af-bee9-0255fa/6Bccpyd6-2.svg" alt="État des battements de cœur" style={{ display: "inline", verticalAlign: "middle", margin: 0 }} />

Le badge vaut « up » si les trois contrôles répondent, « down » si l'un d'eux s'est tu. Le détail par hôte est sur le tableau de bord Healthchecks.io.

## Écran du homelab

Un écran bandeau de 1280 × 400 pixels, fixé au rack, affiche Grafana en mode kiosque. Il est lu de près. Les tableaux qui lui sont destinés portent l'étiquette `ecran` ; la playlist « Écran du homelab » les fait défiler toutes les 2 minutes, et tout nouveau tableau portant cette étiquette y entre de lui-même.

| Réglage | Valeur |
| --- | --- |
| Adresse | `https://monitoring.ims-world.fr/d/ims-ecran?kiosk&_dash.hideTimePicker&_dash.hideVariables&_dash.hideLinks`, ou la playlist (**Dashboards → Playlists**) |
| Hauteur utile | 10 unités de grille Grafana (environ 370 pixels) : tuiles de 3 unités, panneaux de 7 |
| Tuiles | Titres courts, sans description ni lien : les icônes réduisent la place du titre |
| Compte | Compte Grafana de rôle Viewer, propre à l'écran ([feuille de route](/roadmap)) |

Sur le « Plan du homelab », une machine éteinte volontairement (`lab-elo`) reste grise ; Windows (VM 102) n'a pas d'agent et reste grise en permanence. Home Assistant (VM 106) est suivie par sa sonde Uptime Kuma.

## Données et sauvegarde

Prometheus et Loki sont sur le disque local de la VM 104 et sauvegardés avec elle. Une perte n'efface que l'historique.

## Exploitation

- Ajouter un hôte : le déclarer dans l'inventaire ims-ops, puis `just setup <hôte> alloy`.
- Après une modification de tableau ou d'alerte : `just grafana-export` dans ims-ops, relire le diff, commiter.
- Réglages du serveur Grafana (historique des alertes, plugins) : `config/grafana.ini`, géré par le même rôle que ci-dessous et monté par une ligne du compose. Les plugins sont installés au démarrage, à la version fixée dans `host_vars/ims-coolify.yml` (Infinity, pour interroger des API HTTP). Advisor (**Administration → Advisor**) contrôle l'instance : sources en erreur, plugins à mettre à jour, réglages à revoir.
- Modifier la configuration de Prometheus (sources lues), de Loki ou des sources de données de Grafana : les fichiers `config/prometheus.yml`, `config/loki.yml` et `config/grafana-datasources.yml` de la ressource sont gérés par le rôle `supervision` d'ims-ops (modèles dans `roles/supervision/templates/`, cibles et conservation dans `host_vars/ims-coolify.yml`). Modifier le dépôt, puis `just check ims-coolify supervision` (diff avec les fichiers en place) et `just setup ims-coolify supervision`. Le rôle valide chaque nouvelle version avec l'image du service, l'écrit sur place, puis fait relire Prometheus sans redémarrage ; Loki et Grafana redémarrent (quelques secondes de coupure, un redémarrage par service). Ne pas modifier ces fichiers à la main : la modification est signalée comme écart, puis écrasée au prochain `just setup`. Le fichier du mot de passe d'Uptime Kuma reste hors du rôle.
- Mettre à jour : les trois services sont dans le même compose, changer les trois tags puis redéployer une seule fois. Avant une nouvelle version de Loki, valider sa configuration avec la nouvelle image :

  ```bash
  cd /data/coolify/services/rrw19kmye6gng961igtzqpgw/config
  docker run --rm -v "$PWD/loki.yml:/etc/loki/local-config.yaml:ro" grafana/loki:<version> -config.file=/etc/loki/local-config.yaml -verify-config
  ```


## Pièges connus

Chaque piège donne le symptôme observé, sa cause et la correction.

<AccordionGroup>
  <Accordion title="L'export /metrics d'Uptime Kuma s'arrête après la création d'une étiquette">
    **Cause** : défaut d'Uptime Kuma.

    **Solution** : redémarrer le conteneur (voir [Uptime Kuma](/services/uptime-kuma)).
  </Accordion>
  <Accordion title="Loki toujours unhealthy après une mise à jour">
    **Cause** : depuis la 3.5.8, l'image Loki ne contient plus de shell ni de `wget` ; un healthcheck qui les appelle échoue toujours.

    **Solution** : pas de healthcheck sur Loki ; disponibilité suivie par une sonde Uptime Kuma sur `http://192.168.1.52:3100/ready`.
  </Accordion>
  <Accordion title="Noms de services Traefik illisibles">
    **Cause** : Coolify ajoute des empreintes et suffixes (`https-N-<hash>`, `@docker`).

    **Solution** : les tableaux nettoient les libellés avec `label_replace`.
  </Accordion>
  <Accordion title="Débits ou requêtes Traefik comptés deux fois">
    **Cause** : Traefik est lu à la fois par l'agent Alloy de la VM 104 et par Prometheus ; les deux séries portent `job="traefik"`.

    **Solution** : ne garder qu'une source dans la requête, par exemple `instance="coolify-proxy:8080"`. Les histogrammes par routeur (`traefik_router_request_duration_seconds_bucket`), inutilisés, sont écartés par les deux collectes (règle `metric_relabel_configs` du job `traefik` dans `prometheus.yml`, rôle `supervision` d'ims-ops).
  </Accordion>
  <Accordion title="Barre de contrôles en haut d'un tableau en mode kiosque">
    **Cause** : Grafana affiche le sélecteur de période et les interrupteurs des repères même en mode kiosque, ce qui prend une ligne sur l'écran.

    **Solution** : ajouter `&_dash.hideTimePicker&_dash.hideVariables&_dash.hideLinks` à l'adresse.
  </Accordion>
  <Accordion title="Recording rule en erreur : remote write failed, 404">
    **Cause** : la source Prometheus n'indiquait pas son type ; Grafana écrivait sur le chemin de Mimir au lieu de `/api/v1/write`. Même cause pour la série `GRAFANA_ALERTS`.

    **Solution** : `prometheusType: Prometheus` dans la source, posé par le rôle `supervision`.
  </Accordion>
  <Accordion title="Grafana ne démarre plus : grafana.ini, permission denied">
    **Cause** : Grafana lit sous l'utilisateur `472`, groupe `root`. Un fichier créé dans `config/` reçoit l'ACL par défaut du dossier, qui ne laisse rien au groupe.

    **Solution** : le rôle `supervision` ouvre en lecture tout fichier qu'il crée. Pour un fichier posé à la main : `setfacl -m g::r <fichier>`.
  </Accordion>
  <Accordion title="Colonne coupée dans un tableau étroit">
    **Cause** : les cellules en jauge réclament une largeur minimale ; la dernière colonne sort du panneau.

    **Solution** : cellules en texte coloré et largeurs de colonnes fixées (`custom.width`).
  </Accordion>
  <Accordion title="Erreurs hwmon dans les journaux d'un conteneur LXC">
    **Cause** : capteurs inaccessibles en LXC.

    **Solution** : collecteur désactivé par ims-ops pour le groupe `lxc`.
  </Accordion>
</AccordionGroup>

## Voir aussi

<CardGroup cols={2}>
  <Card color="#16A34A" title="Dozzle" icon="list" href="/services/dozzle">[ADR-001](/history/adr/adr-001-stack-monitoring-lgtm).</Card>
  <Card color="#16A34A" title="Ntfy" icon="bell" href="/services/ntfy">Réception des alertes.</Card>
  <Card color="#16A34A" title="Bark" icon="mobile" href="/services/bark">Réception des alertes sur iPhone.</Card>
</CardGroup>
