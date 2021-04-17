## 1. System requirements
- 4 CPUs
- 10 GB of RAM
- 50 GB of Disk
- CentOS 7 (not 8!)
- Docker and docker-compose must be installed
- public IP address

## 2. Clone the project
First clone the deployment repository with the following command:  
- `git clone https://github.com/micado-eu/micado_deployment`  
- `cd micado_deployment`

## 3. Create folders
After that create some required directories and files using the following commands (you might need `sudo` for some of these commands):  
- `mkdir -p db_data weblate_data redis_data identity-server_data/deployment identity-server_data/tenants shared_images`  
- `chmod 777 shared_images`
- `touch traefik/traefik-acme/acme.json`  
- `chmod 600 traefik/traefik-acme/acme.json`
  
## 4. Configure `.env` file
Edit the .env file with the configuration you need (mainly the hostnames).
Given a target domain <MY_DOMAIN> the hostnames that should be created are:
* migrants.<MY_DOMAIN>
* pa.<MY_DOMAIN>
* ngo.<MY_DOMAIN>
* gateway.<MY_DOMAIN>
* dashboard.<MY_DOMAIN>
* upload.<MY_DOMAIN>
* api.<MY_DOMAIN>
* identity.<MY_DOMAIN>
* monitoring.<MY_DOMAIN>
* translate.<MY_DOMAIN>
* git.<MY_DOMAIN>
* portainer.<MY_DOMAIN>
* admin.<MY_DOMAIN>
* admin2.<MY_DOMAIN>
* smtp.<MY_DOMAIN>

## 5. Configure `prod.env` file
Create a prod.env file with the following content (contains passwords so change them accordingly):
```
WSO2_API_ADMIN_PWD=secretpassword1
WSO2_IDENTITY_ADMIN_PWD=secretpassword2
WSO2_IDENTITY_PWD=secretpassword3
WSO2_SHARED_PWD=secretpassword4
WSO2_API_PWD=secretpassword5
MICADO_DB_PWD=secretpassword6

PGADMIN_DEFAULT_PASSWORD=secretpassword7

# -------- DATABASE PART --------
POSTGRES_PASSWORD=secretpassword8

# -------- WEBLATE PART ----------
# Weblate setup
WEBLATE_ADMIN_PASSWORD=secretpassword9

# PostgreSQL setup
WEBLATE_POSTGRES_PASSWORD=secretpassword10
WEBLATE_EMAIL_HOST_PASSWORD=secretpassword11
GITEA_DB_PWD=secretpassword12
MICADO_GIT_URL=http://xxxxx%40csi.it:pwd@git:3000/micadoadmin/backend.git

# ------- ENV vars for javascript apps
MICADO_API_KEY=api_key
ROCKETCHAT_ADMIN_PWD=xxx
ROCKETCHAT_USER=rasa_bot
ROCKETCHAT_PASSWORD=micadobot
RESPOND_TO_LIVECHAT=true

COUNTLY_MIGRANTS_APP_ID=xxx
COUNTLY_MIGRANTS_API_KEY=xxxx
```
## 6. Run containers
After that you can run the following commands to start deploying the backend - note that you need to be sure that mongo is started before running the replica init container (it configure the mongodb as a single replicaset). Only after all of this has been done countly can start otherwise you will get errors.
```
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d micado_db mongodb balancer)
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d mongo-init-replica)
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d git weblate cache)
```
Before continuing, you have to configure weblate to enable translations. You can learn how to configure Weblate here: [Configure Weblate](https://github.com/micado-eu/MICADO/wiki/Configuring-weblate)

Then run the following commands to start the backend services:

```
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d countly_api countly_frontend identity_server api_gateway data_api)
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d backend)
```

Then run the following commands to deploy the frontend:  
```
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d nginx data_migrants data_pa data_ngo)
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d dashboard)
```