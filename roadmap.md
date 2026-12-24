---
title: "Feuille de route"
description: "Chantiers ouverts par priorité, idées à évaluer, et chantiers réalisés récemment."
icon: "list-check"
iconType: "duotone"
last_reviewed: "2026-11-08"
---

Une ligne par chantier. Un chantier terminé passe dans **Réalisés**, avec un lien vers la page qui le décrit ; le détail va dans la [chronologie](/history/chronologie).

## Priorité haute

| Chantier | Pourquoi | Où |
| --- | --- | --- |
| Copie hors site des sauvegardes PBS | Deux copies (SSD du NAS et [DH2300](/infrastructure/ims-dh2300)), dans le même logement. Piste : Raspberry Pi avec disque, en synchronisation PBS | PBS |
| Sauvegarder le dossier `commun` du DH2300 vers le MS-01 | Seules les copies des instantanés, sur le même disque | [DH2300](/infrastructure/ims-dh2300) |
| Export nocturne de Paperless-ngx vers le HDD du NAS | Seule copie des documents en attendant le NAS de sauvegarde ; préalable à la destruction de papiers et à l'import Google Drive | [Paperless-ngx](/services/paperless#données-et-sauvegarde) |
| Harmoniser le DNS sur Cloudflare ([ADR-016](/history/adr/adr-016-resolveur-dns-cloudflare)) | Quad9 ne répond plus depuis la France ; NAS et PBS restés huit jours sans DNS ([incident](/history/incidents/2026-11-24-dns-quad9-nas-pbs)). `1.1.1.1` puis `1.0.0.1` sur les nœuds, le NAS, le PBS, les VM 104 et 106 et le worker, déclarés par ims-ops ; contrôle de résolution dans `just health` ; domaine de recherche de `pve` : `ims-world.fr` au lieu de `ims.local` | Nœuds, ims-ops |
| QDevice Corosync | Deux votes seulement : la perte d'un nœud fait perdre le quorum | Raspberry Pi |

## Priorité moyenne

| Chantier | Pourquoi | Où |
| --- | --- | --- |
| Passer les applications forward-auth sur l'outpost intégré d'Authentik | Retirer le socket Docker monté en `root` dans le worker. Recréer dans le provider File le routeur `/outpost.goauthentik.io/` de chaque application, en priorité élevée et avec `vpn-only` là où il s'applique | [Authentik](/services/authentik) |
| Forgejo : archive de sauvegarde vide | Dossier `forgejo-data` vide et aucun conteneur Forgejo en marche (23/12/2026) : remettre le service en route ou le retirer de la sauvegarde de fichiers | [Forgejo](/services/forgejo), [politique de sauvegarde](/procedures/politique-sauvegardes#fichiers-des-applications) |
| Écran du homelab : compte Viewer et mise en route | Compte Grafana dédié, navigateur en kiosque sur la playlist ; vérifier le rendu à 1280 × 400 | [Supervision](/services/monitoring#écran-du-homelab) |
| Copier Grafana dans ims-ops, puis supprimer les anciens tableaux | Compte de service `ims-ops` (Editor) et son jeton dans le coffre : premier `just grafana-export` commité, puis suppression du dossier « Backup — anciens tableaux ». Le même jeton active les silences et repères de `just update` et `just app-update` | [Supervision](/services/monitoring#tableaux-de-bord) |
| Tableau Proxmox VE par l'API (source Infinity) | État, processeur et mémoire de toutes les machines vues par Proxmox VE, VM 102 (Windows) et 106 (Home Assistant) comprises, qui n'ont pas d'agent ; état des datastores PBS. Préalable : jeton API en lecture seule (`PVEAuditor`) | [Supervision](/services/monitoring) |
| Écran au nouveau format de tableau | Essai `ims-ecran-essai` (hors playlist) : ligne du bas en Auto grid, « Alertes en cours » affiché seulement quand une alerte sonne. Les règles d'affichage n'existent qu'en Auto grid, qui impose des panneaux de même largeur ; décider après rendu sur l'écran | [Supervision](/services/monitoring#écran-du-homelab) |
| Utilisateur PBS dédié pour `pbs-ssd` et `pbs-replique` | Les stockages se connectent avec `root@pam` | PBS |
| Noyau de la VM 104 | Noyau 6.8.0-155 en marche, redémarrage déjà demandé par une mise à jour : installer le 6.8.0-163 (`just update ims-coolify`), puis redémarrer depuis le LAN (la VM porte Headscale), puis vérifier `/dev/dri` et les transcodages | [VM 104](/infrastructure/vm-coolify) |
| Pare-feu Proxmox | Non activé ; règles par nœud d'abord, console ouverte pendant l'activation | Nœuds |
| Raccorder Windows (VM 102) en RDP dans Termix | Démarrage à la demande à étudier (plugin Proxmox Power) | [Termix](/services/termix) |
| Renouveler la clé Headscale de `infra` | Expire le 18/10/2027 | [Headscale](/reseau/headscale-headplane) |
| Domotique : Hue, HomeKit, téléviseurs, application mobile, clé Zigbee | Intégrations à configurer | [Home Assistant](/infrastructure/vm-home-assistant) |
| Paperless-ngx : Tika et Gotenberg, puis import en masse | Documents Office des exports Google Drive ; environ 0,5 Go de RAM au repos | [Paperless-ngx](/services/paperless) |
| Montage de l'extension du rack | Impression terminée | [Labrax](/infrastructure/labrax) |

## À évaluer

| Idée | Note |
| --- | --- |
| Résolveur DNS récursif local (Unbound) | Sans dépendance à un résolveur public ; bascule si Cloudflare cesse de répondre en France ([ADR-016](/history/adr/adr-016-resolveur-dns-cloudflare)) |
| Accès Intel vPro / AMT sur le MS-01 | Console matérielle sans sortie vidéo |
| DNS secondaire (AdGuard Home, Pi-hole) | Sur le Mac Mini ou le Raspberry Pi |
| Exporteur Prometheus pour Jellyfin | Sessions, transcodages |
| Forward-auth Authentik devant Radarr, Sonarr, Prowlarr, qBittorrent | Leur connexion native est la seule protection face aux appareils du LAN |
| Caddy à la place de Traefik | Essai : `xcaddy` avec OVH et CrowdSec |
| Portail self-service de VM temporaires (IMS-CLOUD) | Au-dessus de `just vm` et de l'API Proxmox |
| Certificats SSH courts (OPKSSH) | À la place de la clé statique de Termix |
| Second HDD | Disque ext4 indépendant ([procédure](/procedures/ajout-nouveau-disque#option-a-ajouter-un-disque-de-capacité)) |
| Sonde de détection d'intrusion réseau, Sentryx | — |
| Ingestion automatique dans Paperless-ngx | Dossier de dépôt partagé, boîte e-mail dédiée |
| Applications : Homepage, Imgcompress, Strix, Semgrep, Dawarich, Keep It Shot, Cap, Cyber Strike AI, Page Agent, Meetily | Une à la fois, selon le besoin |

## Réalisés

| Date | Chantier | Page |
| --- | --- | --- |
| 24/12/2026 | Supervision : positions des journaux d'Alloy sur disque (plus de relecture au redémarrage), métriques internes d'Alloy, collecte allégée (taille des conteneurs, histogrammes Traefik par routeur), configuration de Prometheus, Loki et Grafana gérée par ims-ops (rôle `supervision`) ; `zfs-zed` masqué sur le PBS | [Supervision](/services/monitoring#exploitation) |
| 24/12/2026 | VM 104 : échange de 4 Go, limites mémoire (Stirling-PDF, Immich ML, CrowdSec UI, Termix), routeurs Traefik en double retirés (IT-Tools, Stirling-PDF), runners n8n alignés en 3.7.2 | [VM 104](/infrastructure/vm-coolify) |
| 24/12/2026 | Recording rules des sauvegardes, historique des alertes (Loki et `GRAFANA_ALERTS`), silences et repères posés par ims-ops, liens Drilldown, plugin Infinity | [Supervision](/services/monitoring#alertes) |
| 23/12/2026 | Écran du homelab (trois tableaux et playlist), six alertes (CrowdSec, Uptime Kuma, Traefik, qBittorrent), silence de nuit des alertes ordinaires, library panels | [Supervision](/services/monitoring#écran-du-homelab) |
| 17/12/2026 | n8n 3.7.2 | [n8n](/services/n8n) |
| 17/12/2026 | qbit_manage : torrents sans lien vers la bibliothèque supprimés avec leurs copies cross-seed | [HomeFlix](/services/homeflix#menage-des-torrents) |
| 16/12/2026 | Alertes Grafana en deux niveaux (topic Ntfy `CRITICAL`), quatre nouvelles règles dont l'ingestion Paperless-ngx, conteneurs du worker visibles, repères sur les tableaux | [Supervision](/services/monitoring#alertes) |
| 16/12/2026 | Agent Alloy, relevé SMART et sonde Uptime Kuma pour le DH2300 | [ims-dh2300](/infrastructure/ims-dh2300#supervision) |
| 16/12/2026 | PhotoPrism et rushs Insta360 sur le DH2300 (dossier `rushs`) | [PhotoPrism](/services/photoprism) |
| 15/12/2026 | Sauvegarde des fichiers d'Immich, Paperless-ngx et Forgejo vers le PBS | [Politique de sauvegarde](/procedures/politique-sauvegardes#fichiers-des-applications) |
| 15/12/2026 | NAS DH2300 en service : partages SMB, réplique PBS `pve-replique`, accès par le tailnet | [ims-dh2300](/infrastructure/ims-dh2300) |
| 15/12/2026 | PBS 4.2 sur Debian 13 | [ims-pbs](/infrastructure/ims-pbs) |
| 15/12/2026 | Datastore PBS sur le SSD du NAS (`pve-ssd`), historique recopié ; ancien datastore du HDD retiré (environ 260 Go libérés) | [ims-pbs](/infrastructure/ims-pbs#datastores) |
| 01/12/2026 | HomeFlix : cross-seed sur deux trackers privés, déclenché à chaque téléchargement | [HomeFlix](/services/homeflix#cross-seed) |
| 10/11/2026 | Paperless-ngx : gestion documentaire, tailnet, OIDC Authentik avec groupes | [Paperless-ngx](/services/paperless) |
| 08/11/2026 | Mises à jour de seize services, dont trois de sécurité ; commande `just app-update` | [Administration avec ims-ops](/procedures/administration-ims-ops#mettre-à-jour-un-service-coolify) |
| 06/11/2026 | Expressions `wud.tag.include` vérifiées sur tous les conteneurs surveillés : 18 corrigées, dont Forgejo épinglé en 11.0.16 | [WUD](/services/whatsupdocker) |
| 04/11/2026 | HomeFlix en deux ressources Coolify, Bazarr, notifications Ntfy, redirection de port automatique, images à jour | [HomeFlix](/services/homeflix) |
| 03/11/2026 | Contrôles de sécurité : routeurs de `vpn-only.yaml`, TXT `_acme-challenge`, observation CrowdSec close | [Traefik](/reseau/traefik-proxy) |
| 03/11/2026 | Identifiants OVH du proxy sortis de Coolify (fichiers `_FILE`), nouvelle clé limitée à la zone DNS | [Traefik](/reseau/traefik-proxy#certificats) |
| 03/11/2026 | Images épinglées : Vaultwarden, Zipline, IT-Tools, Stirling PDF ; plus aucun service en `latest` | [WUD](/services/whatsupdocker) |
| 03/11/2026 | VM 102 et `lab-elo` ajoutées au pool de sauvegarde | [Politique de sauvegarde](/procedures/politique-sauvegardes) |
| 03/11/2026 | Alerte hors du homelab : battement de cœur des nœuds et de la VM 104 vers Healthchecks.io | [ADR-015](/history/adr/adr-015-alerte-externe-battement-de-coeur) |
| 01/11/2026 | Premiers tests de restauration (worker 105, VM 104) et commandes d'exploitation ims-ops | [Plan de reprise](/procedures/plan-reprise-activite-pra) |
| 25/10/2026 | Refonte de la documentation | [Contribuer](/reference/contribuer) |
| 25/10/2026 | Worker 105 repassé en IP fixe (`192.168.1.198`) | [Worker 105](/infrastructure/lxc-coolify-worker) |
| 24/10/2026 | Sauvegarde par pool et alertes Ntfy, y compris le worker et Home Assistant | [ADR-014](/history/adr/adr-014-sauvegarde-par-pool-unique) |
| 24/10/2026 | Création et destruction de VM par ims-ops, template 9001 | [Administration avec ims-ops](/procedures/administration-ims-ops) |
| 24/10/2026 | Termix raccordé au parc | [Termix](/services/termix) |
| 24/10/2026 | Sonde Uptime Kuma et bail réservé pour Home Assistant | [Home Assistant](/infrastructure/vm-home-assistant) |
| 23/10/2026 | Socle commun appliqué par ims-ops | [Socle commun](/infrastructure/socle-commun) |
| 23/10/2026 | Retrait de MergerFS | [ADR-012](/history/adr/adr-012-retrait-de-mergerfs) |
| 22/10/2026 | NAS et worker dans le tailnet | [Architecture réseau](/reseau/architecture-reseau) |
| 22/09/2026 | n8n | [n8n](/services/n8n) |
| 14/09/2026 | Home Assistant en VM, WUD | [Home Assistant](/infrastructure/vm-home-assistant), [WUD](/services/whatsupdocker) |
| 13/09/2026 | Enrôlement au tailnet par Authentik | [Headscale](/reseau/headscale-headplane) |
| 23/08/2026 | Cluster à deux nœuds | [Mac Mini](/infrastructure/mac-mini) |
| 22/08/2026 | CrowdSec et pare-feu applicatif | [CrowdSec](/reseau/crowdsec) |

Les chantiers plus anciens sont dans la [chronologie](/history/chronologie).
