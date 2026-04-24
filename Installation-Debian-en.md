# 📦 Opentheso – Installation on Debian

> Version: 25.03.01
> Last updated: March 01, 2025
> Author: Miled Rousset

---

## 🧰 Prerequisites

* Java **17+**
* PostgreSQL **15+**
* Apache2 (HTTPS reverse proxy recommended)

---

## ☕ Installing Java

```bash
apt install default-jre
java -version
```

Make sure you have version ≥ 17.

---

## 🐘 Installing PostgreSQL

```bash
apt-get install postgresql
psql --version
```

### 🔐 Set PostgreSQL password

```bash
passwd postgres
```

---

## 🗄️ Database creation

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

## 🌐 Apache2 installation and configuration

### Installation

```bash
apt install apache2
```

### VirtualHost configuration

Create a file:

```bash
cd /etc/apache2/sites-enabled/
nano opentheso.conf
```

Content:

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

### Enable modules

```bash
a2enmod proxy_http ssl headers rewrite
```

### Restart Apache

```bash
systemctl restart apache2
```

---

## 🚀 Installing Opentheso

### 📁 Create directory

```bash
mkdir /opt/opentheso
```

### 📥 Download required files

From:
https://github.com/miledrousset/Opentheso/releases/

Required files:

* `opentheso.jar`
* `application-prod.yaml`
* `logback-spring.xml`

Copy them into:

```bash
/opt/opentheso
```

⚠️ You **must update** the `application-prod.yaml` file (downloaded with Opentheso) for the application to work properly.

---

## 🔐 Handle certificates (optional)

```bash
mkdir /opt/opentheso/certificats
```

Copy:

* `admpriv.bin`

---

## 🔑 Permissions

```bash
cd /opt
chown miled -R opentheso/
chgrp miled -R opentheso/
```

---

## ⚙️ `application-prod.yaml` configuration

Minimal example:

```yaml
server:
  port: 8099

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/opentheso
    username: opentheso
    password: opentheso
```

⚠️ Check:

* database settings
* ports
* certificates
* SMTP / LDAP if used

---

## ▶️ Manual start

```bash
java -jar -Dlogging.config=./logback-spring.xml opentheso.jar \
--spring.profiles.active=prod \
--spring.config.additional-location=application-prod.yaml
```

### 🔑 Default access

* username: `admin`
* password: `admin`

### 🌍 Web access

```
https://opentheso.mondomaine.fr/opentheso
```

---

## ⚙️ systemd service

### Create service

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

### Enable service

```bash
sudo systemctl daemon-reload
sudo systemctl enable opentheso.service
sudo systemctl start opentheso.service
```

### Check status

```bash
sudo systemctl status opentheso.service
```

---

## 🛠️ Useful commands

```bash
sudo systemctl stop opentheso.service
sudo systemctl restart opentheso.service
sudo systemctl disable opentheso.service
```

---

## 🔄 Update

1. Download latest version:
   https://github.com/miledrousset/Opentheso/releases/

2. Download the latest `application-prod.yaml` and merge missing settings into your local file.

3. Stop service:

```bash
sudo systemctl stop opentheso.service
```

4. Replace the `.jar`

5. Restart:

```bash
sudo systemctl start opentheso.service
```

---
