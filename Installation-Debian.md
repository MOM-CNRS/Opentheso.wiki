# 📦 Opentheso – Installation sous Debian

> Version : 25.03.01
> Dernière mise à jour : 01 mars 2025
> Auteur : Miled Rousset

---

## 🧰 Prérequis

* Java **17+**
* PostgreSQL **15+**
* Apache2 (reverse proxy HTTPS recommandé)

---

## ☕ Installation de Java

```bash
apt install default-jre
java -version
```

Vérifiez que vous avez une version ≥ 17.

---

## 🐘 Installation de PostgreSQL

```bash
apt-get install postgresql
psql --version
```

### 🔐 Définir le mot de passe PostgreSQL

```bash
passwd postgres
```

---

## 🗄️ Création de la base de données

```bash
su postgres
psql
```

```sql
CREATE USER opentheso PASSWORD 'opentheso';
CREATE DATABASE opentheso OWNER opentheso;
ALTER USER opentheso WITH SUPERUSER;
```

```bash
\q
exit
```

---

## 🌐 Installation et configuration Apache2

### Installation

```bash
apt install apache2
```

### Configuration VirtualHost

Créer un fichier :

```bash
cd /etc/apache2/sites-enabled/
nano opentheso.conf
```

Contenu :

```apache
<VirtualHost *:443>
    ServerAdmin moi@mondomaine.fr
    ServerName opentheso.mondomaine.fr

    ProxyPass /opentheso http://localhost:8099/opentheso timeout=3600
    ProxyPassReverse /opentheso http://localhost:8099/opentheso timeout=3600

    RequestHeader set X-Forwarded-Proto https
    RequestHeader set X-Forwarded-Port 443

    ProxyPreserveHost On
    ProxyRequests Off

    SSLEngine On

    <Directory /opentheso>
        Order allow,deny
        Allow from all
    </Directory>

    <Location "/META-INF/">
        deny from all
    </Location>

    <Location "/WEB-INF/">
        deny from all
    </Location>

    <IfModule mod_rewrite.c>
        RewriteEngine On
        RewriteRule ^/$ /opentheso/ [R]
    </IfModule>
</VirtualHost>
```

### Activer les modules

```bash
a2enmod proxy_http ssl headers rewrite
```

### Redémarrer Apache

```bash
systemctl restart apache2
```

---

## 🚀 Installation d’Opentheso

### 📁 Création du dossier

```bash
mkdir /opt/opentheso
```

### 📥 Télécharger les fichiers

Depuis :
https://github.com/miledrousset/Opentheso/releases/

Fichiers nécessaires :

* `opentheso.jar`
* `application-prod.yaml`
* `logback-spring.xml`

Copier dans :

```bash
/opt/opentheso
```

PS: Il faut absolument mettre à jour le fichier application-prod.yaml (le fichier est à télécharger avec Opentheso) pour que le programme fonctionne.

---

## 🔐 Certificats Handle (optionnel)

```bash
mkdir /opt/opentheso/certificats
```

Copier :

* `admpriv.bin`

---

## 🔑 Droits d’accès

```bash
cd /opt
chown miled -R opentheso/
chgrp miled -R opentheso/
```

---

## ⚙️ Configuration `application-prod.yaml`

Exemple minimal :

```yaml
server:
  port: 8099

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/opentheso
    username: opentheso
    password: opentheso
```

⚠️ Vérifiez :

* base de données
* ports
* certificats
* SMTP / LDAP si utilisés

---

## ▶️ Démarrage manuel

```bash
java -jar -Dlogging.config=./logback-spring.xml opentheso.jar \
--spring.profiles.active=prod \
--spring.config.additional-location=application-prod.yaml
```

### 🔑 Accès par défaut

* utilisateur : `admin`
* mot de passe : `admin`

### 🌍 Accès web

```
https://opentheso.mondomaine.fr/opentheso
```

---

## ⚙️ Service systemd

### Création du service

```bash
sudo nano /etc/systemd/system/opentheso.service
```

```ini
[Unit]
Description=Opentheso Java Application
After=network.target

[Service]
User=miled
WorkingDirectory=/opt/opentheso
ExecStart=java -jar -Dlogging.config=./logback-spring.xml opentheso.jar \
--spring.profiles.active=prod \
--spring.config.additional-location=application-prod.yaml
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Activation

```bash
sudo systemctl daemon-reload
sudo systemctl enable opentheso.service
sudo systemctl start opentheso.service
```

### Vérification

```bash
sudo systemctl status opentheso.service
```

---

## 🛠️ Commandes utiles

```bash
sudo systemctl stop opentheso.service
sudo systemctl restart opentheso.service
sudo systemctl disable opentheso.service
```

---

## 🔄 Mise à jour

1. Télécharger la nouvelle version :
   https://github.com/miledrousset/Opentheso/releases/

2. récupérer la dernière version de "application-prod.yaml" (le fichier est à télécharger avec Opentheso) et ajouter les informations manquantes à votre fichier local.

3. Arrêter le service :

```bash
sudo systemctl stop opentheso.service
```

4. Remplacer le `.jar`

4. Redémarrer :

```bash
sudo systemctl start opentheso.service
```

---
