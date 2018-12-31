# How to set up profiles

## DigitalOcean
* Visit: https://cloud.digitalocean.com/account/api/tokens
* Generate New Personal access token with any name you want
* Put the generated token in the Personal Access Token field in the tool

## Google
* Allow your proxies to connect by going to Navigation Menu -> VPC network -> Firewall Rules
* Press 'Create Firewall Rule', choose any name you want (like "proxy"), use the Settings below, then press Create: ![Firewall Settings](https://cdn.discordapp.com/attachments/514873602102001685/515037317145296897/Screen_Shot_2018-11-21_at_11.33.28_PM.png)
* Visit https://console.cloud.google.com/apis/credentials/serviceaccountkey and create a service account key with a JSON key type and save the file.
* Press Choose Google Credential File and select your newly created JSON file. The Project ID should auto fill. 

## Linode
* Visit: https://cloud.linode.com/profile/tokens
* Add a Personal Access Token with full access
* Put the secret in the Personal Access Token field in the tool

## Upcloud
* Sign into the Upcloud Dashboard then visit https://my.upcloud.com/account#t2 or go to My Account -> User Accounts 
* Create a new sub-account with Username, Email, Password. The options can be left default.
* Use the login credentials (username/password) in the tool as API Login and API Password

## Vultr
* Visit: https://my.vultr.com/settings/#settingsapi
* Generate New Personal Access Token
* For ease of use, you can select "Allow All IPv4" and "Allow All IPv6" to make proxies work on all IP addresses, though you still auth with username/password:  
![Access Control Settings](https://cdn.discordapp.com/attachments/426855681321336832/529285760994770966/Screen_Shot_2018-12-31_at_5.10.52_AM.png)
* Put the generated token in the Personal Access Token field in the tool

For more information:  
https://cloud.google.com/docs/authentication/production#obtaining_and_providing_service_account_credentials_manually  
https://developers.linode.com/api/v4#section/Personal-Access-Token  
https://www.upcloud.com/support/getting-started-upcloud-api/  
https://www.digitalocean.com/docs/api/create-personal-access-token/  
https://www.vultr.com/api/  