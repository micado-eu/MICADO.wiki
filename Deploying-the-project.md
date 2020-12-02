Requirements:
- Docker and docker-compose installed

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

First clone the deployment repository with the following command:  
`git clone https://github.com/micado-eu/micado_deployment`  
`cd micado_deployment`
  
After that create some required directories using the following command:  
`mkdir -p db_data weblate_data redis_data identity-server_data/deployment identity-server_data/tenants shared_images`  
  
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
  
Edit the .env file with the configuration you need (mainly the hostnames).

After that you can run the following commands to start deploying the backend:
```
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d micado_db mongodb balancer)
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d countly_api countly_frontend identity_server api_gateway data_api)
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d backend)
```

When everything is up access the gateway (gateway.<MY_DOMAIN>) to configure the backend.  
  
Login and after that press the *create API* button -> *Existing REST API*.  
  
In the new page select *OpenAPI URL* and add the following text in the text field:  
`http://backend:3000/openapi.json`  
Go to the next page and fill the text fields with the following (in the name and business plan fields you can choose the name and business plan that you want):  
  
* Context: /backend
* Version: 1.0.0
* Endpoint: http://backend:3000

After saving go to Lifecycle and click on Publish.  

You can then get the API key by going to the dev portal (gateway.<MY_DOMAIN>/devportal/apis), choose the API and generating it with the Key Generation Wizard in API Credentials.  
  
Once obtained edit the prod.env file, changing the MICADO_API_KEY variable with the new key.  
  
Then run the following commands to deploy the frontend:  
```
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d nginx data_migrants data_pa data_ngo)
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d git weblate cache)
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d dashboard)
```