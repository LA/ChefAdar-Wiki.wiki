# How to set up profiles

## Google
* Obtain your Project ID by going to your cloud dashboard at https://console.cloud.google.com and finding Project ID under Project Info in the Dashboard
* Visit https://console.cloud.google.com/apis/credentials/serviceaccountkey?_ga=2.68071955.-383682276.1526209794 and create a service account key with a JSON key type and save the file.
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