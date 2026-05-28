# Enabling Keycloak Authentication in OpenTheso

## Overview

OpenTheso supports authentication through Keycloak using the integrated OAuth2 module.

The mechanism is already implemented in the application.
To enable it, simply update the configuration file:

```yaml
application-prod.yaml
```

---

# Basic Configuration

In the `application-prod.yaml` file, check the following section:

```yaml
app:
  security:
    keycloak-enabled: false  # set to true to enable
```

## Enable the module

Change the property to:

```yaml
keycloak-enabled: true
```

Example:

```yaml
app:
  security:
    keycloak-enabled: true
```

---

# Enable OAuth2 Configuration

The Keycloak configuration is included by default but commented out.

## Commented configuration

```yaml
# Keycloak connection
#  security:
#    oauth2:
#      client:
#        registration:
#          keycloak:
#            client-id: opentheso
#            client-secret:
#            provider: keycloak
#            authorization-grant-type: authorization_code
#            redirect-uri: "{baseUrl}/login/oauth2/code/keycloak"
#            scope: openid, profile, email
#        provider:
#          keycloak:
#            issuer-uri: https://login.server.net/realms/server
```

## Active configuration

Uncomment the section and complete the required parameters:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          keycloak:
            client-id: opentheso
            client-secret: MY_SECRET
            provider: keycloak
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/keycloak"
            scope: openid, profile, email

        provider:
          keycloak:
            issuer-uri: https://login.server.net/realms/server
```

---

# Parameters to Configure

## client-id

Name of the client configured in Keycloak.

Example:

```yaml
client-id: opentheso
```

---

## client-secret

Secret generated from the Keycloak administration console.

Example:

```yaml
client-secret: xxxxxxxxxxxxxxxxx
```

---

## issuer-uri

URL of the Keycloak realm.

Format:

```yaml
issuer-uri: https://<server>/realms/<realm>
```

Example:

```yaml
issuer-uri: https://login.server.net/realms/server
```

---

# Complete Example

```yaml
app:
  security:
    keycloak-enabled: true

spring:
  application:
    name: opentheso

  security:
    oauth2:
      client:
        registration:
          keycloak:
            client-id: opentheso
            client-secret: MY_SECRET
            provider: keycloak
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/keycloak"
            scope: openid, profile, email

        provider:
          keycloak:
            issuer-uri: https://login.server.net/realms/server
```

---

# Restart the Application

After updating the configuration:

1. Save the `application-prod.yaml` file
2. Restart OpenTheso
3. Verify that the Keycloak login mechanism is available

---

# Disable Keycloak

To disable Keycloak authentication:

```yaml
app:
  security:
    keycloak-enabled: false
```

You can also comment out the OAuth2 configuration section again.
