In order to generate the templates and sending them to your personal Azure portal, you need to follow these steps:

## Download certificate

* Click on the following link: https://manage.windowsazure.com/publishsettings/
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
Now it's time to prepare your Packer configuration in order to generate the Azure template.
Open the packer template you want to build. At the top of the file, you will find the *variables* part to fulfill:

```json
"variables": {
	"azure_sn": "",
	"azure_ps": "",
	"azure_sa": ""
}
```

* **azure_sn** is the subscription name. In this example, it will be "Pass Azure"
* **azure_ps** is the path to the `.publishsettings` file you previously downloaded
* **azure_sa** is the storage account name you created to store your template images