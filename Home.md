Welcome to the CVOTerraformAzure wiki!

## Prerequisites to Install Cloud Manager Connector: <br />
* [Install Azure CLI on Linux](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=dnf) <br />
* [Install Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli) <br />
* [Create an account in Cloud Central](https://cloud.netapp.com/) <br />
* [Allow outbound internet access to the connector](https://docs.netapp.com/us-en/occm/reference_networking_aws.html#outbound-internet-access) <br />
* [Authentication Token with Cloud Central](https://services.cloud.netapp.com/refresh-token) <br />


**1.** Create a new directory and download the [files](https://github.com/jorgeedugona/CVOTerraForm/tree/main/CloudManagerDeployment) "**main.tf**", "**terraform.tf**" and "**terraform.tfvars**" using the following command <br />
**`git clone https://github.com/jorgeedugona/CVOTerraFormAzure.git`** <br />

### Terraform Files <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformUploadFiles.PNG?raw=true" alt="Files"/>
</p>

**4.** Generate and copy an authentication Token from this link [Refresh-Token](https://services.cloud.netapp.com/refresh-token/).  <br />

### Cloud Central Token <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/RefreshTokenGenerator.png?raw=true" alt="Token"/>
</p>

**5.** Configure the AWS Access key, Secret key, region and file output format using the command `aws configure`.  <br />

### AWS configuration <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformAWSConfigure.PNG?raw=true" alt="AWS configuration"/>
</p>

**6.** Enter the AWS region, VPC-ID, Subnet-ID and Token from Cloud Central in the **"terraform.tfvars"**.  <br />

### Variables in terraform.tfvars <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformVariableFile1.PNG?raw=true" alt="Variables"/>
</p>


**7.** Initialize the terraform providers using `terraform init` command.  <br />

### Terraform init <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformInit.png?raw=true" alt="terraform init"/>
</p>

**8.** Check that the providers (**"AWS and NetApp Cloud Manager"**) were initialized successfully.  <br />

### Terraform init <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformInit1.png?raw=true" alt="Terraform init"/>
</p>

**9.** Run `terraform plan` command.  <br />

### Terraform plan <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformPlan.png?raw=true" alt="Terraform plan"/>
</p>

**10.** Run `terraform apply` command.  <br />

### Terraform apply <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformApply.png?raw=true" alt=""/>
</p>

**11.** Enter **YES** to accept the deployment.  <br />

### Terraform apply <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformApply1.png?raw=true" alt=""/>
</p>

**12.** Wait until the deployment is finished, it usually takes 5-6mins. If this takes longer its likely to do with networking connectivity. Make sure that the subnet where the Cloud Connector is being deployed has internet outbound connectivity - check this [Link](https://docs.netapp.com/us-en/occm/reference_networking_cloud_manager.html#endpoints-to-manage-resources-in-aws) for further details. if the deployment fails due to networking issues you would need to delete the VM manually and then run `terraform destroy` command as it is explain in [Page number 2](https://github.com/jorgeedugona/CVOTerraForm/wiki/Destroying-Cloud-Manager-Connector).  <br />

### Deployment completed <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/CVOTerraForm/blob/main/images/TerraformApply2.png?raw=true" alt=""/>
</p>