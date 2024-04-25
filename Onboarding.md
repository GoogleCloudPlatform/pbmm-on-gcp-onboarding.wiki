# Onboarding
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/wiki/Onboarding

# Options for Landing Zone Deployment
V20240525
## Issues general to the Landing Zone
- full automation is pending - there are script fragments in the 6 readmes but care must be taken to mitigate any out of order execution
- periodic terraform timeouts - retry
- periodic API quota issues - retry after 30 min
- Some IAM permissions issues may still be existing - most are added
- Make sure to have over 50 project and billing quota
- Issues running terraform locally on windows machines because of symlinks

## Cloud Build and CSR based Deployment
- working but note issues above
- use the following clean branch for cloud build
- - https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/tree/243-tef-retrofit
- - with changes in https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/pull/366
- - and add https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/pull/363
- will deploy until 5-app-infra but the CB triggers are missing for this section - adding
## ADO based Deployment
- in progress in main
- ADO dockerfile and pipeline work is currently interleaved in main as a WIP
- repo is being localized and pipelines are being added
- cb bootstrap module is commented out
## Feature Requests in queue
- a replacement for the transitivity VMs via Fortinet Fortigates and optionally GCP Firewall+/NGFW
-