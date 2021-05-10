Welcome to the CVOTerraformAzure wiki!

## Prerequisites to Install Cloud Manager Connector in Azure: <br />
* [Install Azure CLI on Linux](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=dnf) <br />
* [Install Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli) <br />
* [Create an account in Cloud Central](https://cloud.netapp.com/) <br />
* [Allow outbound internet access to the connector](https://docs.netapp.com/us-en/occm/reference_networking_azure.html#outbound-internet-access) <br />
* [Authentication Token with Cloud Central](https://services.cloud.netapp.com/refresh-token) <br />


**1.** Create a new directory and download the [files](https://github.com/jorgeedugona/CVOTerraForm/tree/main/CloudManagerDeployment) "**main.tf**", "**terraform.tf**" and "**terraform.tfvars**" using the following command <br />
**`git clone https://github.com/jorgeedugona/CVOTerraFormAzure.git`** <br />

### Terraform Files <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformUploadFiles.PNG?raw=true" alt="Files"/>
</p>

**2.** Generate and copy an authentication Token from this link [Refresh-Token](https://services.cloud.netapp.com/refresh-token/).  <br />

### Cloud Central Token <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/RefreshTokenGenerator.png?raw=true" alt="Token"/>
</p>

**3.** Authenticate with your Azure credentials using `az login`.  <br />

### Azure Authentication step 1 <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOazlogin.PNG" alt="Azure Authentication"/>
</p>

### Azure Authentication step 2<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOazlogin1.PNG" alt="Azure Authentication"/>
</p>

### Azure Authentication step 3<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOazlogin2.PNG" alt="Azure Authentication"/>
</p>

### Azure Authentication step 4<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOazlogin3.PNG" alt="Azure Authentication"/>
</p>

### Azure Authentication step 5<br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOazlogin4.PNG" alt="Azure Authentication"/>
</p>

**4.** Copy the Account ID from Cloud Manager SaaS account.   <br />

### Click on Account Dropdown -> Manage Account ->  Account ID  <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOAccountID.PNG" alt="Azure Authentication"/>
</p>

**5.** Enter the following variables in the **"terraform.tfvars"** file:  <br />
* Cloud Central account Token. <br />
* Location. <br />
* Azure Subscription ID. <br />
* Company Name. <br />
* Resource Group Name. <br />
* VNet Name. <br /> 
* Subnet Name. <br />
* Account ID <br /> 
* Public IP Address (True/False). <br /> 
* Username and Password of the VM connector.  <br />

### Variables in terraform.tfvars <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOTerraformVariableFileCM.PNG" alt="Variables"/>
</p>

**6.** Initialize the terraform providers using `terraform init` command.  <br />

### Terraform init <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOTerraformInit.PNG" alt="terraform init"/>
</p>

**8.** Check that the providers (**"Azure and NetApp Cloud Manager"**) were initialized successfully.  <br />

### Terraform init <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOTerraformInit.PNG" alt="Terraform init"/>
</p>

**9.** Run `terraform plan` command.  <br />

### Terraform plan <br />
<p align="center">
  <img src="" alt="Terraform plan"/>
</p>

**10.** Run `terraform apply` command.  <br />

### Terraform apply <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOTerraformApply.PNG" alt=""/>
</p>

**11.** Enter **YES** to accept the deployment.  <br />

### Terraform apply <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOTerraformDeployment.PNG" alt=""/>
</p>

**12.** Wait until the deployment is finished, it usually takes 5-6mins. If this takes longer its likely to do with networking connectivity. Make sure that the subnet where the Cloud Connector is being deployed has internet outbound connectivity - check this [Link](https://docs.netapp.com/us-en/occm/reference_networking_azure.html#outbound-internet-access) for further details. if the deployment fails due to networking issues you would need to delete the VM manually and then run `terraform destroy` command as it is explain in [Page number 2](https://github.com/jorgeedugona/CVOTerraForm/wiki/Destroying-Cloud-Manager-Connector).  <br />

### Deployment completed <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraformAzure/blob/main/images/AzureCVOTerraformDeployment1.PNG" alt=""/>
</p>
