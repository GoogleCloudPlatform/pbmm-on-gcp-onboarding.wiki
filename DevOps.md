# DevOps Procedures

## TEF Install Procedure
### Existing Organization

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
