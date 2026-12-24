---
title: "HomeFlix"
description: "Médiathèque vidéo : Jellyfin et Seerr en public, Radarr, Sonarr, Prowlarr, Bazarr et qBittorrent (derrière ProtonVPN) restreints au tailnet."
icon: "film"
iconType: "duotone"
last_reviewed: "2026-11-04"
app_version: "10.11.11"
---

## Rôle

Pile de seize conteneurs qui va de la demande d'un film à sa lecture, sous-titres compris. Seerr reçoit la demande, Radarr ou Sonarr cherchent le fichier par Prowlarr, qBittorrent le télécharge à travers le tunnel ProtonVPN de Gluetun, Bazarr ajoute les sous-titres, puis Jellyfin le diffuse. Les fichiers terminés sont reliés à la bibliothèque par liens physiques, sans copie. cross-seed repartage ensuite ces fichiers sur les autres trackers privés, sans les retélécharger, D3X fait de même pour le tracker V3X et y publie ce qui lui manque, et qbit_manage retire de qBittorrent ce qui a quitté la bibliothèque.

La pile est répartie en deux ressources Coolify, pour que les mises à jour des outils ne coupent pas la lecture :

<CardGroup cols={2}>
  <Card color="#16A34A" title="homeflix-acquisition" icon="download">Gluetun, qBittorrent, Prowlarr, Radarr, Sonarr, Bazarr, Recyclarr, cross-seed, D3X, qbit_manage, socket-proxy, Autoheal, exporter de métriques. Aucune exposition publique.</Card>
  <Card color="#16A34A" title="homeflix-lecture" icon="play">Jellyfin et Seerr, plus un exporter de métriques interne. Seule ressource exposée publiquement.</Card>
</CardGroup>

## Accès

Jellyfin et Seerr sont publics, avec leurs propres comptes. Les six outils de gestion, en orange, ne répondent que depuis le tailnet.

<CardGroup cols={2}>
  <Card color="#16A34A" title="Jellyfin" icon="play" href="https://homeflix.ims-world.fr">Regarder un film ou une série. Public.</Card>
  <Card color="#16A34A" title="Seerr" icon="clapperboard" href="https://videoclub.ims-world.fr">Demander un film ou une série. Public.</Card>
</CardGroup>

<CardGroup cols={3}>
  <Card color="#FF6B00" title="Radarr" icon="video" href="https://radarr.ims-world.fr">Films</Card>
  <Card color="#FF6B00" title="Sonarr" icon="tv" href="https://sonarr.ims-world.fr">Séries</Card>
  <Card color="#FF6B00" title="Prowlarr" icon="magnifying-glass" href="https://prowlarr.ims-world.fr">Indexeurs</Card>
  <Card color="#FF6B00" title="Bazarr" icon="closed-captioning" href="https://bazarr.ims-world.fr">Sous-titres</Card>
  <Card color="#FF6B00" title="qBittorrent" icon="download" href="https://qbit.ims-world.fr">Téléchargements</Card>
  <Card color="#FF6B00" title="Recyclarr" icon="sliders" href="https://recyclarr.ims-world.fr">Profils et formats, connexion par Authentik</Card>
  <Card color="#FF6B00" title="D3X" icon="share-nodes" href="https://d3x.ims-world.fr">Cross-seed et publication sur V3X</Card>
</CardGroup>

Journaux, depuis la VM 104 :

```bash
# Acquisition
cd /data/coolify/services/hnvmipjmlpu1cn8zqxmccskr/ && sudo docker compose logs -f --tail=100
# Lecture
cd /data/coolify/services/vbz6zfdlioijpbuegfpjsr69/ && sudo docker compose logs -f --tail=100
# cross-seed (sans interface web)
sudo docker logs -f --tail=100 cross-seed-hnvmipjmlpu1cn8zqxmccskr
# qbit_manage (sans interface web)
sudo docker logs -f --tail=100 qbit-manage-hnvmipjmlpu1cn8zqxmccskr
```

## Fiche

| Propriété | Valeur |
| --- | --- |
| Domaine | `homeflix`, `videoclub` (publics) ; `radarr`, `sonarr`, `prowlarr`, `bazarr`, `qbit`, `d3x` (tailnet) `.ims-world.fr` |
| Accès | Jellyfin : comptes natifs ; Seerr : comptes Jellyfin ; outils : tailnet et formulaires natifs ; D3X : tailnet et jeton |
| Hôte | VM 104 |
| Coolify | `homeflix-acquisition` : UUID `hnvmipjmlpu1cn8zqxmccskr` ; `homeflix-lecture` : UUID `vbz6zfdlioijpbuegfpjsr69` ; chemins `/data/coolify/services/<UUID>/` |
| Image | Jellyfin `10.11.11`, Seerr `v3.5.2`, Radarr `7.0.3.10918-ls328`, Sonarr `4.0.20.3014-ls325`, Prowlarr `3.1.0.5799-ls170`, Bazarr `v1.6.2-ls366`, qBittorrent `5.3.1_v2.1.3-ls490`, Gluetun `v3.41.3`, Recyclarr `9.1.0`, cross-seed `6.13.10`, qbit_manage `v5.0.0`, D3X `1.1.77`, qbittorrent-exporter `v2.0.4`, jellyfin-exporter `v1.6.1` |
| Données | Configurations et bases SQLite sur la VM 104 ; médias sur le NAS (`/mnt/nas-storage/homeflix`) |
| Sauvegarde | Configurations avec la VM 104 ; médias non sauvegardés |
| Supervision | [Tableau Grafana](https://monitoring.ims-world.fr/d/ims-homeflix) ; [exporters Prometheus](/services/monitoring#exporters-homeflix) de qBittorrent et Jellyfin ; sondes Uptime Kuma ; healthchecks Docker et Autoheal ; WUD ; notifications Ntfy sur le topic `homeflix` |
| Mise en service | Août 2026 ; deux ressources depuis le 04/11/2026 ; cross-seed depuis le 01/12/2026 ; qbit_manage depuis le 17/12/2026 ; D3X depuis le 20/12/2026 |

## Fonctionnement

Le parcours d'une demande, de Seerr à l'écran :

```mermaid
flowchart LR
  seerr["Seerr"] --> arr["Radarr / Sonarr"]
  arr --> prowl["Prowlarr"]
  arr --> qbit["qBittorrent"]
  qbit --> vpn["Gluetun (ProtonVPN)"]
  vpn --> net(("Internet"))
  qbit --> dl["NAS : downloads/"]
  dl -- "lien physique" --> lib["NAS : movies/, series/"]
  bazarr["Bazarr"] -- "sous-titres" --> lib
  lib --> jf["Jellyfin"]

  classDef service fill:#e8f3eb,stroke:#2e6b3f,color:#1b2129
  classDef hote fill:#e6eef6,stroke:#2f5d8a,color:#1b2129
  classDef externe fill:#f1f2f4,stroke:#6b7480,color:#1b2129,stroke-dasharray:4 3
  class seerr,arr,prowl,qbit,vpn,bazarr,jf service
  class dl,lib hote
  class net externe
```

<CardGroup cols={2}>
  <Card color="#16A34A" title="Jellyfin" icon="play">Diffusion, transcodage matériel par l'iGPU (Intel Quick Sync).</Card>
  <Card color="#16A34A" title="Seerr" icon="clapperboard">Demandes de films et séries (successeur de Jellyseerr).</Card>
  <Card color="#16A34A" title="Radarr, Sonarr" icon="video">Recherche, téléchargement et classement des films et séries.</Card>
  <Card color="#16A34A" title="Prowlarr" icon="magnifying-glass">Indexeurs, partagés par Radarr et Sonarr.</Card>
  <Card color="#16A34A" title="Bazarr" icon="closed-captioning">Sous-titres français, puis anglais à défaut ; prévient Jellyfin à chaque ajout.</Card>
  <Card color="#16A34A" title="qBittorrent" icon="download">Client torrent, dans le réseau de Gluetun (`network_mode: service:gluetun`).</Card>
  <Card color="#FF6B00" title="Gluetun" icon="shield-halved">Tunnel WireGuard ProtonVPN, coupe-circuit, redirection de port reportée automatiquement dans qBittorrent.</Card>
  <Card color="#16A34A" title="Recyclarr" icon="sliders">Profils de qualité et formats des guides TRaSH en français, synchronisés chaque jour à 04:00.</Card>
  <Card color="#16A34A" title="cross-seed" icon="share-nodes">Repartage sur les autres trackers privés les fichiers déjà présents, par liens physiques.</Card>
  <Card color="#FF6B00" title="D3X" icon="share-nodes">Outil des membres de V3X : cross-seed vers V3X sur les mêmes fichiers, suivi du partage, publication des releases absentes du tracker.</Card>
  <Card color="#16A34A" title="qbit_manage" icon="broom">Supprime de qBittorrent les torrents et leurs copies cross-seed qui n'ont plus de lien vers la bibliothèque.</Card>
  <Card color="#16A34A" title="Autoheal" icon="heart-pulse">Redémarre un conteneur `unhealthy` portant le label `autoheal=true` : qBittorrent, Jellyfin.</Card>
  <Card color="#FF6B00" title="socket-proxy" icon="lock">Seul accès au socket Docker, limité à lister et redémarrer des conteneurs, pour Autoheal.</Card>
</CardGroup>

### Routage

Les deux ressources suivent la [procédure de déploiement](/procedures/deploiement-service) :

- Jellyfin et Seerr : domaine dans le champ **Domains** de Coolify (`https://homeflix.ims-world.fr:8096`, `https://videoclub.ims-world.fr:5055`), aucun label Traefik dans le compose. CrowdSec s'applique par les points d'entrée.
- Outils : champ **Domains** vide, routeurs dans `vpn-only.yaml`. Celui de qBittorrent pointe vers le conteneur Gluetun (port 8080), qui porte son réseau.

Entre les deux ressources, les applications se joignent par le nom de service sur le réseau `coolify` : `radarr:7878`, `sonarr:8989`, `jellyfin:8096`. Dans la ressource d'acquisition, Radarr et Sonarr joignent qBittorrent par `gluetun:8080`. cross-seed n'est que sur le réseau interne `homeflix` : il joint qBittorrent par `gluetun:8080`, Prowlarr, Radarr et Sonarr par leur nom, et qBittorrent l'appelle sur `cross-seed:2468`. qbit_manage n'est aussi que sur `homeflix` et joint qBittorrent par `gluetun:8080`. D3X est sur les deux réseaux : `homeflix` pour joindre `gluetun:8080`, `coolify` pour être joint par Traefik. L'exporter de qBittorrent est sur les deux réseaux : `homeflix` pour joindre `gluetun:8080`, `coolify` pour être lu par Prometheus.

### Filtres de téléchargement

Recyclarr applique chaque nuit les profils et les formats personnalisés de Radarr et Sonarr, à partir des guides TRaSH en français (jeu de scores `french-multi-vf`). Une modification faite à la main dans Radarr ou Sonarr est écrasée au passage suivant : tout changement se fait dans `config/recyclarr/recyclarr.yml`.

Depuis la version 9, Recyclarr tourne en serveur permanent : l'horaire (`0 4 * * *`, heure de Paris) est dans `config/recyclarr/settings.yml` (`server.schedule.cron`), et la clé API obligatoire vient de la variable Coolify `SERVICE_PASSWORD_64_RECYCLARR`. L'interface web (port 7982) est servie sur `recyclarr.ims-world.fr`, restreinte au tailnet par `vpn-only.yaml`, avec connexion par OIDC Authentik (application `recyclarr`, groupe `admins`) : variables `RECYCLARR_AUTH_OIDC_*` du compose, identifiant et secret du client dans les variables Coolify `RECYCLARR_OIDC_CLIENT_ID` et `RECYCLARR_OIDC_CLIENT_SECRET`. La santé et les métriques (port 7983) restent sur les réseaux internes.

| Profil | Application | Qualités | Usage |
| --- | --- | --- | --- |
| `HomeFlix` | Radarr | 1080p (Bluray, WEB), puis HDTV 1080p | Profil par défaut |
| `HomeFlix 4K` | Radarr | 2160p (Bluray, WEB), repli 1080p | Choisi dans Seerr, demande par demande |
| `HomeFlix-TV` | Sonarr | 1080p (WEB, Bluray), puis HDTV 1080p | Profil par défaut |

Les versions sont classées plutôt qu'exclues, pour qu'une demande aboutisse presque toujours :

- Langue : MULTi, puis VFF, puis VFQ (-100), puis VO anglaise en dernier recours (-3000) ; les sous-titres relèvent de Bazarr.
- Groupes de sortie français classés par les guides TRaSH (+1500 à +1800).
- Fichiers compacts favorisés : x265 et AV1 (+100), décodés par l'iGPU. Tailles du guide ajustées : minimum du Bluray ramené à celui du WEB (sinon un Bluray x265 compact est refusé), taille préférée d'environ 5 Go pour 2 h en 1080p et 14 Go en 4K.
- Refusés (-10000) : LQ, upscales, BR-DISK, 3D, FastSUB, extras, Dolby Vision sans HDR10 de secours (téléviseur Samsung sans Dolby Vision).
- Remplacement d'un fichier seulement pour un gain d'au moins 400 points, en pratique un gain de langue : WEB-DL et Bluray forment un même groupe de qualité.
- Pas de Remux.

Deux réglages manuels, hors Recyclarr, conditionnent ce classement :

| Réglage | Où | Valeur | Sans ce réglage |
| --- | --- | --- | --- |
| **Language** des profils `HomeFlix` et `HomeFlix 4K` | Radarr, **Settings → Profiles** | `Any` | La VO est refusée avant le calcul des scores |
| **Multi Languages** de l'indexeur | Radarr et Sonarr, **Settings → Indexers**, options avancées | `Original`, `French` | Un MULTi est lu comme une VF seule et perd son bonus de +500 |

### Redirection de port

Gluetun ne retient que des serveurs ProtonVPN qui acceptent la redirection de port (`PORT_FORWARD_ONLY=on`). À chaque connexion, il pousse le port attribué dans qBittorrent par son API locale (`VPN_PORT_FORWARDING_UP_COMMAND`). Cette commande exige `WebUI\LocalHostAuth=false` dans `qBittorrent.conf` : seules les requêtes locales sont dispensées d'authentification.

### Cross-seed

cross-seed cherche sur les autres trackers privés les torrents identiques à ceux déjà présents dans qBittorrent, et les y ajoute à 100 % : le partage démarre sans téléchargement.

| Tracker | Indexeur Prowlarr | Variable Coolify | Statut |
| --- | --- | --- | --- |
| C411 | `1` | `IDX_TRACKER_A` | <Icon icon="circle-check" color="#16A34A" /> Actif |
| G3MINI TR4CK3R | `6` | `IDX_TRACKER_B` | <Icon icon="circle-check" color="#16A34A" /> Actif |
| TR4KER | `5` | `IDX_TRACKER_C` | <Icon icon="circle-pause" color="#64748B" /> Désactivé (variable vide) |

Trois déclencheurs se complètent :

| Déclencheur | Fréquence | Portée |
| --- | --- | --- |
| Fin d'un téléchargement (commande de qBittorrent) | Immédiate | Le torrent terminé, épisodes isolés compris |
| Flux RSS des indexeurs | Toutes les 30 minutes | Nouvelles mises en ligne déjà présentes localement |
| Recherche de fond | Quotidienne | Torrents de moins de deux semaines, non cherchés depuis trois jours |

- Correspondance par identifiants TMDB et TVDB, fournis par Radarr et Sonarr, puis par taille et structure des fichiers (mode `partial`). Une correspondance partielle télécharge au plus 50 Mo de petits fichiers manquants.
- Liens physiques dans `downloads/cross-seed/<tracker>/`, au nom de l'indexeur dans Prowlarr ; catégorie qBittorrent `cross-seed-link`, sans chemin d'enregistrement.
- Configuration dans `config/cross-seed/config.js`, sans secret : clés et identifiants viennent des variables de la ressource Coolify (`CROSS_SEED_API_KEY`, `PROWLARR_API_KEY`, `RADARR_API_KEY`, `SONARR_API_KEY`, `QBIT_USER`, `QBIT_PASS`, `IDX_TRACKER_*`).
- Démarrage seulement après qBittorrent, Prowlarr, Radarr et Sonarr `healthy`.

Commande de qBittorrent, dans **Options → Downloads → Run on torrent finished** :

```text
curl -XPOST http://cross-seed:2468/api/webhook -H "X-Api-Key: <clé-api>" -d "infoHash=%I" -d "includeSingleEpisodes=true"
```

Les protections CSRF et de validation de l'en-tête Host de l'interface de qBittorrent restent actives : cross-seed s'authentifie par l'API et n'en est pas gêné.

### Ménage des torrents

qbit_manage passe toutes les 30 minutes. Pour chaque torrent terminé des catégories `radarr`, `sonarr` et `cross-seed-link`, il compte les liens physiques de ses fichiers hors de `downloads/` : un lien dans `downloads/` (source ou copie cross-seed) ne compte pas, seul compte un lien dans `movies/` ou `series/`. Un torrent sans lien reçoit l'étiquette `noHL`.

| Règle | Valeur |
| --- | --- |
| Suppression | Torrent `noHL` avec au moins 7 jours de partage au total, fichiers compris |
| Torrents sans catégorie | Jamais touchés |
| Corbeille | `downloads/.RecycleBin`, fichiers et `.torrent` gardés 3 jours |
| Autres torrents | Partage sans limite ; limites de qBittorrent remplacées par celles de qbit_manage |
| Trackers en erreur | Étiquette `issue`, sans suppression |
| Mode simulation | Variable Coolify `QBM_DRY_RUN` : `true` par défaut, `false` en service |

- Les 7 jours portent sur le temps de partage total, pas sur le temps écoulé depuis la suppression dans Radarr ou Sonarr : un titre qui partage depuis plus d'une semaine part au passage suivant sa suppression. Le délai protège un téléchargement récent, pour le partage minimal des trackers privés et pour un import manuel en attente.
- Un pack de saison reste tant qu'au moins un de ses épisodes est dans la bibliothèque.
- Configuration dans `config/qbit-manage/config.yml`, sans secret : identifiants qBittorrent lus dans `QBIT_USER` et `QBIT_PASS`. qbit_manage y ajoute ses options par défaut au démarrage. Le dossier `BT_backup` de qBittorrent est monté en lecture seule pour copier les `.torrent` dans la corbeille.

### D3X (V3X)

[D3X](https://github.com/V3x0rV3x/D3X) est l'outil des membres du tracker V3X, en mode serveur. Il remplace cross-seed pour ce tracker : V3X n'est pas déclaré dans cross-seed.

| Réglage | Valeur |
| --- | --- |
| Interface | `https://d3x.ims-world.fr` : routeur `d3x-admin` dans `vpn-only.yaml`, puis jeton de D3X ; pas de forward-auth, le tailnet suffit. Application `d3x` dans Authentik comme simple lien (groupe `admins`), sans fournisseur |
| Jeton | Variable Coolify `SERVICE_PASSWORD_64_D3X`, passée en `D3X_TOKEN` ; lien de première connexion dans les journaux du conteneur |
| Médias | `/mnt/nas-storage/homeflix` monté en lecture seule sur `/data`, même chemin que qBittorrent : aucune correspondance de dossiers à déclarer |
| Client | qBittorrent par `http://gluetun:8080` |
| Clé API V3X | Droits Torznab (cross-seed) et Upload (publication), saisie dans l'interface |
| Cross-seed | Catégorie `cross-seed-link`, étiquette `d3x` : même règle de ménage que les copies cross-seed |
| Publications | Catégorie `v3x-upload`, étiquette `d3x-upload` : hors qbit_manage, partage sans limite |
| Liens | Désactivés : les ajouts se font sur les fichiers d'origine |
| Lecture | Limitée à 50 Mo/s pendant le hachage, les fichiers étant lus sur le NAS par NFS |
| Ajout automatique | Désactivé au départ, chaque analyse relue avant ajout |

- D3X n'envoie à V3X que des empreintes (chemins et tailles hachés), ajoute chaque torrent à l'arrêt et ne le démarre qu'après une vérification à 100 % par qBittorrent.
- Un premier lot de publication se lance en simulation, relu avant toute publication réelle.
- D3X signale les nouvelles versions sans se mettre à jour : changer le tag dans le compose, puis redéployer.

```bash
# Lien de première connexion (contient le jeton : ne pas le partager)
sudo docker logs d3x-hnvmipjmlpu1cn8zqxmccskr 2>&1 | grep auth
```

### Sous-titres

Bazarr suit les séries de Sonarr et les films de Radarr, avec le même chemin `/data` : aucune correspondance de chemins à déclarer.

| Réglage | Valeur |
| --- | --- |
| Profil de langues | `FR + EN` : français, puis anglais ; par défaut pour les séries et les films |
| Fournisseurs | OpenSubtitles.com (compte gratuit, quota quotidien) |
| Génération par IA (Whisper) | <Icon icon="circle-minus" color="#64748B" /> Non par choix (charge CPU) |
| Jellyfin | `http://jellyfin:8096`, notification immédiate après chaque ajout |
| Connexion | Formulaire natif, en plus de `vpn-only` |

### Notifications

Radarr, Sonarr et Seerr publient sur le topic Ntfy `homeflix`, séparé des alertes d'infrastructure ([Ntfy](/services/ntfy)).

| Émetteur | Événements |
| --- | --- |
| Radarr | Import d'un film, problème de santé, intervention manuelle requise |
| Sonarr | Import terminé (un message par lot), problème de santé, intervention manuelle requise |
| Seerr | Média disponible |

### Transcodage matériel

L'iGPU Iris Xe du MS-01 est attribuée à la VM 104 ([ADR-008](/history/adr/adr-008-passthrough-gpu-igpu-iris-xe)) et transmise au conteneur (`devices: /dev/dri:/dev/dri`). Réglage dans Jellyfin :

<Steps>
  <Step title="Ouvrir le réglage">
    **Tableau de bord → Lecture → Transcodage**.
  </Step>
  <Step title="Choisir l'accélération">
    **Intel QuickSync (QSV)**, périphérique `/dev/dri/renderD128`.
  </Step>
  <Step title="Activer les codecs">
    H.264 et HEVC, en décodage et en encodage.
  </Step>
</Steps>

<Tip>
Mesure à la mise en service : 29,7 fois le temps réel.
</Tip>

## Données et sauvegarde

Les configurations vivent sur la VM 104, dans le dossier de chaque ressource ; les médias sur le disque de 3 To du NAS.

```text
/data/coolify/services/hnvmipjmlpu1cn8zqxmccskr/config/<service>   configurations de l'acquisition (VM 104)
/data/coolify/services/vbz6zfdlioijpbuegfpjsr69/config/<service>   configurations de Jellyfin et Seerr (VM 104)
/data/coolify/services/vbz6zfdlioijpbuegfpjsr69/cache/jellyfin     cache de Jellyfin (VM 104)
/mnt/nas-storage/homeflix/movies       bibliothèque des films
/mnt/nas-storage/homeflix/series       bibliothèque des séries
/mnt/nas-storage/homeflix/downloads    téléchargements de qBittorrent
/mnt/nas-storage/homeflix/downloads/cross-seed/<tracker>   liens physiques de cross-seed
/mnt/nas-storage/homeflix/downloads/.RecycleBin   corbeille de qbit_manage (3 jours)
```

<Warning>
`downloads/` doit rester sur le même système de fichiers que `movies/` et `series/` : un lien physique ne traverse pas deux systèmes de fichiers. Sinon, Radarr et Sonarr copient les fichiers et l'espace occupé double.
</Warning>

Les configurations sont sauvegardées avec la VM 104. La médiathèque ne l'est pas : elle se retélécharge.

## Exploitation

Opérations courantes, de la plus fréquente à la plus rare.

<AccordionGroup>
  <Accordion title="Supprimer un film ou un épisode" icon="trash">
    Un fichier occupe de l'espace tant que l'un de ses liens existe.

    1. Radarr ou Sonarr : supprimer le fichier (lien dans `movies/` ou `series/`).
    2. Attendre : [qbit_manage](#menage-des-torrents) supprime le torrent et ses copies cross-seed au passage suivant, ou après 7 jours de partage pour un téléchargement récent. L'espace revient quand la corbeille est vidée, 3 jours plus tard.

    Ne jamais supprimer à la main un fichier encore suivi par qBittorrent : le torrent passe en erreur.
  </Accordion>
  <Accordion title="Récupérer un torrent supprimé par qbit_manage" icon="trash-arrow-up">
    Pendant 3 jours, les fichiers et le `.torrent` restent dans `downloads/.RecycleBin`. Remettre les fichiers à leur chemin d'origine sous `downloads/`, puis ajouter le `.torrent` dans qBittorrent avec la même catégorie et le même chemin d'enregistrement : la vérification retrouve les données sans téléchargement. Réimporter ensuite le titre dans Radarr ou Sonarr, sinon il repart au passage suivant.
  </Accordion>
  <Accordion title="Repasser qbit_manage en simulation" icon="flask">
    Variable `QBM_DRY_RUN` à `true` dans la ressource Coolify, puis **Deploy**. Les journaux listent alors ce qui serait supprimé, sans rien changer dans qBittorrent.
  </Accordion>
  <Accordion title="Chercher les sous-titres manquants" icon="closed-captioning">
    Bazarr : **Wanted → Series** ou **Movies**, puis **Search All**. Un titre ajouté avant l'activation du profil par défaut se rattache par **Mass Edit** (profil `FR + EN`).
  </Accordion>
  <Accordion title="Repérer les doublons et les téléchargements orphelins" icon="clone">
    Depuis ims-ops : `just homeflix-doublons`. Le rapport est calculé sur le NAS, sur le disque lui-même, et ne supprime rien. Voir [ims-nas](/infrastructure/ims-nas).
  </Accordion>
  <Accordion title="Débloquer un import manuel (« Unable to parse file »)" icon="file-import">
    Le nom du fichier ne permet pas de déduire la qualité. Dans Radarr ou Sonarr : **Activity → Queue → Manual Import**, choisir la qualité réelle, vérifier que le mode d'import est **Hardlink** (jamais **Copy**), valider.
  </Accordion>
  <Accordion title="Ajouter un tracker à cross-seed" icon="share-nodes">
    1. Ajouter l'indexeur dans Prowlarr et relever son identifiant, visible dans l'URL de sa page.
    2. Renseigner l'identifiant dans une variable `IDX_TRACKER_*` vide de la ressource Coolify. Au-delà de trois trackers, ajouter une variable dans le compose et dans la liste `torznab` de `config.js`.
    3. **Deploy**, puis lancer la recherche complète ci-dessous.
  </Accordion>
  <Accordion title="Relancer une recherche complète cross-seed" icon="magnifying-glass">
    Après l'ajout d'un tracker, ou si une recherche a tourné sans indexeur disponible. Compter environ 30 secondes par requête, soit une heure pour 120 requêtes : lancer dans `screen`.

    ```bash
    screen -S xseed
    sudo docker exec -it cross-seed-hnvmipjmlpu1cn8zqxmccskr cross-seed search --exclude-older 0 --exclude-recent-search 0
    ```

    Détacher par **Ctrl+A** puis **D** ; revenir par `screen -r xseed`.
  </Accordion>
  <Accordion title="Tester la commande de fin de téléchargement" icon="bolt">
    ```bash
    K=$(sudo docker exec cross-seed-hnvmipjmlpu1cn8zqxmccskr printenv CROSS_SEED_API_KEY)
    H=$(sudo docker exec qbittorrent-hnvmipjmlpu1cn8zqxmccskr sh -c 'ls /config/qBittorrent/BT_backup/*.torrent | head -1 | xargs basename | cut -d. -f1')
    sudo docker exec qbittorrent-hnvmipjmlpu1cn8zqxmccskr curl -s -o /dev/null -w '%{http_code}\n' -XPOST http://cross-seed:2468/api/webhook -H "X-Api-Key: $K" -d "infoHash=$H"
    ```

    Réponse attendue : `204`, puis une ligne `[webhook]` dans les journaux de cross-seed.
  </Accordion>
  <Accordion title="Vérifier le port redirigé par ProtonVPN" icon="network-wired">
    ```bash
    sudo sh -c "docker logs gluetun-hnvmipjmlpu1cn8zqxmccskr 2>&1 | grep 'port forwarded is' | tail -1"
    sudo docker exec qbittorrent-hnvmipjmlpu1cn8zqxmccskr grep 'Session\\Port' /config/qBittorrent/qBittorrent.conf
    ```
    Les deux ports doivent être identiques ; l'icône de connexion de qBittorrent est alors verte.
  </Accordion>
  <Accordion title="Synchroniser Recyclarr à la demande" icon="sliders">
    Aperçu, puis synchronisation, depuis la VM 104 :
    ```bash
    sudo docker exec recyclarr-hnvmipjmlpu1cn8zqxmccskr recyclarr sync --preview
    sudo docker exec recyclarr-hnvmipjmlpu1cn8zqxmccskr recyclarr sync
    ```
    `docker compose run … sync` ne lance plus de synchronisation depuis la version 9.
  </Accordion>
  <Accordion title="Mettre à jour une image" icon="arrows-rotate">
    Changer le tag dans le compose de la ressource, puis **Deploy** dans Coolify. Ne pas utiliser la mise à jour intégrée de Radarr, Sonarr ou Prowlarr. Sauvegarder le dossier `config/<service>` avant une version majeure : la base est migrée sans retour possible.
  </Accordion>
  <Accordion title="Mesurer l'espace réellement occupé" icon="hard-drive">
    `du` sur plusieurs dossiers séparés compte deux fois un fichier présent dans `downloads/` et dans la bibliothèque. Mesurer en une seule commande (`du -sh movies series downloads`) ou lire `df -h`.
  </Accordion>
</AccordionGroup>

## Pièges connus

Chaque piège donne le symptôme observé, sa cause et la correction.

<AccordionGroup>
  <Accordion title="qBittorrent « firewalled » : icône en forme de flamme">
    **Cause** : le port attribué par ProtonVPN n'a pas été reporté dans qBittorrent ; `WebUI\LocalHostAuth` est revenu à `true`, ou la commande de Gluetun a échoué.

    **Solution** : vérifier le réglage dans `qBittorrent.conf`, puis redémarrer Gluetun et lire ses journaux `[port forwarding]`.
  </Accordion>
  <Accordion title="Déploiement en échec : « dependency gluetun failed to start », qBittorrent en Created">
    **Cause** : le premier serveur ProtonVPN ne répond pas ; Gluetun en essaie un autre, mais dépasse le délai de démarrage de son healthcheck et Docker abandonne le démarrage de qBittorrent.

    **Solution** : healthcheck de Gluetun redéfini dans le compose avec `start_period: 120s`. Si le cas se présente encore, relancer **Deploy** une fois Gluetun `healthy`.
  </Accordion>
  <Accordion title="Liste des torrents vide après une mise à jour de qBittorrent">
    **Cause** : interface de l'ancienne version gardée en cache par le navigateur ; les compteurs de la colonne de gauche restent justes.

    **Solution** : rechargement forcé de la page, ou suppression des données du site.
  </Accordion>
  <Accordion title="Alerte « Unable to communicate with qBittorrent » juste après un déploiement">
    **Cause** : Radarr et Sonarr démarrent avant qBittorrent, qui attend que Gluetun soit sain ; l'alerte reste affichée jusqu'au prochain contrôle.

    **Solution** : **Settings → Download Clients → Test All Clients**, puis **System → Tasks → Check Health**.
  </Accordion>
  <Accordion title="Téléchargements mélangés à la racine de downloads/">
    **Cause** : torrent ajouté sans catégorie.

    **Solution** : une catégorie par usage dans qBittorrent (`radarr`, `sonarr`), chacune avec son dossier.
  </Accordion>
  <Accordion title="Épisode téléchargé mais non importé">
    **Cause** : titre de l'épisode encore « TBA » chez le fournisseur de métadonnées.

    **Solution** : attendre le titre définitif, ou régler **Episode Title Required** dans **Media Management**.
  </Accordion>
  <Accordion title="cross-seed : « no working indexers available », recherches « Skipped »">
    **Cause** : cross-seed a démarré avant Prowlarr, Radarr ou Sonarr, ou hors du réseau `homeflix`. Les indexeurs restent marqués en échec jusqu'à leur vérification suivante, 24 heures plus tard.

    **Solution** : dépendances `service_healthy` et réseau `homeflix` dans le compose. Redémarrer cross-seed, puis relancer une recherche complète.
  </Accordion>
  <Accordion title="cross-seed : « Unauthorized API access attempt to /api/webhook »">
    **Cause** : clé absente ou erronée dans la commande de fin de téléchargement de qBittorrent.

    **Solution** : y reporter la valeur de `CROSS_SEED_API_KEY`.
  </Accordion>
  <Accordion title="Jellyfin ne démarre pas : /dev/dri: no such file or directory">
    **Cause** : module `i915` absent après une mise à jour du noyau.

    **Solution** : voir l'[incident du 19/08/2026](/history/incidents/2026-08-19-perte-gpu-passthrough-dev-dri).
  </Accordion>
  <Accordion title="Jellyfin ne voit plus les films ou les séries">
    **Cause** : montage NFS périmé ou vide.

    **Solution** : le healthcheck de Jellyfin échoue si `/movies` ou `/series` est vide ou ne répond pas en 10 secondes, et Autoheal redémarre le conteneur. Si le problème persiste, vérifier le montage sur la VM 104 ; voir le [dépannage](/procedures/depannage-courant).
  </Accordion>
</AccordionGroup>

## Voir aussi

<CardGroup cols={2}>
  <Card color="#8B5CF6" title="ims-nas" icon="hard-drive" href="/infrastructure/ims-nas">Partages NFS qui portent la médiathèque.</Card>
  <Card color="#FF6B00" title="Restreindre un service au tailnet" icon="lock" href="/procedures/securiser-service-vpn-only">Procédure appliquée aux outils de gestion.</Card>
</CardGroup>
