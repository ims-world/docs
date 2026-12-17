---
title: "Bark"
description: "Serveur de notifications push pour iPhone : reçoit les alertes Grafana en plus de Ntfy, en test pour le remplacer progressivement."
icon: "bell-on"
iconType: "duotone"
last_reviewed: "2026-12-16"
app_version: "v2.4.0"
---

import { ips, domains } from "/snippets/variables.mdx";

## Rôle

Bark relaie les notifications des outils du homelab vers l'application iOS Bark, par le service push d'Apple (APNs). Mis en test le 16/12/2026 ; il reçoit les alertes Grafana en plus de [Ntfy](/services/ntfy), qui reste le canal commun à toutes les alertes tant que la migration n'est pas faite.

## Accès

Restreint au tailnet. L'application iOS ne joint le serveur que pour enregistrer l'appareil : les notifications arrivent ensuite sur le téléphone même hors du tailnet.

<CardGroup cols={2}>
  <Card title="Serveur Bark" icon="server" color="#16A34A" href="https://bark.ims-world.fr">
    Pas d'interface web : la racine répond `OK`.
  </Card>
  <Card title="Application iOS" icon="mobile" color="#16A34A">
    Serveur `https://bark.ims-world.fr`, ajouté avec Tailscale actif. L'application affiche la clé de l'appareil.
  </Card>
</CardGroup>

```bash
# Depuis la VM 104
docker logs --tail 100 -f bark-server-74mnyukfb4n7xwbg4yf5m8ko
curl https://bark.ims-world.fr/<clé>/<titre>/<message>
```

## Fiche

| Propriété | Valeur |
| --- | --- |
| Domaine | `bark.ims-world.fr` |
| Accès | Tailnet (routeur `bark-admin` dans `vpn-only.yaml`) ; pas d'authentification, la clé de l'appareil fait office de secret ; voir la [matrice](/reseau/matrice-securite-exposition) |
| Hôte | VM 104 |
| Coolify | UUID `74mnyukfb4n7xwbg4yf5m8ko`, chemin `/data/coolify/services/74mnyukfb4n7xwbg4yf5m8ko/` |
| Image | `finab/bark-server:v2.4.0` |
| Données | Volume local `bark-data` (`/data`) : base des appareils enregistrés |
| Sauvegarde | Sauvegarde de la VM 104 (pool `backup`) |
| Supervision | Labels WUD |
| Mise en service | 16/12/2026 |

## Fonctionnement

Un émetteur appelle le serveur avec la clé de l'appareil ; le serveur transmet à APNs, qui livre la notification au téléphone.

```mermaid
flowchart LR
  emetteur[Émetteur du homelab] -->|HTTPS, tailnet| bark[Bark, VM 104]
  bark -->|APNs| apple[Apple]
  apple --> iphone[iPhone]
  iphone -.->|enregistrement, tailnet| bark
  class emetteur,bark service
  class apple,iphone externe
  classDef service fill:#e8f3eb,stroke:#2e6b3f,color:#1b2129
  classDef externe fill:#f1f2f4,stroke:#6b7480,color:#1b2129,stroke-dasharray:4 3
```

Le compose ne publie aucun port et ne porte aucun label de routage Traefik : le champ **Domains** de Coolify reste vide et le routage passe par `vpn-only.yaml` ([procédure](/procedures/securiser-service-vpn-only)).

Grafana est le seul émetteur. Il publie sur `/push` par un webhook du point de contact « Ntfy alerting ». Le groupe et le niveau dépendent de la gravité de l'alerte ([tableau des gravités](/services/monitoring#alertes)). Le niveau `critical` sonne même en mode silencieux ou Ne pas déranger.

<Note>
La clé de l'appareil est enregistrée en clair dans le point de contact : tout administrateur de Grafana peut la lire.
</Note>

## Données et sauvegarde

La base `bbolt` du volume `bark-data` contient les clés et jetons APNs des appareils enregistrés. Sauvegardée avec la VM 104. Une perte oblige à réenregistrer chaque appareil dans l'application, ce qui change les clés à reporter dans les émetteurs.

## Exploitation

Les appels se font en HTTPS depuis n'importe quelle machine du tailnet.

<AccordionGroup>
  <Accordion title="Envoyer une notification de test" icon="paper-plane">
    ```bash
    curl https://bark.ims-world.fr/<clé>/Test/Bonjour
    # Avec groupe, son et niveau d'interruption
    curl "https://bark.ims-world.fr/<clé>/<titre>/<message>?group=<groupe>&level=timeSensitive"
    ```
    Couper Tailscale sur le téléphone puis relancer l'appel : la notification doit arriver quand même.
  </Accordion>
  <Accordion title="Enregistrer un nouvel appareil" icon="mobile">
    Activer Tailscale sur l'appareil, ouvrir l'application Bark, ajouter le serveur `https://bark.ims-world.fr`, puis relever la clé affichée.
  </Accordion>
  <Accordion title="Changer la clé de l'appareil dans Grafana" icon="key">
    Dans Grafana, ouvrir le point de contact « Ntfy alerting », puis le webhook dont l'URL est `https://bark.ims-world.fr/push`. Remplacer la variable `device_key` du message personnalisé, puis envoyer un test.
  </Accordion>
</AccordionGroup>

## Pièges connus

<AccordionGroup>
  <Accordion title="L'adresse du serveur affiche seulement OK">
    **Cause** : comportement normal, Bark n'a pas d'interface web.

    **Solution** : tester l'envoi avec la clé de l'appareil.
  </Accordion>
</AccordionGroup>

## Voir aussi

<CardGroup cols={2}>
  <Card title="Supervision" icon="chart-line" color="#16A34A" href="/services/monitoring">Règles d'alerte et gravités.</Card>
  <Card title="Ntfy" icon="bell" color="#16A34A" href="/services/ntfy">Canal commun à toutes les alertes du homelab.</Card>
  <Card title="Restreindre un service au tailnet" icon="lock" color="#8B5CF6" href="/procedures/securiser-service-vpn-only">Routeur `vpn-only.yaml`.</Card>
</CardGroup>
