---
title: "Protéger une application par forward-auth"
description: "Placer une application sans authentification derrière le SSO Authentik, par le middleware forward-auth de Traefik et l'outpost Authentik."
icon: "shield-keyhole"
iconType: "duotone"
last_reviewed: "2026-10-25"
---

Durée : 20 minutes · Risque : faible · Interruption de service : quelques secondes au redéploiement

## Quand l'utiliser

Pour une application web exposée qui n'a ni authentification propre ni support OIDC (IT-Tools, Stirling PDF, Uptime Kuma, Dozzle). Le principe est décrit dans l'[ADR-002](/history/adr/adr-002-pattern-forward-auth-authentik). Si l'application gère OIDC, préférer l'[intégration OIDC](/procedures/integration-service-authentik-oidc).

```mermaid
sequenceDiagram
  participant U as Utilisateur
  participant T as Traefik
  participant O as Outpost Authentik
  participant A as Application
  U->>T: GET https://app.ims-world.fr
  T->>O: Vérification de session
  alt Pas de session
    O-->>T: 401 et redirection
    T-->>U: Redirection vers auth.ims-world.fr
  else Session valide
    O-->>T: 200 et en-têtes X-authentik-*
    T->>A: Requête transmise
    A-->>U: Réponse
  end
```

## Prérequis

- Compte administrateur Authentik.
- Application déployée dans Coolify, attachée au réseau Docker `coolify`.

## Étapes

<Steps>
  <Step title="Créer le fournisseur proxy">
    Dans Authentik : **Applications → Providers → Create**, type **Proxy Provider** :
    - **Name** : `Provider - <application>` ;
    - **Authorization flow** : `default-authorization-flow` ;
    - mode **Forward auth (single application)** ;
    - **External host** : `https://<sous-domaine>.ims-world.fr`.
  </Step>
  <Step title="Créer l'application">
    **Applications → Applications → Create** : nom, slug, et le fournisseur créé.
  </Step>
  <Step title="Restreindre l'accès">
    Dans l'application, onglet **Policy / Group / User Bindings**, lier les groupes autorisés : administrateurs pour un outil d'administration, `membres` ou `invites` pour un outil partagé (voir la [matrice](/reseau/matrice-securite-exposition#droits-par-groupe-authentik)).
  </Step>
  <Step title="Rattacher l'application à l'outpost">
    **Applications → Outposts**, éditer `ak-outpost-ims-outpost`, ajouter l'application, **Update**.
  </Step>
  <Step title="Déclarer le middleware dans le compose">
    Dans Coolify, renseigner le champ **Domains** du service (`https://<sous-domaine>.ims-world.fr`), puis compléter son compose avec la seule définition du middleware :

    ```yaml
    labels:
      - traefik.http.middlewares.authentik-<app>.forwardauth.address=http://ak-outpost-ims-outpost:9000/outpost.goauthentik.io/auth/traefik
      - traefik.http.middlewares.authentik-<app>.forwardauth.trustForwardHeader=true
      - traefik.http.middlewares.authentik-<app>.forwardauth.authResponseHeaders=X-authentik-username,X-authentik-groups,X-authentik-email,X-authentik-name,X-authentik-uid
    ```

    Coolify ajoute aux routeurs qu'il génère depuis **Domains** tout middleware défini dans les labels du service. Ne pas déclarer de routeur `traefik.http.routers.<app>.*` à la main : il double celui de Coolify, et Traefik l'écarte avec l'erreur « cannot be linked automatically with multiple Services » (constaté et corrigé sur IT-Tools et Stirling PDF le 24/12/2026). Redéployer.

    Si le service est aussi restreint au tailnet, son routeur vit dans `vpn-only.yaml`, le champ **Domains** reste vide et le middleware y est ajouté avec le suffixe `@docker` (voir [Restreindre un service au tailnet](/procedures/securiser-service-vpn-only)).
  </Step>
  <Step title="Mettre à jour la matrice">
    Ajouter le service dans la [matrice d'exposition](/reseau/matrice-securite-exposition).
  </Step>
</Steps>

## Vérification

1. Sur la VM 104, vérifier que le routeur généré porte le middleware : `docker inspect <conteneur> --format '{{json .Config.Labels}}' | jq -r 'to_entries[] | select(.key | test("routers.*middlewares")) | "\(.key)=\(.value)"'` doit afficher `authentik-<app>` sur le routeur `https-0-…`.
2. En navigation privée, ouvrir `https://<sous-domaine>.ims-world.fr` : redirection vers `auth.ims-world.fr`.
3. Se connecter avec un compte autorisé : retour sur l'application.
4. Se connecter avec un compte non autorisé : page d'accès refusé d'Authentik.

## Retour arrière

Retirer les labels du middleware du compose et redéployer ; supprimer l'application et le fournisseur dans Authentik.

## Dépannage

| Symptôme | Cause | Solution |
| --- | --- | --- |
| Accès direct sans passer par Authentik | Un routeur de `vpn-only.yaml` ou un domaine Coolify prend la priorité | Voir l'[incident du 24/08/2026](/history/incidents/2026-08-24-bypass-sso-dozzle-traefik-file-provider) |
| Tous les services en forward-auth inaccessibles | Conteneur `ak-outpost-ims-outpost` arrêté | Le redémarrer depuis Coolify (voir [Authentik](/services/authentik)) |
