#
# Quickstart: Deploy Azure Function App and Resources with Bicep

This project provisions all required Azure resources for a Node.js 22 Azure Function App in the `robsapp` resource group (UK South).

## 1. Deploy All Resources

Run this command (from the project root) to create the resource group and deploy all resources:

```bash
az group create --name robsapp --location uksouth
az deployment group create \
  --resource-group robsapp \
  --template-file main.bicep
```

## 2. Deploy Your Function Code

You can now deploy your Node.js function code using the Azure CLI. First, zip your function folder:

```bash
zip -r HttpTrigger1.zip HttpTrigger1
```

Then deploy using the zip file (replace <function-app-name> with the name output from the Bicep deployment):

```bash
az functionapp deployment source config-zip \
  --resource-group robsapp \
  --name <function-app-name> \
  --src HttpTrigger1.zip
```

Or, if you are using the VS Code Azure extension or Azure Portal, you can deploy directly from there as well.

## 3. Test the Function

After deployment, test your function with:

```bash
curl https://<function-app-name>.azurewebsites.net/api/<your-function>
```

Replace `<function-app-name>` and `<your-function>` as appropriate.
