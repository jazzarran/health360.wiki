**PRE-REQUISITE STEPS**<br/><br/>
_**Note:** Deployment specific to a QA environment. Same steps w/ naming updates will apply for UAT, PROD or any other environments. Steps below will require an active Azure account and subscription._
> Create new Resource Group and Azure AD App Registration (required for GitHub Action to deploy)
* `az login`<br/>
* `az account list --output table`<br/>
* `az account set --subscription <enter-subscription-id>`<br/>
* `az group list --output table`<br/>
* `az group create --name rg-HEALTH360-QA --location westus`<br/>
* `az ad sp create-for-rbac --name HEALTH360-GITHUB-APP-QA --role contributor --scopes /subscriptions/<enter-subscription-id>/resourceGroups/rg-HEALTH360-QA --years 2 --sdk-auth` 
* _Note credentials json that is output for subsequent step_<br/>
<br/>

> Generate SSH Keys for your VM(s) from Cloud Shell or your local machine<br/>
* `ssh-keygen -m PEM -t rsa -b 4096 -C “qa-vm” -f ~/.ssh/qa-vm-key -N ''`<br/>
* `cat ~/.ssh/qa-vm-key.pub`<br/>
* `cat ~/.ssh/qa-vm-key`<br/>
* _Store private and public key value that is output for subsequent steps_ 

<br/>

> Create GitHub Environments (under _health360_ repository)<br/>
*  QA | UAT | PROD<br/>
* _Refer to screenshot below_

<br/>

> Create / Store GitHub secrets for each Environment<br/>
* `AZURE_CREDENTIALS` (Enter credentials json from previous step)<br/>
* `AZURE_SUBSCRIPTION` (Enter Azure subscription-id)<br/>
* `AZURE_VM_IP_ADDRESS` (Enter VM's public IP value post infrastructure deployment)<br/>
* `AZURE_VM_SSH_PUBLIC_KEY` (Enter ssh public key value from previous step)<br/>
* `AZURE_VM_SSH_PRIVATE_KEY` (Enter ssh private key value from previous step)<br/>
* `GIT_ACCESS_TOKEN` (Create and enter GitHub PAT token with _workflow_, _write:packages_ and _read:packages_ permissions https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)<br/>
* _Refer to screenshot below_

<br/>

**INFRASTRUCTURE DEPLOYMENT**<br/>
> Run workflow 'Deploy QA Environment'<br/>
* _Refer to screenshot below_
<br/>

> Verify deployment on Azure Portal<br/>
* _Refer to screenshot below_
<br/>

> Verify new resources on Azure Portal<br/>
* _Refer to screenshot below_
<br/>

> Verify login to VM using SSH
* `ssh -i ~/.ssh/qa-vm-key vmadminqa@<vm-public-ip-address>`
* `sudo systemctl status docker`
<br/>

***

<img width="1381" alt="image" src="https://user-images.githubusercontent.com/10620142/172044073-d23b2977-3cb2-4373-adb8-551cf8533093.png">

***

<img width="1105" alt="image" src="https://user-images.githubusercontent.com/10620142/172044146-ae022a47-51c6-4476-b0f4-158c131ea6fe.png">

***

<img width="789" alt="image" src="https://user-images.githubusercontent.com/10620142/172044205-6830cc39-5ab9-4005-a2e5-744a35d4895a.png">

***

![image](https://user-images.githubusercontent.com/10620142/169643406-a4b3f88c-a84f-4947-acd5-c36f00b22ee3.png)

***

<img width="812" alt="image" src="https://user-images.githubusercontent.com/10620142/169645106-0e16c46e-c9cc-4ed1-990a-5ee82a7cb1c5.png">

***

<img width="1344" alt="image" src="https://user-images.githubusercontent.com/10620142/172044434-023c8830-48fe-4400-afc1-e316512bb888.png">

***



