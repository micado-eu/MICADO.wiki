# Configure the identity server
The identity server contains the information needed to enable users to login and a set of keys needed in the frontend so also this component has to be configured before starting the applications since some information will have to be placed in the prod.env file before starting the containers.

## 1. Adding the Service Provider for migrant users
The migrant users need to be able to login so we need to add a Service Provider in the main tenant of the Identity Server.
This is done importing the **migrants_sp.xml** file.

![Adding Service Provider](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/sp.png)

## 2. Adding role permissions for the Migrants app
The **migrants_sp.xml** file has created a `Application/migrants_sp` role for us. Now we need to add permissions to the role.
First click on permissions for `Application/migrants_sp` in the list of roles.
![Adding role permissions 1](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/identity_server_permissions_1.png)
Then select the items shown below and click **save**.
![Adding role permissions 2](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/identity_server_permissions_2.png)

## 3. Adding Tenants
MICADO needs to have a tenant for the PA so the admin needs to create this in the Identity Server.
This is done as shown in the picture below.

![Register tenant](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/register_tenant.png)

## 4. Configuring PA tenant
The PA needs to have its own tenant to separate users from the users of the migrant app so the admin needs to create a Service Provider as done for the migrants.
This operation needs to be done by the admin of the PA tenant and NOT by the admin of the Identity Server.
So after logging as PA tenant admin the **pa_sp.xml** file has to be imported.

## 5. Adding role permissions for the PA app
The **pa_sp.xml** file has created a `Application/pa_sp` role for us. Now we need to add permissions to the role.
The actions to take here are exactly the same as those in step 7.2.

## 6. Adding roles in the PA tenant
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
