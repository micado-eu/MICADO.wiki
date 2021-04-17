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
## 7. Configure the identity server
The identity server contains the information needed to enable users to login and a set of keys needed in the frontend so also this component has to be configured before starting the applications since some information will have to be placed in the prod.env file before starting the containers.

### 7.1 Adding the Service Provider for migrant users
The migrant users need to be able to login so we need to add a Service Provider in the main tenant of the Identity Server.
This is done importing the **migrants_sp.xml** file.

![Adding Service Provider](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/sp.png)

### 7.2 Adding role permissions for the Migrants app
The **migrants_sp.xml** file has created a `Application/migrants_sp` role for us. Now we need to add permissions to the role.
First click on permissions for `Application/migrants_sp` in the list of roles.
![Adding role permissions 1](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/identity_server_permissions_1.png)
Then select the items shown below and click **save**.
![Adding role permissions 2](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/identity_server_permissions_2.png)

### 7.3 Adding Tenants
MICADO needs to have a tenant for the PA so the admin needs to create this in the Identity Server.
This is done as shown in the picture below.

![Register tenant](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/register_tenant.png)

### 7.4 Configuring PA tenant
The PA needs to have its own tenant to separate users from the users of the migrant app so the admin needs to create a Service Provider as done for the migrants.
This operation needs to be done by the admin of the PA tenant and NOT by the admin of the Identity Server.
So after logging as PA tenant admin the **pa_sp.xml** file has to be imported.

### 7.5 Adding role permissions for the PA app
The **pa_sp.xml** file has created a `Application/pa_sp` role for us. Now we need to add permissions to the role.
The actions to take here are exactly the same as those in step 7.2.

### 7.6 Adding roles in the PA tenant
The PA application has its own roles:
* micado_superadmin
* micado_migrant_manager
* micado_admin

To add roles the PA tenant admin has to go to the Add Role page and add the three above like in the picture below

![Add PA roles](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/add_pa_role.png)

Mind that the role has to be added as **APPLICATION** and then press finish.

Repeat this operation for all roles, the result should be like the following image.

![PA roles](https://github.com/micado-eu/MICADO/blob/06a400faaaeeed8aa43d28fd13c34ac8ae0770bc/img/pa_role_list.png)

Then the admin of the tenant MUST be assigned all roles created above:

![assign roles to pa admin](https://github.com/micado-eu/MICADO/blob/06a400faaaeeed8aa43d28fd13c34ac8ae0770bc/img/add_admin_role.png)

## 8. Configure the API manager
When everything is up, access the gateway (gateway.<MY_DOMAIN>) to configure the backend.  
  
Login and after that press the *create API* button -> *Existing REST API*.  
  
In the new page select *OpenAPI URL* and add the following text in the text field:  
`http://backend:3000/openapi.json`  
Go to the next page and fill the text fields with the following (in the name and business plan fields you can choose the name and business plan that you want):  
  
* Context: /backend
* Version: 1.0.0
* Endpoint: http://backend:3000

Then in Runtime Configuration you have to set the CORS and Application Level Security properties of the API as shown in the picture below.

![API manager CORS and Application Level Security configuration](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/api_manager_conf_v2.png)

After saving go to Lifecycle and click on Publish.  

You can then get the API key by going to the dev portal (gateway.<MY_DOMAIN>/devportal/apis), choose the API and click on Subscribe to an application -> Subscribe -> Manage App -> Api Key -> Generate.

Sometimes the `SUBSCRIBE TO AN APPLICATION` button doesn't appear in the APIs page. Click on `Applications` at the top and make sure you have a `DefaultApplication` in the list, and click back to APIs page. The button should reappear.
![API manager CORS and Application Level Security configuration](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/api_manager_subscribe_1.png)
![API manager CORS and Application Level Security configuration](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/api_manager_subscribe_2.png)
![API manager CORS and Application Level Security configuration](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/api_manager_subscribe_3.png)
Once obtained edit the prod.env file, changing the MICADO_API_KEY variable with the new key.  

## 9. Configure Countly
Since application get monitored we need the client secrets also from this component before starting the applications.

To do this we need to configure countly, but in this case we need to have also nginx running since the interface of Countly is proxied by it.

The first time you enter the Countly service (monitoring.<YOUR_DOMAIN>) you will be asked to create an account. After creating an account and log in you have to create a new app. You will have to create an app for each  of the frontend apps (PA, migrants, CSO). For the PA and CSO applications choose Application Type Web, for the migrants app choose the Mobile Application Type. After creating each app you can configure the following prod.env variables:
- COUNTLY_MIGRANTS_APP_ID=the app id
- COUNTLY_MIGRANTS_API_KEY=the api key. You can get this by clicking on the top right of the screen on the user icon.
- COUNTLY_PA_APP_KEY=the app key of the PA app
- COUNTLY_MIGRANTS_APP_KEY=the app key of the migrants app
- COUNTLY_NGO_APP_KEY=the app key of the CSO app

![Countly Configuration](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/countly_config.png)

Then run the following commands to deploy the frontend:  
```
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d nginx data_migrants data_pa data_ngo)
(set -a; source prod.env; set +a; docker-compose -f docker-compose.yml up -d dashboard)
```