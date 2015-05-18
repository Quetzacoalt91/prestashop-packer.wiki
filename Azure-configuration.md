In order to generate the templates and sending them to your personal Azure portal, you need to follow these steps:

## 1- Get your subscription name

When you generate your templates, your are using resources from the Azure Platform.
In consequence, you need to specify which account will be debited during the process.

* Go to portal.azure.com
* Open the **billing** tab
* Choose an account. On the following example, the only available account is "Pass Azure":

[[images/billing-tab.png]]

* Keep this account name in mind, we will need it on the next step !

## 2- Download certificate

* Click on the following link: https://manage.windowsazure.com/publishsettings/
* Sign in with the account which is responsible of the PrestaShop templates on the Azure Marketplace
* Save the file `.publishsettings` on your computer

## 3- Find your Azure storage

The templates created will be stored directly on the Azure platform. It would be good to have one storage, and inside of it as many containers as many templates we have to generate:

### First time : Storage creation

* Go to you Azure portal
* Click on *New*
* Fill in the form and wait for the deployment:

[[images/storage-form.png]]

* When the deployment is complete, a new window automatically opens:

[[images/storage-window.png]]

* You can now create the container for your future templates

### First time : Container creation

* Go to you Azure portal
* Open your storage window
* Click on the *Containers* button

[[images/containers-button.png]]

We will create a container for a specific build. In example, for the LAMP environment.
* At the top of the *Containers* window, click on *Add*:

[[images/containers-window.png]]

* Choose a container name, and make sure to allow anonymous requests to your container ! If you make it private, Microsoft team will not be able to reach your templates and validate them.

[[images/containers-form.png]]

## 4- Prepare your Packer configuration
Now it's time to prepare your Packer configuration in order to generate the Azure template.
Open the packer template you want to build. At the top of the file, you will find the *variables* part to fulfill:

```json
"variables": {
	"azure_sn": "",
	"azure_ps": "",
	"azure_sa": "",
	"azure_sac": ""
}
```

* **azure_sn** is the subscription name. In this example, it will be "Pass Azure"
* **azure_ps** is the path to the `.publishsettings` file you previously downloaded
* **azure_sa** is the storage account name created to store your template images (here "prestashopimages")
* **azure_sac** is the container selected in the storage your wrote for the previous variable (here "builddev")