# Design Issues
## DI0: Quota Requests and Viewing
- billing - 5 default - need 55
- project - 20 default - need 55
- VPCs per project - 8
## DI1: 20240410: Shared VPC
- https://cloud.google.com/vpc/docs/shared-vpc
## DI2: 20240410: tfvars config for distributing billing across projects/environments
For example use different billing accounts across dev/prod/non-prod
## DI3: 20240506: NGFW / Firewall+ Teraform module
- https://github.com/hashicorp/terraform-provider-google/pull/18025
## DI4: 20240506: 25 peering limit
- ref: https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/issues/396
- Look at NCC but it is not available in the 2 nane regions yet.
- https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/overview
- Note: certain managed services like Dataproc will use up a peering connection under the hood
- Note: PSA will implement the private connection as a peering connection
## DI4: 20240506: Default Route usage for NGFW / Fortigates
- Discussion with Marian "apply_security_profile_group transparently intercepts the traffic and sends it to the configured firewall endpoint for Layer 7 inspection."
- https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_network_firewall_policy_rule
- https://cloud.google.com/firewall/docs/firewall-policies-rule-details
- https://registry.terraform.io/providers/hashicorp/google/5.22.0/docs/resources/network_security_security_profile_group

## DI5: Private GCP Access - 6 Scenarios
There are several access methods partitioned by API or VPC access internal and external to GCP like PGA, PSC and PSA - here we detail each scenario and requirement
- https://cloud.google.com/vpc/docs/private-access-options#connect-google-apis
### Google APIs: Private Google Access
### Google APIs: Private Service Connect - Endpoints and Backends
### VPC: Private Service Connect - Endpoints and Backends
### VPC: Service Connection Policies
### VPC: Private Service Access
- PSA will be implemented as a peering connection - using up one of the 25 quota - https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/wiki/Design-Issues#di4-20240506-25-peering-limit
### VPC: Serverless VPC Access
- https://cloud.google.com/vpc/docs/serverless-vpc-access

