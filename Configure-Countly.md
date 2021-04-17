Since application get monitored we need the client secrets also from this component before starting the applications.

To do this we need to configure countly, but in this case we need to have also nginx running since the interface of Countly is proxied by it.

The first time you enter the Countly service (monitoring.<YOUR_DOMAIN>) you will be asked to create an account. After creating an account and log in you have to create a new app. You will have to create an app for each  of the frontend apps (PA, migrants, CSO). For the PA and CSO applications choose Application Type Web, for the migrants app choose the Mobile Application Type. After creating each app you can configure the following prod.env variables:
- COUNTLY_MIGRANTS_APP_ID=the app id
- COUNTLY_MIGRANTS_API_KEY=the api key. You can get this by clicking on the top right of the screen on the user icon.
- COUNTLY_PA_APP_KEY=the app key of the PA app
- COUNTLY_MIGRANTS_APP_KEY=the app key of the migrants app
- COUNTLY_NGO_APP_KEY=the app key of the CSO app

![Countly Configuration](https://raw.githubusercontent.com/micado-eu/MICADO/master/img/countly_config.png)
