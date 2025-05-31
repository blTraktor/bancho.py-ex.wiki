# Installation & Setup Guide

## ✅ Requirements

Before starting, make sure you have the following installed:

- Python **3.11+**
- MySQL **8.0+**
- Redis **6.2.6+**
- A Linux server (Ubuntu 22.04+ recommended)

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

## Run project

```
cd ..
```

```
python3 main.py
```