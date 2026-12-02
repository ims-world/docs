---
title: "ADR-016 — Résolveur DNS unique : Cloudflare"
description: "Tous les hôtes du homelab interrogent Cloudflare (1.1.1.1, puis 1.0.0.1), déclaré explicitement par ims-ops ; Quad9 ne répond plus depuis la France."
icon: "scale-balanced"
iconType: "duotone"
last_reviewed: "2026-12-02"
---

## Statut

Proposé — 02/12/2026.

## Contexte

Trois résolveurs coexistaient : la Bbox pour les nœuds et le worker 105, Quad9 pour le NAS et le PBS, Cloudflare pour les VM créées par `just vm`. La VM 104 interrogeait Quad9, puis la Bbox. La feuille de route prévoyait d'harmoniser le parc sur Quad9.

Depuis le 24/11/2026, Quad9 refuse toutes les requêtes venant de France, à la suite d'une décision du tribunal judiciaire de Paris. Le NAS et le PBS, qui n'avaient que Quad9, sont restés huit jours sans résolution de noms ([incident du 24/11/2026](/history/incidents/2026-11-24-dns-quad9-nas-pbs)).

La Bbox résout les noms, mais applique les blocages imposés aux opérateurs français. Un hôte qui la combine avec un autre résolveur obtient des réponses différentes selon le serveur interrogé, comme la VM 104.

## Décision

| Sujet | Décision |
| --- | --- |
| Résolveurs | `1.1.1.1`, puis `1.0.0.1` (Cloudflare) |
| Portée | Nœuds `pve` et `pve-macmini`, NAS (LXC 100), PBS (LXC 103), VM 104, worker (LXC 105), Home Assistant (VM 106), VM créées par `just vm` |
| Exclusions | `lab-elo` (VM d'un tiers) ; Gluetun, qui interroge déjà Cloudflare par son propre résolveur chiffré |
| Déclaration | Par ims-ops pour tous les hôtes enrôlés ; `pct set <ct> -nameserver` pour les conteneurs LXC. Aucun DNS reçu de la Bbox par DHCP ou par les annonces IPv6 |
| Tailscale | Inchangé : sans le DNS du tailnet |
| Contrôle | `just health` vérifie la résolution effective d'un nom public sur chaque hôte, pas seulement la configuration |

## Alternatives écartées

| Option | Raison du rejet |
| --- | --- |
| Quad9 | Ne répond plus depuis la France depuis le 24/11/2026 |
| Bbox | Applique les blocages imposés aux opérateurs ; réglage hors de ims-ops |
| Cloudflare avec la Bbox en secours | Réponses différentes selon le serveur interrogé |
| Google, DNS4EU | Appliquent les mêmes blocages que la Bbox |
| Résolveur récursif local (Unbound) | Reporté : un service de plus à superviser, et un point de défaillance interne. Inscrit à la [feuille de route](/roadmap#à-évaluer) |

## Conséquences

- Un seul comportement de résolution sur tout le parc, déclaré au même endroit.
- Dépendance à un seul opérateur, américain, contraire à la préférence pour des solutions auto-hébergées. Une panne de Cloudflare prive tout le parc de résolution.
- Cloudflare est lui aussi visé par des demandes de blocage en France. Si son service change, la bascule se fait vers un résolveur récursif local.
