# Design Issues
## DI0: Quota Requests and Viewing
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
## DI4: 20240506: Default Route usage for NGFW / Fortigates
- Discussion with Marian "apply_security_profile_group transparently intercepts the traffic and sends it to the configured firewall endpoint for Layer 7 inspection."
- https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_network_firewall_policy_rule
- https://cloud.google.com/firewall/docs/firewall-policies-rule-details
- https://registry.terraform.io/providers/hashicorp/google/5.22.0/docs/resources/network_security_security_profile_group
