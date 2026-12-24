---
title: "CrowdSec"
description: "Détection d'intrusions et pare-feu applicatif devant Traefik, avec une interface locale de gestion des bannissements."
icon: "shield-check"
iconType: "duotone"
last_reviewed: "2026-11-08"
app_version: "v1.8.2 / 2026.11.12"
---

## Accès

Interface restreinte au tailnet. Les opérations courantes passent par `cscli`, depuis la VM 104.

<CardGroup cols={2}>
  <Card color="#FF6B00" title="Interface CrowdSec" icon="shield-check" href="https://shield.ims-world.fr">
    Alertes, bouncers, bannissements et débannissements.
  </Card>
</CardGroup>

```bash
# Depuis la VM 104
alias cscli="docker exec -it crowdsec-8bqmp4lkzgfoooqx0wrndfkt cscli"
cscli decisions list
cscli decisions delete --ip <ip>
cscli allowlists list
cscli metrics
cscli bouncers list
```

## Fiche

| Propriété | Valeur |
| --- | --- |
| Domaine | `shield.ims-world.fr` (interface) |
| Accès | Tailnet ; OIDC Authentik, rôle administrateur |
| Hôte | VM 104 |
| Coolify | UUID `8bqmp4lkzgfoooqx0wrndfkt`, chemin `/data/coolify/services/8bqmp4lkzgfoooqx0wrndfkt/` |
| Image | `crowdsecurity/crowdsec:v1.8.2`, `ghcr.io/theduffman85/crowdsec-web-ui:2026.11.12` ; plugin Traefik `crowdsec-bouncer-traefik-plugin` v1.6.0 |
| Données | `config/` (`/etc/crowdsec`), `data/` (base SQLite des alertes et décisions), `webui-data/` |
| Sauvegarde | Avec la VM 104 |
| Supervision | Métriques (port 6060) dans Prometheus, tableau Grafana « CrowdSec — IMS-WORLD » |
| Mise en service | 22/08/2026 |

## Fonctionnement

L'agent lit les journaux et décide ; Traefik applique les décisions et soumet les requêtes à AppSec.

```mermaid
flowchart LR
  requete[Requête] --> traefik[Traefik]
  traefik -->|décisions, toutes les 60 s| bouncer[Bouncer]
  traefik -->|inspection| appsec[AppSec<br/>port 7422]
  agent[Agent CrowdSec] -->|journaux Docker| lapi[API locale]
  bouncer --> lapi
  ui[Interface] --> lapi
  class requete externe
  class traefik,bouncer reseau
  class appsec,agent,lapi,ui service
  classDef service fill:#e8f3eb,stroke:#2e6b3f,color:#1b2129
  classDef reseau fill:#fdf2e3,stroke:#a35a00,color:#1b2129
  classDef externe fill:#f1f2f4,stroke:#6b7480,color:#1b2129,stroke-dasharray:4 3
```

- L'agent lit les journaux des conteneurs par le socket Docker (`source: docker`), un fichier d'acquisition par conteneur dans `/etc/crowdsec/acquis.d/`.
- Le bouncer, plugin de Traefik, applique les décisions à tous les points d'entrée. Mode `stream` : copie locale des décisions, synchronisée toutes les 60 secondes, sans latence par requête.
- `updateMaxFailure: -1` : si l'agent s'arrête, le trafic passe (fail-open, validé par un arrêt de 90 secondes).

## Pare-feu applicatif (AppSec)

| Niveau | Règles | Effet |
| --- | --- | --- |
| En ligne | `appsec-virtual-patching`, `appsec-generic-rules` | Requête malveillante bloquée immédiatement (injections, traversée de chemin, CVE connues) |
| Hors ligne | `appsec-crs` (OWASP CRS) | Alertes journalisées, **sans bannissement** |

Le scénario `crowdsecurity/crowdsec-appsec-outofband` ne bannit plus : il produisait des faux positifs en série sur Grafana, Jellyfin et Patrimo ([incident du 26/08/2026](/history/incidents/2026-08-26-faux-positifs-crowdsec-appsec-outofband)). Le profil correspondant, en tête de `/etc/crowdsec/profiles.yaml`, a `on_success: continue` sans remédiation. Les bannissements pour force brute et balayage restent actifs.

## Listes d'exemption

| Liste | Plage | Raison |
| --- | --- | --- |
| `tailscale` | `100.64.0.0/10` | Ne jamais bloquer l'administration |
| `home-lan` | `192.168.1.0/24` | Requêtes du LAN qui reviennent par la Bbox |

Les événements de ces plages restent journalisés ; seul le bannissement est neutralisé.

## Interface locale

L'interface parle à l'API locale avec un compte machine dédié (`cscli machines add crowdsec-web-ui`). Elle remplace la console en ligne de CrowdSec, qui ne permet pas de gérer les décisions sur l'offre gratuite.

Sa configuration est dans `webui-data/config.yaml`, qui fait foi : depuis la version 2026.10.12, il l'emporte sur les réglages enregistrés depuis l'interface. Les secrets n'y figurent pas, seulement des références à des variables du conteneur.

| Réglage | Valeur |
| --- | --- |
| Émetteur OIDC | `https://auth.ims-world.fr/application/o/shield/` |
| Secret OIDC | Variable Coolify `CROWDSEC_WEBUI_OIDC_SECRET`, référencée par `clientSecret.env` |
| Groupes administrateurs | `authentik Admins`, `admins` ; tout autre utilisateur est refusé (`unmatchedRole: deny`) |
| Mot de passe de l'API locale | Variable `CROWDSEC_PASSWORD`, référencée par `password.env` |
| Connexion par mot de passe | Désactivée : aucun accès de secours hors OIDC |

Les autres variables du compose (`CROWDSEC_URL`, `CROWDSEC_USER`, `CROWDSEC_PROMETHEUS_URL`, `AUTH_ENABLED`) sont obsolètes et ignorées ; le journal de démarrage les signale. Après une modification de `config.yaml`, redémarrer le conteneur de l'interface suffit, sauf si une nouvelle variable doit être transmise : redéployer alors la ressource.

## Données et sauvegarde

Données en bind-mounts sur la VM 104, sauvegardées avec elle. Perdre la base efface l'historique des alertes et les décisions en cours, sans autre conséquence.

## Exploitation

Après une modification du plugin (mode, clé, seuils), recréer Traefik : la relecture à chaud ne suffit pas.

```bash
docker compose -f /data/coolify/proxy/docker-compose.yml up -d --force-recreate
```

## Pièges connus

Chaque piège donne le symptôme observé, sa cause et la correction.

<AccordionGroup>
  <Accordion title="Latence, coupures WebSocket">
    **Cause** : bouncer en mode `live`.

    **Solution** : mode `stream`.
  </Accordion>
  <Accordion title="Site entièrement bloqué quand l'agent s'arrête">
    **Cause** : `updateMaxFailure` à `0` (valeur par défaut).

    **Solution** : `-1`.
  </Accordion>
  <Accordion title="Une acquisition ne lit rien">
    **Cause** : ancre `^` dans `container_name_regexp` : les noms Docker commencent par `/`.

    **Solution** : `".*traefik.*"`.
  </Accordion>
  <Accordion title="Le parseur Authentik échoue">
    **Cause** : il attend du syslog, pas des journaux Docker.

    **Solution** : ne pas utiliser `firix/authentik` en acquisition Docker.
  </Accordion>
  <Accordion title="Le bouncer Traefik ne filtre plus après un nettoyage des bouncers">
    **Cause** : `cscli bouncers delete traefik-bouncer` supprime aussi les entrées `traefik-bouncer@<ip>` créées à chaque changement d'IP du proxy, dont celle en service (constaté le 24/12/2026). Le trafic passe (fail-open), sans filtrage.

    **Solution** : supprimer une entrée par son nom complet (`traefik-bouncer@<ip>`), jamais par le nom court. Pour rétablir, recréer le bouncer avec la clé de `crowdsec.yml` : `cscli bouncers add traefik-bouncer --key <clé>`, puis vérifier `last_pull` dans `cscli bouncers list`.
  </Accordion>
</AccordionGroup>

## Voir aussi

<CardGroup cols={2}>
  <Card color="#FF6B00" title="Traefik" icon="route" href="/reseau/traefik-proxy">Reverse proxy et routeurs.</Card>
  <Card color="#3B82F6" title="Socle commun des hôtes" icon="layer-group" href="/infrastructure/socle-commun">Fail2ban sur les hôtes.</Card>
</CardGroup>
