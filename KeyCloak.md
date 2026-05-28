# Activation de l’authentification Keycloak dans OpenTheso

## Présentation

OpenTheso permet l’authentification via Keycloak grâce au module OAuth2 intégré.

Le mécanisme est déjà présent dans l’application.
Pour l’activer, il suffit de modifier le fichier de configuration :

```yaml
application-prod.yaml
```

---

# Configuration de base

Dans le fichier `application-prod.yaml`, vérifier la section suivante :

```yaml
app:
  security:
    keycloak-enabled: false  # mettre true pour activer
```

## Activation du module

Modifier la propriété :

```yaml
keycloak-enabled: true
```

Exemple :

```yaml
app:
  security:
    keycloak-enabled: true
```

---

# Activation de la configuration OAuth2

La configuration Keycloak est présente mais commentée par défaut.

## Configuration commentée

```yaml
# Connexion de KeyCloak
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

## Configuration active

Décommenter la section et compléter les paramètres nécessaires :

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          keycloak:
            client-id: opentheso
            client-secret: MON_SECRET
            provider: keycloak
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/keycloak"
            scope: openid, profile, email

        provider:
          keycloak:
            issuer-uri: https://login.server.net/realms/server
```

---

# Paramètres à adapter

## client-id

Nom du client déclaré dans Keycloak.

Exemple :

```yaml
client-id: opentheso
```

---

## client-secret

Secret généré dans l’interface d’administration Keycloak.

Exemple :

```yaml
client-secret: xxxxxxxxxxxxxxxxx
```

---

## issuer-uri

URL du realm Keycloak.

Format :

```yaml
issuer-uri: https://<serveur>/realms/<realm>
```

Exemple :

```yaml
issuer-uri: https://login.server.net/realms/server
```

---

# Exemple complet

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
            client-secret: MON_SECRET
            provider: keycloak
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/keycloak"
            scope: openid, profile, email

        provider:
          keycloak:
            issuer-uri: https://login.server.net/realms/server
```

---

# Redémarrage de l’application

Après modification du fichier :

1. Sauvegarder `application-prod.yaml`
2. Redémarrer OpenTheso
3. Vérifier l’apparition du bouton ou du mécanisme de connexion Keycloak

---

# Désactivation

Pour désactiver Keycloak :

```yaml
app:
  security:
    keycloak-enabled: false
```

Il est également possible de re-commenter la section OAuth2.
