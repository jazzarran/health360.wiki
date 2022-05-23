**PRE-REQUISITE STEPS**<br/><br/>
_**Note:** Deployment specific to a QA environment. Same steps w/ naming updates will apply for UAT, PROD or any other environments.<br/>
Steps below assume you have have an active Azure account and subscription._
> Create new Resource Group and Azure AD App Registration (required for GitHub Action to deploy)
* `az login`<br/>
* `az account list --output table`<br/>
* `az account set --subscription <enter-subscription-id>`<br/>
* `az group list --output table`<br/>
* `az group create --name rg-HEALTH360-QA --location westus`<br/>
* `az ad sp create-for-rbac --name “HEALTH360-GITHUB-APP-QA” --role contributor --scopes /subscriptions/<enter-subscription-id>/resourceGroups/rg-HEALTH360-QA --years 2 --sdk-auth` 
* _Note credentials json that is output for subsequent step_<br/>
<br/>

> Generate SSH Keys for your VM(s) from Cloud Shell or your local machine<br/>
* `ssh-keygen -m PEM -t rsa -b 4096 -C “qa-vm” -f ~/.ssh/qa-vm-key -N ''`<br/>
* `cat ~/.ssh/qa-vm-key.pub`<br/>
* `cat ~/.ssh/qa-vm-key`<br/>
* _Store private and public key value that is output for subsequent steps_ 

<br/>

> Store configurations and secrets in GitHub Secrets (under health360-infrastructure repository Settings)<br/>
* `AZURE_CREDENTIALS_QA` (Enter credentials json from previous step)<br/>
* `AZURE_RG_QA` (Enter rg-HEALTH360-QA)<br/>
* `AZURE_SUBSCRIPTION_QA` (Enter Azure subscription-id)<br/>
* `AZURE_VM_SSH_PUBLIC_KEY_QA` (Enter public key value from previous step)<br/>
* `AZURE_VM_SSH_PRIVATE_KEY_QA` (Enter private key value from previous step)<br/>
* _Refer to screenshot below_

**DEPLOYMENT**<br/>
> Run workflow 'Deploy QA Environment'<br/>
* _Refer to screenshot below_
<br/>

> Verify deployment on Azure Portal<br/>
* _Refer to screenshot below_
<br/>

> Verify login to VM using SSH
* `ssh -i ~/.ssh/qa-vm-key vmadminqa@<vm-public-ip-address>`
* `sudo systemctl status docker`
<br/>

***

![image](https://user-images.githubusercontent.com/10620142/169643094-cb6f8674-ecc8-44cc-bae5-9b995907cb27.png)

***

![image](https://user-images.githubusercontent.com/10620142/169643406-a4b3f88c-a84f-4947-acd5-c36f00b22ee3.png)

***

<img width="812" alt="image" src="https://user-images.githubusercontent.com/10620142/169645106-0e16c46e-c9cc-4ed1-990a-5ee82a7cb1c5.png">

***





