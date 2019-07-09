# How To Setup Profiles

### DO NOT CREATE ANY PROXIES BEFORE UNDERSTANDING THE WARNINGS BELOW
#### 1. Make sure to confirm after deleting that all proxies are removed from the respective websites. Things happen (connection issues or site-based errors), and you don't want to wake up to a $60 charge because 2 proxies weren't deleted.
#### 2. For some sites, such as DigitalOcean, proxies can be created successfully but take a couple minutes to become Live. Patience will resolve this issue.

* [Alibaba](#Alibaba)
* [Amazon](#Amazon)
* [Atlantic](#Atlantic)
* [DigitalOcean](#DigitalOcean)
* [Google](#Google)
* [Linode](#Linode)
* [Panther](#Panther)
* [Upcloud](#Upcloud)
* [Vultr](#Vultr)

## Alibaba
* Sign Up At: https://us.alibabacloud.com/  
* Visit: https://home-intl.console.aliyun.com  
* Select _AccessKey_ under the dropdown in the top right corner.
![AccessKey](https://cdn.discordapp.com/attachments/495733511915831297/597997219957833748/Screen_Shot_2019-07-08_at_20.44.09.png)
* Ignore the security message ;p and select _Continue to manage AccessKey_.  
* Select the _Create AccessKey_ button.  
* Put the AccessKeyID and AccessKeySecret in their respective fields in the tool.

## Amazon
* Notice: You might need to visit [this URL](https://portal.aws.amazon.com/billing/signup?type=resubscribe#/resubscribed) to activate your AWS account before generating.
* Visit: https://console.aws.amazon.com
* Go to My Security Credentials using the dropdown under your name. 

![Security Credentials](https://cdn.discordapp.com/attachments/423600515293642754/533435992510693396/Screen_Shot_2019-01-11_at_4.02.10_PM.png)

* Click _Access keys (access key ID and secret access key)_ to see a list of your access keys.
* Press _Create New Access Key_
![Access keys](https://cdn.discordapp.com/attachments/423600515293642754/533437029082726413/Screen_Shot_2019-01-11_at_4.08.19_PM.png)
* Your access key and secret will be created. Press _Show Access Key_ to see them.
![Created Access Keys](https://cdn.discordapp.com/attachments/423600515293642754/533438443309760532/Screen_Shot_2019-01-11_at_4.13.39_PM.png)
* Put the Access Key ID and Secret Access Key in their respective fields in the tool.

## Atlantic
* Notice: Atlantic seems to have a terrible automated system that suspends your billing pretty soon after creation, but e-mailing (as well as maybe calling) support should get you sorted within a few hours.
* Visit: https://cloud.atlantic.net/?page=account and scroll down to _API Information_.
* Enable API usage if it's not already enabled.
![API Information](https://cdn.discordapp.com/attachments/495733511915831297/572699982889484309/Screen_Shot_2019-04-30_at_01.24.17.png)
* Put the Public Key and Private key in their respective fields in the tool.

## DigitalOcean
* Notice: DigitalOcean is known to ban accounts using servers for proxies. Only use accounts you are willing to lose.
* Visit: https://cloud.digitalocean.com/account/api/tokens
* Generate New Personal access token with any name you want.
* Put the generated token in the Personal Access Token field in the tool.

## Google
* Visit: https://console.cloud.google.com and make sure you are on the project you intend to use.
![Project Header](https://cdn.discordapp.com/attachments/500413933543358464/536230462729879553/Screen_Shot_2019-01-19_at_9.08.50_AM.png)
* Visit https://console.cloud.google.com/apis/credentials/serviceaccountkey and create a service account key with a JSON key type and save the file.
* Press Choose Google Credential File and select your newly created JSON file. The Project ID should auto fill. 

## Linode
* Visit: https://cloud.linode.com/profile/tokens
* Add a Personal Access Token with full access.
* Put the secret in the Personal Access Token field in the tool.

## Panther
* Register or Log in at: https://pantherproxies.com/my-account/
* Go to the _API_ section or visit: https://pantherproxies.com/my-account/api/. Enter the Group Code: **laproxies-hClTOjBPyQ** and press _Retrieve personal access token_.
![Panther Retrieve Key](https://cdn.discordapp.com/attachments/495733511915831297/549155626777968640/Screen_Shot_2019-02-24_at_1.07.08_AM.png)
* Press _Copy token_ to grab your access token and put it in the Personal Access Token field in the tool.
* Make sure your wallet has a balance above 0 in the _My Wallet_ section or by visiting: https://pantherproxies.com/my-account/ and top-up if necessary, or else your proxies will be instantly deleted.
* Pricing Guide: https://pantherproxies.com/la-proxies-pricing/

## Upcloud
* Sign into the Upcloud Dashboard then visit https://my.upcloud.com/account#t2 or go to My Account -> User Accounts.
* Create a new sub-account with Username, Email, Password, Telephone. Make sure to Allow API connections from All addresses.
![Upcloud Guide](https://cdn.discordapp.com/attachments/514873602102001685/547862624964968555/Screen_Shot_2019-02-20_at_11.16.57_AM.png)
* Use the login credentials (username/password) in the tool as API Login and API Password.

## Vultr
* Notice: Vultr is known to ban accounts using servers for proxies. Only use accounts you are willing to lose.
* Visit: https://my.vultr.com/settings/#settingsapi
* Generate New Personal Access Token
* For ease of use, you can select "Allow All IPv4" and "Allow All IPv6" to make proxies work on all IP addresses, though you still auth with username/password:  
![Access Control Settings](https://cdn.discordapp.com/attachments/426855681321336832/529285760994770966/Screen_Shot_2018-12-31_at_5.10.52_AM.png)
* Put the generated token in the Personal Access Token field in the tool.

For more information:  
https://www.atlantic.net/docs/api/#authentication  
https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html
https://cloud.google.com/docs/authentication/production#obtaining_and_providing_service_account_credentials_manually  
https://developers.linode.com/api/v4#section/Personal-Access-Token  
https://www.upcloud.com/support/getting-started-upcloud-api/  
https://www.digitalocean.com/docs/api/create-personal-access-token/  
https://www.vultr.com/api/  