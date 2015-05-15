In order to generate the templates and sending them to your personal Azure portal, you need to follow these steps:

## Download certificate

* Click on the following link: https://windows.azure.com/download/publishprofile.aspx
* Sign in with the account which is responsible of the PrestaShop templates on the Azure Marketplace
* Save the file `.publishsettings` on your computer

## Create the Azure storage

## Get your subscription name

When you generate your templates, your are using resources from the Azure Platform.
In consequence, you need to specify which account will be debited during the process.

* Go to portal.azure.com
* Open the **billing** tab
* Choose an account. On the following example, the only available account is "Pass Azure":

[[images/billing-tab.png]]
* Keep this account name in mind, we will need it on the next step !


## Prepare your Packer configuration
