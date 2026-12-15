---
title: "Incident du 24/11/2026 — NAS et PBS sans résolution DNS"
description: "Quad9, seul DNS du NAS et du PBS, a cessé de répondre aux requêtes venant de France ; la panne a été découverte huit jours plus tard."
icon: "triangle-exclamation"
iconType: "duotone"
last_reviewed: "2026-12-02"
---

## Résumé

| Propriété | Valeur |
| --- | --- |
| Date | 24/11/2026 |
| Durée | Huit jours, jusqu'au 02/12/2026 à 21:47 |
| Impact | NAS (LXC 100) et PBS (LXC 103) sans résolution de noms : mises à jour et notifications du PBS vers Ntfy, effet sur les sauvegardes à confirmer. VM 104 maintenue par la Bbox, son second DNS |
| Détection | Fortuite : diagnostic d'un indexeur injoignable dans Prowlarr |
| Statut | Résolu provisoirement |

## Chronologie

| Heure | Fait |
| --- | --- |
| 24/11/2026 | Quad9 cesse de répondre aux requêtes venant de France |
| 02/12, 21:40 | Prowlarr ne résout pas un domaine : `DNS server returned general failure` |
| 21:42 | `9.9.9.9` répond `REFUSED` à toute requête, y compris `google.com` ; la VM 104 résout par la Bbox |
| 21:46 | NAS et PBS : `9.9.9.9` comme seul DNS, `getent hosts deb.debian.org` échoue |
| 21:47 | NAS et PBS : `1.1.1.1` et `192.168.1.254` déclarés, appliqués sans redémarrage |
| 21:50 | VM 104 : `1.1.1.1` et `1.0.0.1` appliqués en mémoire (`resolvectl`) |

## Cause

Le NAS et le PBS n'avaient qu'un résolveur, Quad9, déclaré dans Proxmox. Quad9 a quitté la France à la suite d'une décision du tribunal judiciaire de Paris. Aucun contrôle ne vérifiait la résolution effective sur ces deux hôtes : la configuration restait conforme alors que plus aucun nom ne se résolvait.

## Correction

Depuis `pve`, réglage persistant dans Proxmox, puis appliqué en direct pour éviter de redémarrer le NAS :

```bash
for ct in 100 103; do
  sudo pct set $ct -nameserver "1.1.1.1 192.168.1.254"
  sudo pct exec $ct -- sh -c 'printf "nameserver 1.1.1.1\nnameserver 192.168.1.254\n" > /etc/resolv.conf'
done
```

VM 104, réglage temporaire, perdu au redémarrage :

```bash
IF=$(ip route show default | awk '{print $5; exit}')
sudo resolvectl dns $IF 1.1.1.1 1.0.0.1
```

## Actions

| Action | Statut | Lien |
| --- | --- | --- |
| Harmoniser le DNS de tout le parc sur Cloudflare, déclaré par ims-ops | <Icon icon="clock" color="#FF6B00" /> À faire | [ADR-016](/history/adr/adr-016-resolveur-dns-cloudflare) |
| Vérifier les tâches de sauvegarde et les notifications du PBS du 24/11 au 02/12 | <Icon icon="clock" color="#FF6B00" /> À faire | [ims-pbs](/infrastructure/ims-pbs) |
| Contrôler la résolution effective sur chaque hôte dans `just health` | <Icon icon="clock" color="#FF6B00" /> À faire | [Administration avec ims-ops](/procedures/administration-ims-ops) |

## Leçons

- Un résolveur public gratuit peut cesser de servir un pays du jour au lendemain.
- Une configuration conforme ne prouve pas que le service fonctionne : le contrôle porte sur la résolution d'un nom, pas sur le contenu de `resolv.conf`.
