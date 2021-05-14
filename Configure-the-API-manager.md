When everything is up, access the gateway (gateway.<MY_DOMAIN>) to configure the API manager for the backend.  
 
## 1. Create and publish the API
Login and after that press the *create API* button -> *Existing REST API*.  
  
In the new page select *OpenAPI URL* and add the following text in the text field:  
`http://backend:3000/openapi.json`  
Go to the next page and fill the text fields with the following (in the name and business plan fields you can choose the name and business plan that you want):  
  
* Context: /backend
* Version: 1.0.0
* Endpoint: http://backend:3000

Then in Runtime Configuration you have to set the CORS and Application Level Security properties of the API as shown in the picture below, as well as add `accept-language` in Access Control Allow Headers (so add `prefer`, `apikey` and `accept-language`)

![API manager CORS and Application Level Security configuration](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/api_manager_conf_v2.png)

After saving go to Lifecycle and click on Publish.  

## 2. Subscribe to application and get the API key 
You can then get the API key by going to the dev portal (gateway.<MY_DOMAIN>/devportal/apis), choose the API and click on Subscribe to an application -> Subscribe -> Manage App -> Api Key -> Generate.

Sometimes the `SUBSCRIBE TO AN APPLICATION` button doesn't appear in the APIs page. Click on `Applications` at the top and make sure you have a `DefaultApplication` in the list, and click back to APIs page. The button should reappear.
![API manager CORS and Application Level Security configuration](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/api_manager_subscribe_1.png)
![API manager CORS and Application Level Security configuration](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/api_manager_subscribe_2.png)
![API manager CORS and Application Level Security configuration](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/api_manager_subscribe_3.png)
Once obtained edit the prod.env file, changing the **MICADO_API_KEY** variable with the new key.  
