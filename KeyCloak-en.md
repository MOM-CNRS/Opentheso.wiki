# Enabling SSO Authentication (OAuth2 / OpenID Connect)

## Overview

OpenTheso supports Single Sign-On (SSO) authentication using the OAuth2 / OpenID Connect (OIDC) protocol.

The feature is disabled by default and can be enabled in the `application-prod.yaml` configuration file.

Compatible identity providers include:
- Keycloak
- Okta
- Microsoft Entra ID
- Google Identity Platform
- Any OAuth2 / OIDC compliant provider

---

# Enable SSO Authentication

In `application-prod.yaml`, enable the security module:

```yaml
app:
  security:
    keycloak-enabled: true
```

To disable SSO authentication:

```yaml
app:
  security:
    keycloak-enabled: false
```

---

# OAuth2 / OIDC Configuration

Add or uncomment the following section in `application-prod.yaml`:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          sso:
            client-id: opentheso
            client-secret: MY_SECRET
            provider: sso
            redirect-uri: "{baseUrl}/login/oauth2/code/sso"
            scope: openid, profile, email

        provider:
          sso:
            issuer-uri: https://login.server.net/realms/server
```

---

# Configuration Parameters

| Parameter | Description |
|---|---|
| `client-id` | Client identifier declared in the identity provider |
| `client-secret` | Secret associated with the client |
| `issuer-uri` | URL of the OAuth2 / OIDC provider |
| `scope` | Requested user information scopes |

---

# Example with Keycloak

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          sso:
            client-id: opentheso
            client-secret: MY_SECRET
            provider: sso
            redirect-uri: "{baseUrl}/login/oauth2/code/sso"
            scope: openid, profile, email

        provider:
          sso:
            issuer-uri: https://login.server.net/realms/server
```

---

# Restart the Application

After modifying the configuration:

1. Save the `application-prod.yaml` file
2. Restart OpenTheso
3. Verify that SSO authentication is available on the login page