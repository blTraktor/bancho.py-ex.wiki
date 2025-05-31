# Installation & Setup Guide
# This guide covers manual installation and setup without Docker.

## ✅ Requirements

Before starting, make sure you have the following installed:

- Python **3.11+**
- MySQL **8.0+**
- Redis **6.2.6+**
- A Linux server (Ubuntu 22.04+ recommended)
- Certbot

## 📁 Cloning the Repository

```
git clone https://github.com/blTraktor/bancho.py-ex
```
```
cd bancho.py-ex
```

## Installing project requirements


```
pip3 install -r requirements.txt
```
## Getting a domain certificate

```
certbot certonly --manual --preferred-challenges dns --email your@email.com --server https://acme-v02.api.letsencrypt.org/directory -d '*.example.com' -d example.com
```

## Configuring Database


```
CREATE DATABASE bancho CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
``` 

```
CREATE USER 'bancho_user'@'localhost' IDENTIFIED BY 'supersecurepassword';
```
```
GRANT ALL PRIVILEGES ON bancho.* TO 'bancho_user'@'localhost';
```
```
FLUSH PRIVILEGES;
```
```
EXIT;
```

## Importing a standard database

```
cd migratons
```

```
mysql -u root -p bancho < base.sql
```

# Getting a domain certificate
```certbot certonly --manual --preferred-challenges dns --email your@email.com --server https://acme-v02.api.letsencrypt.org/directory -d '*.example.com' -d example.com```

Where `your@email.com` and `example.com` (2) you must specify your email address and your domain 

And follow the instructions in the program
After successfully obtaining the certificate, you will have the path to the certificate files in the output, something like
`/etc/letsencrypt/live/example.com/fullchain.pem`
`/etc/letsencrypt/live/example.com/privkey.pem`
This files paths will need to be entered in the .env file.


## Copy the sample files
```
cd ..
```
```
cp .env.exaple .env
```
```
cp logging.yaml.example logging.yaml
```

And edit .env file under your own data 

DB_HOST=mysql and REDIS_HOST=redis should be replaced with localhost if you don't use docker.

## Installing nginx config
```
cd scripts
```
```
sudo ./install-nginx-config.sh
```

## Run project

```
cd ..
```

```
python3 main.py
```