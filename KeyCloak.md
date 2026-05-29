# Activation de l’authentification SSO (OAuth2 / OpenID Connect)

## Présentation

OpenTheso prend en charge l’authentification Single Sign-On (SSO) via le protocole OAuth2 / OpenID Connect (OIDC).

Cette fonctionnalité est désactivée par défaut et peut être activée dans le fichier de configuration `application-prod.yaml`.

Les fournisseurs d’identité compatibles incluent notamment :
- Keycloak
- Okta
- Microsoft Entra ID
- Google Identity Platform
- tout fournisseur compatible OAuth2 / OIDC

---

# Activation du module SSO

Dans le fichier `application-prod.yaml`, activer le module de sécurité :

```yaml
app:
  security:
    keycloak-enabled: true
```

Pour désactiver l’authentification SSO :

```yaml
app:
  security:
    keycloak-enabled: false
```

---

# Configuration OAuth2 / OIDC

Ajouter ou décommenter la section suivante dans `application-prod.yaml` :

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          sso:
            client-id: opentheso
            client-secret: MON_SECRET
            provider: sso
            redirect-uri: "{baseUrl}/login/oauth2/code/sso"
            scope: openid, profile, email

        provider:
          sso:
            issuer-uri: https://login.server.net/realms/server
```

---

# Paramètres de configuration

| Paramètre | Description |
|---|---|
| `client-id` | Identifiant du client déclaré auprès du fournisseur d’identité |
| `client-secret` | Secret associé au client |
| `issuer-uri` | URL du fournisseur OAuth2 / OIDC |
| `scope` | Informations utilisateur demandées |

---

# Exemple avec Keycloak

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          sso:
            client-id: opentheso
            client-secret: MON_SECRET
            provider: sso
            redirect-uri: "{baseUrl}/login/oauth2/code/sso"
            scope: openid, profile, email

        provider:
          sso:
            issuer-uri: https://login.server.net/realms/server
```

---

# Redémarrage de l’application

Après modification de la configuration :

1. Sauvegarder le fichier `application-prod.yaml`
2. Redémarrer OpenTheso
3. Vérifier que l’authentification SSO est disponible sur la page de connexion