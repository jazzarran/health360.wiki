**PRE-REQUISITE STEPS**<br/>
> Create new Resource Group and Azure AD App Registration (required for GitHub Action to deploy)
* `az login`<br/>
* `az account list --output table`<br/>
* `az account set --subscription <enter-subscription-id>`<br/>
* `az group list --output table`<br/>
* `az group create --name rg-HEALTH360-QA --location westus`<br/>
* `az ad sp create-for-rbac --name “HEALTH360-GITHUB-APP-QA” --role contributor --scopes /<enter-subscription-id>/resourceGroups/rg-HEALTH360-QA --sdk-auth`<br/>
<br/>
> Generate SSH Keys for VM
* `tbd`<br/>
* `tbd`<br/>
> Store configurations and secrets in GitHub
* `tbd`<br/>
* `tbd`<br/>



