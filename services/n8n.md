---
title: "n8n"
description: "Automatisation de flux : webhooks, appels d'API et scripts planifiés, en mode file d'attente avec un worker dédié."
icon: "diagram-project"
iconType: "duotone"
last_reviewed: "2026-11-08"
app_version: "3.7.2"
---

## Accès

Public : l'éditeur exige un compte natif avec double facteur, les webhooks restent ouverts.

<CardGroup cols={2}>
  <Card color="#16A34A" title="n8n" icon="diagram-project" href="https://automation.ims-world.fr">
    Éditeur de flux, identifiants, exécutions.
  </Card>
</CardGroup>

```bash
# Depuis la VM 104
cd /data/coolify/services/uifode0ypia57wbkyoertbxh/
docker compose ps
docker compose logs -f --tail=50 n8n n8n-worker task-runners
```

## Fiche

| Propriété | Valeur |
| --- | --- |
| Domaine | `automation.ims-world.fr` |
| Accès | Public ; comptes natifs avec double facteur ; `/webhook/*` et `/webhook-test/*` ouverts |
| Hôte | VM 104 |
| Coolify | UUID `uifode0ypia57wbkyoertbxh`, chemin `/data/coolify/services/uifode0ypia57wbkyoertbxh/` (modèle Coolify « n8n queue mode ») |
| Image | `n8nio/n8n:3.7.2` (interface et worker), `n8nio/runners:3.7.2` (même version que n8n), `postgres:16-alpine`, `redis:6-alpine` |
| Données | PostgreSQL (flux, identifiants chiffrés, exécutions) ; clé `N8N_ENCRYPTION_KEY` |
| Sauvegarde | Avec la VM 104 ; clé de chiffrement aussi dans Vaultwarden |
| Supervision | Sonde Uptime Kuma |
| Mise en service | 22/09/2026 |

## Fonctionnement

Mode file d'attente : l'interface reçoit, Redis transmet, le worker exécute.

```mermaid
flowchart LR
  client[Éditeur et webhooks] --> traefik[Traefik et CrowdSec]
  traefik --> web[n8n<br/>5678]
  web -->|file d'attente| redis[(Redis)]
  worker[n8n-worker] --> redis
  worker --> runners[task-runners<br/>Python, JS]
  web --> pg[(PostgreSQL)]
  worker --> pg
  class client externe
  class traefik reseau
  class web,worker,runners,redis,pg service
  classDef service fill:#e8f3eb,stroke:#2e6b3f,color:#1b2129
  classDef reseau fill:#fdf2e3,stroke:#a35a00,color:#1b2129
  classDef externe fill:#f1f2f4,stroke:#6b7480,color:#1b2129,stroke-dasharray:4 3
```

<CardGroup cols={2}>
  <Card color="#16A34A" title="n8n" icon="diagram-project">Interface, API et réception des webhooks ; place les exécutions dans la file.</Card>
  <Card color="#16A34A" title="n8n-worker" icon="gears">Exécute les flux de la file (`EXECUTIONS_MODE=queue`, `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS=true`).</Card>
  <Card color="#16A34A" title="task-runners" icon="code">Exécution isolée du code Python et JavaScript des nœuds (broker sur le port 5679).</Card>
  <Card color="#16A34A" title="redis" icon="layer-group">File d'attente.</Card>
  <Card color="#8B5CF6" title="postgresql" icon="database">Base.</Card>
</CardGroup>

**Choix : authentification native.** La connexion OIDC est réservée à l'offre Enterprise de n8n, et un forward-auth bloquerait les webhooks entrants en les redirigeant vers la page de connexion. Le compte propriétaire a un mot de passe fort et le double facteur ; CrowdSec filtre en amont.

## Variables importantes

| Variable Coolify | Rôle | Consigne |
| --- | --- | --- |
| `SERVICE_PASSWORD_ENCRYPTION` | Clé de chiffrement des identifiants (`N8N_ENCRYPTION_KEY`) | Conservée dans Vaultwarden : sans elle, une base restaurée est inutilisable |
| `SERVICE_PASSWORD_N8N` | Jeton interne des task-runners | Généré par Coolify |
| `SERVICE_PASSWORD_POSTGRES`, `SERVICE_USER_POSTGRES` | Accès à la base | Générés par Coolify |
| `GENERIC_TIMEZONE`, `TZ` | Fuseau des déclencheurs planifiés | `UTC` par défaut dans le modèle ; à passer à `Europe/Paris` pour des horaires locaux |

Le compose complet est celui du modèle Coolify, visible dans la ressource.

## Données et sauvegarde

La base est sauvegardée avec la VM 104. Export ponctuel :

```bash
docker exec -t $(docker ps -qf "name=postgresql-uifode0ypia57wbkyoertbxh") pg_dump -U n8n -d n8n -F c > n8n-$(date +%F).dump
```

## Exploitation

La branche 3 est en service depuis le 17/12/2026. Sa protection SSRF bloque par défaut la plage du tailnet (`100.64.0.0/10`) : aucune exception n'est déclarée dans les variables Coolify, et aucun flux n'appelle un service du tailnet (constaté le 24/12/2026).

<Warning>
Un flux qui doit joindre un service du tailnet (adresse `100.64.x.x`, ou domaine restreint au tailnet) échoue tant qu'une exception n'est pas déclarée dans la configuration SSRF de n8n. Déclarer l'exception la plus étroite possible (l'hôte visé, pas toute la plage), puis redéployer.
</Warning>

L'image `n8nio/runners` suit la version de n8n et se met à jour en même temps.

Si le volume d'exécutions grossit, activer l'élagage dans les variables Coolify :

```env
EXECUTIONS_DATA_PRUNE=true
EXECUTIONS_DATA_MAX_AGE=168
EXECUTIONS_DATA_PRUNE_MAX_COUNT=50000
```

## Pièges connus

Chaque piège donne le symptôme observé, sa cause et la correction.

<AccordionGroup>
  <Accordion title="Déclencheur planifié décalé d'une ou deux heures">
    **Cause** : fuseau `UTC` par défaut.

    **Solution** : `GENERIC_TIMEZONE=Europe/Paris` et `TZ=Europe/Paris`.
  </Accordion>
  <Accordion title="Identifiants illisibles après une restauration">
    **Cause** : clé de chiffrement différente.

    **Solution** : restaurer `SERVICE_PASSWORD_ENCRYPTION` depuis Vaultwarden.
  </Accordion>
</AccordionGroup>

## Voir aussi

<CardGroup cols={2}>
  <Card color="#FF6B00" title="Matrice d'exposition" icon="table-cells" href="/reseau/matrice-securite-exposition">Zone et authentification de chaque service.</Card>
</CardGroup>
