# How to set up profiles

## DigitalOcean
* Visit: https://cloud.digitalocean.com/account/api/tokens
* Generate New Personal access token with any name you want
* Put the generated token in the Personal Access Token field in the tool

## Google
* Allow your proxies to connect by going to Navigation Menu -> VPC network -> Firewall Rules
* Press 'Create Firewall Rule', choose any name you want (like "proxy"), use the Settings below, then press Create: ![Firewall Settings](https://cdn.discordapp.com/attachments/514873602102001685/515037317145296897/Screen_Shot_2018-11-21_at_11.33.28_PM.png)
* Obtain your Project ID by going to your cloud dashboard at https://console.cloud.google.com and finding Project ID under Project Info in the Dashboard
* Visit https://console.cloud.google.com/apis/credentials/serviceaccountkey and create a service account key with a JSON key type and save the file.
* Move the newly generated JSON file inside USERHOME/laproxies/google_creds
* Put the Project ID in the Project ID field and put the name of the file in the Google Credentials Name field without the .json (Example: proxy-f093efa13746.json is entered as proxy-f093efa13746)

## Linode
* Visit: https://cloud.linode.com/profile/tokens
* Add a Personal Access Token with full access
* Put the secret in the Personal Access Token field in the tool

## Upcloud
* Sign into the Upcloud Dashboard then visit https://my.upcloud.com/account#t2 or go to My Account -> User Accounts 
* Create a new sub-account with Username, Email, Password. The options can be left default.
* Use the login credentials (username/password) in the tool as API Login and API Password


For more information:  
https://cloud.google.com/docs/authentication/production#obtaining_and_providing_service_account_credentials_manually  
https://developers.linode.com/api/v4#section/Personal-Access-Token  
https://www.upcloud.com/support/getting-started-upcloud-api/