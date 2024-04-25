# DevOps Procedures

## Source
- Cloud Foundation Toolkit source for terraform-google-modules - https://github.com/GoogleCloudPlatform/cloud-foundation-toolkit/blob/master/infra/terraform/test-org/org/locals.tf#L147

## TEF Install Procedure
- General guide in https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/wiki/Onboarding#options-for-landing-zone-deployment
- follow end to end Cloud Build / CSR based procedure from 0 to 5 in https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/issues/360
### Existing Organization

### Check IAM roles on super admin

### Add project services
```
michael@cloudshell:~/tef-oldev$ gcloud config set project tef-oldev
Updated property [core/project].
michael@cloudshell:~/tef-oldev (tef-oldev)$ mkdir github
michael@cloudshell:~/tef-oldev (tef-oldev)$ cd github/
michael@cloudshell:~/tef-oldev/github (tef-oldev)$ git clone https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding.git
michael@cloudshell:~/tef-oldev/github (tef-oldev)$ gcloud services enable cloudresourcemanager.googleapis.com
michael@cloudshell:~/tef-oldev/github (tef-oldev)$ gcloud services enable cloudbilling.googleapis.com
michael@cloudshell:~/tef-oldev/github (tef-oldev)$ gcloud services enable iam.googleapis.com
    gcloud services enable cloudkms.googleapis.com
michael@cloudshell:~/tef-oldev/github (tef-oldev)$ gcloud services enable servicenetworking.googleapis.com
michael@cloudshell:~/tef-oldev/github (tef-oldev)$ gcloud services enable cloudidentity.googleapis.com

```

### Terraform downgrade
From 1.7.5 to 1.6.6
https://releases.hashicorp.com/terraform/1.6.6/
```
michael@cloudshell:~/tef-oldev/github/pbmm-on-gcp-onboarding/0-bootstrap (tef-oldev)$ cd ~/
michael@cloudshell:~ (tef-oldev)$ wget https://releases.hashicorp.com/terraform/1.6.6/terraform_1.6.6_linux_amd64.zip
--2024-04-11 01:09:45--  https://releases.hashicorp.com/terraform/1.6.6/terraform_1.6.6_linux_amd64.zip
Resolving releases.hashicorp.com (releases.hashicorp.com)... 13.35.116.98, 13.35.116.16, 13.35.116.54, ...
Connecting to releases.hashicorp.com (releases.hashicorp.com)|13.35.116.98|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 24976120 (24M) [application/zip]
Saving to: ‘terraform_1.6.6_linux_amd64.zip’

terraform_1.6.6_linux_amd64.zip     100%[===================================================================>]  23.82M  43.5MB/s    in 0.5s    

2024-04-11 01:09:45 (43.5 MB/s) - ‘terraform_1.6.6_linux_amd64.zip’ saved [24976120/24976120]

michael@cloudshell:~ (tef-oldev)$ unzip terraform_1.6.6_linux_amd64.zip 
Archive:  terraform_1.6.6_linux_amd64.zip
  inflating: terraform 
michael@cloudshell:~ (tef-oldev)$ which terraform
/usr/bin/terraform
michael@cloudshell:~ (tef-oldev)$ sudo cp terraform /usr/bin
michael@cloudshell:~ (tef-oldev)$ sudo chmod 777 /usr/bin/terraform 
michael@cloudshell:~ (tef-oldev)$ terraform --version
Terraform v1.6.6
on linux_amd64
Your version of Terraform is out of date! The latest version
is 1.8.0. You can update by downloading from https://www.terraform.io/downloads.html   
```

### Terraform Downgrade on demand per cloud shell session
```
michael@cloudshell:~/tef-olxyz/github/gcp-projects (tef-olxyz)$ terraform --version
Terraform v1.7.5
on linux_amd64

Your version of Terraform is out of date! The latest version
is 1.8.0. You can update by downloading from https://www.terraform.io/downloads.html
michael@cloudshell:~/tef-olxyz/github/gcp-projects (tef-olxyz)$ ls ../../
github  README.md  terraform  terraform_1.3.10_linux_amd64.zip
michael@cloudshell:~/tef-olxyz/github/gcp-projects (tef-olxyz)$ 
michael@cloudshell:~/tef-olxyz/github/gcp-projects (tef-olxyz)$ which terraform
/usr/bin/terraform
michael@cloudshell:~/tef-olxyz/github/gcp-projects (tef-olxyz)$ sudo cp ../../terraform /usr/bin/terraform 
michael@cloudshell:~/tef-olxyz/github/gcp-projects (tef-olxyz)$ terraform --version
Terraform v1.3.10
on linux_amd64

Your version of Terraform is out of date! The latest version
is 1.8.0. You can update by downloading from https://www.terraform.io/downloads.html
```


## No terraform output - check statefile or proper directory
```
michael@cloudshell:~/tef-olxyz/github/gcp-networks (tef-olxyz)$ export network_step_sa=$(terraform output -raw networks_step_terraform_service_account_email)
michael@cloudshell:~/tef-olxyz/github/gcp-networks (tef-olxyz)$ echo "network step service account = ${network_step_sa}"
network step service account = ╷
│ Warning: No outputs found
│ 
│ The state file either has no outputs defined, or all the defined outputs are empty. Please define an output in your configuration with the `output` keyword and run `terraform
│ refresh` for it to become available. If you are using interpolation, please verify the interpolated value is not empty. You can use the `terraform console` command to assist.
╵
michael@cloudshell:~/tef-olxyz/github/gcp-networks (tef-olxyz)$ cd ../gcp-bootstrap/
michael@cloudshell:~/tef-olxyz/github/gcp-bootstrap (tef-olxyz)$ cd ../pbmm-on-gcp-onboarding/
michael@cloudshell:~/tef-olxyz/github/pbmm-on-gcp-onboarding (tef-olxyz)$ cd 0-bootstrap/
michael@cloudshell:~/tef-olxyz/github/pbmm-on-gcp-onboarding/0-bootstrap (tef-olxyz)$ export network_step_sa=$(terraform output -raw networks_step_terraform_service_account_email)michael@cloudshell:~/tef-olxyz/github/pbmm-on-gcp-onboarding/0-bootstrap (tef-olxyz)$ echo "network step service account = ${network_step_sa}"
network step service account = sa-terraform-net@prj-b-seed-8919.iam.gserviceaccount.com
michael@cloudshell:~/tef-olxyz/github/pbmm-on-gcp-onboarding/0-bootstrap (tef-olxyz)$ terraform output
bootstrap_step_terraform_service_account_email = "sa-terraform-bootstrap@prj-b-seed-8919.iam.gserviceaccount.com"
cloud_build_peered_network_id = "projects/prj-b-cicd-82vv/global/networks/vpc-b-cbpools"
cloud_build_private_worker_pool_id = "projects/prj-b-cicd-82vv/locations/us-central1/workerPools/private-pool-yqvb"
cloud_build_worker_peered_ip_range = "192.168.0.0/24"
```

## Build and Repositories
### Cloud Build and Cloud Source Repositories
### Azure DevOps
see work in https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/issues/399
#### ADO Setup
- Get a Microsoft account
- Get an Azure account
- Get an ADO account
- - https://learn.microsoft.com/en-us/azure/devops/organizations/billing/overview?view=azure-devops


## FAQ
### Concurrent operations quota exceeded during terraform apply
In this case in 4-projects production apply

see https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/issues/391
retry fixes the API quota CONCURRENT_OPERATIONS_QUOTA_EXCEEDED issue - wait 60 min - now we see all shared VPCs for business units
<img width="1443" alt="Screenshot 2024-04-16 at 16 23 01" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/24765473/9f9ab292-cec4-4ccc-9c8e-ad01073489b3">

<img width="1072" alt="Screenshot 2024-04-16 at 16 20 57" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/24765473/ed89124f-bc2d-4f1e-bc90-6b837e30c148">
