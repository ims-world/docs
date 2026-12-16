---
title: "Uptime Kuma"
description: "Sondes de disponibilité des services et des hôtes, avec alertes sur Ntfy et export des mesures vers Prometheus."
icon: "heart-pulse"
iconType: "duotone"
last_reviewed: "2026-11-08"
app_version: "v2.5.12"
---

## Accès

Public, derrière une connexion Authentik réservée aux administrateurs.

<CardGroup cols={2}>
  <Card color="#16A34A" title="Uptime Kuma" icon="heart-pulse" href="https://status.ims-world.fr">
    Sondes, historique, notifications.
  </Card>
</CardGroup>

```bash
# Depuis la VM 104
cd /data/coolify/services/il53bmpdybmss5q14sfy0umm/ && docker compose logs -f --tail=100
```

## Fiche

| Propriété | Valeur |
| --- | --- |
| Domaine | `status.ims-world.fr` |
| Accès | Public ; forward-auth Authentik (administrateurs) |
| Hôte | VM 104 |
| Coolify | UUID `il53bmpdybmss5q14sfy0umm`, chemin `/data/coolify/services/il53bmpdybmss5q14sfy0umm/` |
| Image | `louislam/uptime-kuma:2.5.12` |
| Données | Base SQLite |
| Sauvegarde | Avec la VM 104 |
| Supervision | Exporte ses mesures vers Prometheus |
| Mise en service | 11/08/2026 |

## Fonctionnement

Uptime Kuma tourne dans le réseau Docker de la VM 104, pas dans le tailnet. Trois familles de sondes :

<CardGroup cols={3}>
  <Card color="#16A34A" title="Services publics" icon="globe">Domaine public en HTTPS (Authentik, Vaultwarden, Headscale, Jellyfin, Seerr, Immich, Ntfy…) : teste le chemin complet, certificat compris.</Card>
  <Card color="#16A34A" title="Services restreints" icon="lock">Nom du conteneur sur le réseau Docker : par le domaine, la sonde serait refusée par `vpn-only` (fausse panne).</Card>
  <Card color="#16A34A" title="Hôtes et hors Docker" icon="server">Port TCP, ou HTTP sur le LAN pour Home Assistant : un ping prouve que la machine répond, pas le service.</Card>
</CardGroup>

Sondes internes :

| Service | Adresse |
| --- | --- |
| qBittorrent | `http://gluetun-hnvmipjmlpu1cn8zqxmccskr:8080` (qBittorrent partage le réseau de Gluetun) |
| Prowlarr | `http://prowlarr-hnvmipjmlpu1cn8zqxmccskr:9696` |
| Radarr | `http://radarr-hnvmipjmlpu1cn8zqxmccskr:7878` |
| Sonarr | `http://sonarr-hnvmipjmlpu1cn8zqxmccskr:8989` |
| Bazarr | `http://bazarr-hnvmipjmlpu1cn8zqxmccskr:6767/api/system/ping` |
| Grafana | `http://grafana-rrw19kmye6gng961igtzqpgw:3000` |
| Coolify | `http://coolify:8080` |

Sondes d'infrastructure : `100.64.0.9:8006` (Proxmox), `100.64.0.2:8007` (PBS), `192.168.1.50:445` (SMB), `192.168.1.53:9999` (interface web du DH2300), `http://192.168.1.131:80` (Home Assistant, par le LAN : le domaine est réservé au tailnet).

## Alertes

Notifications sur le topic Ntfy `ims-alerts`, jeton dédié, priorité urgente. Modèles LiquidJS :

```liquid
{% if status == "Down" %}PANNE{% elsif status == "Up" %}RÉTABLI{% else %}{{ status }}{% endif %} — {{ name }}
```

```liquid
{{ name }} ({{ hostnameOrURL }})
{{ msg }}
{% if heartbeatJSON %}Latence : {{ heartbeatJSON.ping }} ms{% endif %}
```

## Export vers Prometheus

Prometheus lit `/metrics` avec une authentification basique ; la clé est dans `config/uptime-kuma-api-key.txt` du service Supervision, montée en lecture seule.

```yaml
# prometheus.yml (service Supervision)
- job_name: 'uptime-kuma'
  basic_auth:
    username: 'uptimekuma'
    password_file: /etc/prometheus/secrets/kuma-api-key
  static_configs:
    - targets: ['uptime-kuma-il53bmpdybmss5q14sfy0umm:3001']
```

Mesures exportées : `monitor_status`, `monitor_response_time_seconds`, `monitor_uptime_ratio`, `monitor_cert_days_remaining`, `monitor_cert_is_valid`. Elles alimentent les tableaux « Accueil », « Services » et « Réseau » de [Grafana](/services/monitoring).

## Données et sauvegarde

Base SQLite sauvegardée avec la VM 104.

## Exploitation

Ajouter une sonde pour chaque nouveau service (étape de [Déployer un service](/procedures/deploiement-service)).

## Pièges connus

Chaque piège donne le symptôme observé, sa cause et la correction.

<AccordionGroup>
  <Accordion title="/metrics en erreur (Added label X is not included in initial labelset)">
    **Cause** : étiquette créée pendant que le conteneur tourne.

    **Solution** : `docker restart uptime-kuma-il53bmpdybmss5q14sfy0umm`.
  </Accordion>
  <Accordion title="Fausse panne sur un service restreint">
    **Cause** : sonde par le domaine, refusée par `vpn-only`.

    **Solution** : sonder le conteneur directement.
  </Accordion>
</AccordionGroup>

## Voir aussi

<CardGroup cols={2}>
  <Card color="#16A34A" title="Supervision" icon="chart-line" href="/services/monitoring">Métriques, journaux et alertes.</Card>
  <Card color="#16A34A" title="Ntfy" icon="bell" href="/services/ntfy">Réception des alertes.</Card>
</CardGroup>
