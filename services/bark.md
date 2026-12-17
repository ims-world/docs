---
title: "Bark"
description: "Serveur de notifications push pour iPhone : reçoit les alertes Grafana en plus de Ntfy."
icon: "mobile"
iconType: "duotone"
last_reviewed: "2026-12-16"
app_version: "v2.4.0"
---

## Accès

Le serveur n'a pas d'interface web : la réception se fait dans l'application iOS Bark.

<CardGroup cols={2}>
  <Card color="#16A34A" title="Application mobile" icon="mobile">
    Serveur `https://bark.ims-world.fr`. L'application affiche la clé de l'appareil dans ses URL d'exemple.
  </Card>
</CardGroup>

```bash
# État du serveur
curl https://bark.ims-world.fr/ping
# Notification de test
curl -H "Content-Type: application/json" -d '{"device_key":"<clé>","title":"Test","body":"Essai"}' https://bark.ims-world.fr/push
```

## Fiche

| Propriété | Valeur |
| --- | --- |
| Domaine | `bark.ims-world.fr` |
| Accès | Sans compte ni jeton : la clé de l'appareil suffit pour lui envoyer un message |
| Hôte | VM 104 |
| Coolify | UUID `74mnyukfb4n7xwbg4yf5m8ko`, chemin `/data/coolify/services/74mnyukfb4n7xwbg4yf5m8ko/` |
| Image | `finab/bark-server:v2.4.0` |
| Données | Clés des appareils enregistrés |
| Sauvegarde | Avec la VM 104 |
| Supervision | Aucune sonde Uptime Kuma |
| Mise en service | 16/12/2026 |

## Fonctionnement

Grafana est le seul émetteur. Il publie sur `/push` par un webhook du point de contact « Ntfy alerting ». Le serveur transmet ensuite la notification à l'iPhone par le service push d'Apple.

Le groupe et le niveau dépendent de la gravité de l'alerte ([tableau des gravités](/services/monitoring#alertes)). Le niveau `critical` sonne même en mode silencieux ou Ne pas déranger.

<Note>
La clé de l'appareil est enregistrée en clair dans le point de contact : tout administrateur de Grafana peut la lire.
</Note>

## Données et sauvegarde

Sauvegardé avec la VM 104. Une perte oblige à réenregistrer l'appareil dans l'application, puis à reporter sa clé dans Grafana si elle a changé.

## Exploitation

Les réglages se font dans Grafana.

<AccordionGroup>
  <Accordion title="Changer la clé de l'appareil">
    Dans Grafana, ouvrir le point de contact « Ntfy alerting », puis le webhook dont l'URL est `https://bark.ims-world.fr/push`. Remplacer la variable `device_key` du message personnalisé, puis envoyer un test.
  </Accordion>
</AccordionGroup>

## Pièges connus

Sans objet.

## Voir aussi

<CardGroup cols={2}>
  <Card color="#16A34A" title="Supervision" icon="chart-line" href="/services/monitoring">Règles d'alerte et gravités.</Card>
  <Card color="#16A34A" title="Ntfy" icon="bell" href="/services/ntfy">Canal commun à toutes les alertes du homelab.</Card>
</CardGroup>
