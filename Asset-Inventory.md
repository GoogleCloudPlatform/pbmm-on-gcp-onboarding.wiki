# Asset Inventory



20240416: Deployed as-is until 4-projects : common + production + development

## CSR
<img width="1466" alt="Screenshot 2024-04-17 at 13 29 23" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/24765473/1f90e017-f462-4a41-82c1-7d32c536c325">

## Cloud Build
<img width="1456" alt="Screenshot 2024-04-17 at 13 29 04" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/24765473/aec0a4a2-9079-4233-bbd8-708dfdae26b5">



## serviceusage.Service,559

## compute.Route,141

## iam.ServiceAccount,108

## logging.LogSink,78

## logging.LogBucket,75

## cloudbilling.ProjectBillingInfo,51

## cloudresourcemanager.Project,51


## compute.Project,49

## compute.Subnetwork,39

## compute.Address,38



Name | Resource type | Project Id | Display name | Create time | Update time | Status | Folders | Organization | Parent asset type | Parent full resource name | KMS keys | Direct tags | Description | Location | Labels | Network tags | Additional   attributes |   |   |   |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
//compute.googleapis.com/projects/prj-d-bu1sample-peering-8a3v/regions/us-central1/addresses/dns-forwarding-b3ca453997cfe2d4 | compute.Address | prj-d-bu1sample-peering-8a3v | dns-forwarding-b3ca453997cfe2d4 | 2024-04-17T00:11:31Z | null | RESERVED | [folders/534065666513,folders/353249398002,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-bu1sample-peering-8a3v | [] | [] |   | us-central1 | {} | [] | {address:10.3.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-bu2sample-peering-tts2/regions/us-central1/addresses/dns-forwarding-389c2fc6927b2f91 | compute.Address | prj-d-bu2sample-peering-tts2 | dns-forwarding-389c2fc6927b2f91 | 2024-04-17T00:08:01Z | null | RESERVED | [folders/907431200680,folders/353249398002,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-bu2sample-peering-tts2 | [] | [] |   | us-central1 | {} | [] | {address:10.4.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-bu1sample-peering-ua1b/regions/us-central1/addresses/dns-forwarding-755dd4056d8a8f3a | compute.Address | prj-p-bu1sample-peering-ua1b | dns-forwarding-755dd4056d8a8f3a | 2024-04-16T20:16:41Z | null | RESERVED | [folders/752396647766,folders/206926817949,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-bu1sample-peering-ua1b | [] | [] |   | us-central1 | {} | [] | {address:10.3.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-bu2sample-peering-snb4/regions/us-central1/addresses/dns-forwarding-867cf838acdd71c0 | compute.Address | prj-p-bu2sample-peering-snb4 | dns-forwarding-867cf838acdd71c0 | 2024-04-16T19:14:43Z | null | RESERVED | [folders/896894569287,folders/206926817949,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-bu2sample-peering-snb4 | [] | [] |   | us-central1 | {} | [] | {address:10.4.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-base-b12y/global/addresses/ga-n-shared-base-spoke-vpc-peering-internal | compute.Address | prj-n-shared-base-b12y | ga-n-shared-base-spoke-vpc-peering-internal | 2024-04-13T23:28:53Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-base-b12y | [] | [] |   | global | {} | [] | {address:10.16.16.0} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-restricted-qnv6/global/addresses/ga-n-shared-restricted-spoke-vpc-peering-internal | compute.Address | prj-n-shared-restricted-qnv6 | ga-n-shared-restricted-spoke-vpc-peering-internal | 2024-04-13T23:28:39Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-restricted-qnv6 | [] | [] |   | global | {} | [] | {address:10.16.48.0} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-base-b12y/regions/us-west1/addresses/dns-forwarding-9e9a62e4978605b9 | compute.Address | prj-n-shared-base-b12y | dns-forwarding-9e9a62e4978605b9 | 2024-04-13T23:28:37Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-base-b12y | [] | [] |   | us-west1 | {} | [] | {address:10.0.128.2} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-restricted-qnv6/regions/us-west1/addresses/dns-forwarding-5824518ac0efbcd4 | compute.Address | prj-n-shared-restricted-qnv6 | dns-forwarding-5824518ac0efbcd4 | 2024-04-13T23:28:22Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-restricted-qnv6 | [] | [] |   | us-west1 | {} | [] | {address:10.8.128.2} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-base-b12y/regions/us-central1/addresses/dns-forwarding-584670734a76a336 | compute.Address | prj-n-shared-base-b12y | dns-forwarding-584670734a76a336 | 2024-04-13T23:28:22Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-base-b12y | [] | [] |   | us-central1 | {} | [] | {address:10.1.128.2} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-restricted-qnv6/regions/us-central1/addresses/dns-forwarding-b93763531551665 | compute.Address | prj-n-shared-restricted-qnv6 | dns-forwarding-b93763531551665 | 2024-04-13T23:28:10Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-restricted-qnv6 | [] | [] |   | us-central1 | {} | [] | {address:10.9.128.2} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-base-b12y/global/addresses/global-psconnect-ip | compute.Address | prj-n-shared-base-b12y | global-psconnect-ip | 2024-04-13T23:28:05Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-base-b12y | [] | [] |   | global | {} | [] | {address:10.17.0.3} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-restricted-qnv6/global/addresses/global-psconnect-ip | compute.Address | prj-n-shared-restricted-qnv6 | global-psconnect-ip | 2024-04-13T23:27:55Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-restricted-qnv6 | [] | [] |   | global | {} | [] | {address:10.17.0.7} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-base-nlqs/global/addresses/ga-d-shared-base-spoke-vpc-peering-internal | compute.Address | prj-d-shared-base-nlqs | ga-d-shared-base-spoke-vpc-peering-internal | 2024-04-13T23:14:02Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-base-nlqs | [] | [] |   | global | {} | [] | {address:10.16.8.0} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-restricted-j004/global/addresses/ga-d-shared-restricted-spoke-vpc-peering-internal | compute.Address | prj-d-shared-restricted-j004 | ga-d-shared-restricted-spoke-vpc-peering-internal | 2024-04-13T23:13:48Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-restricted-j004 | [] | [] |   | global | {} | [] | {address:10.16.40.0} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-base-nlqs/regions/us-west1/addresses/dns-forwarding-61bf45e8fa33b955 | compute.Address | prj-d-shared-base-nlqs | dns-forwarding-61bf45e8fa33b955 | 2024-04-13T23:13:48Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-base-nlqs | [] | [] |   | us-west1 | {} | [] | {address:10.0.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-base-nlqs/regions/us-central1/addresses/dns-forwarding-880fed58e2130c96 | compute.Address | prj-d-shared-base-nlqs | dns-forwarding-880fed58e2130c96 | 2024-04-13T23:13:35Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-base-nlqs | [] | [] |   | us-central1 | {} | [] | {address:10.1.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-restricted-j004/regions/us-west1/addresses/dns-forwarding-f2aa12296942f8fa | compute.Address | prj-d-shared-restricted-j004 | dns-forwarding-f2aa12296942f8fa | 2024-04-13T23:13:30Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-restricted-j004 | [] | [] |   | us-west1 | {} | [] | {address:10.8.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-restricted-j004/regions/us-central1/addresses/dns-forwarding-74336e6a1b978a7f | compute.Address | prj-d-shared-restricted-j004 | dns-forwarding-74336e6a1b978a7f | 2024-04-13T23:13:24Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-restricted-j004 | [] | [] |   | us-central1 | {} | [] | {address:10.9.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-base-nlqs/global/addresses/global-psconnect-ip | compute.Address | prj-d-shared-base-nlqs | global-psconnect-ip | 2024-04-13T23:13:16Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-base-nlqs | [] | [] |   | global | {} | [] | {address:10.17.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-restricted-j004/global/addresses/global-psconnect-ip | compute.Address | prj-d-shared-restricted-j004 | global-psconnect-ip | 2024-04-13T23:13:05Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-restricted-j004 | [] | [] |   | global | {} | [] | {address:10.17.0.6} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-restricted-2pqc/global/addresses/ga-p-shared-restricted-spoke-vpc-peering-internal | compute.Address | prj-p-shared-restricted-2pqc | ga-p-shared-restricted-spoke-vpc-peering-internal | 2024-04-13T23:02:06Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-restricted-2pqc | [] | [] |   | global | {} | [] | {address:10.16.56.0} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-restricted-2pqc/regions/us-west1/addresses/dns-forwarding-5a63ee9ccc9fd8a4 | compute.Address | prj-p-shared-restricted-2pqc | dns-forwarding-5a63ee9ccc9fd8a4 | 2024-04-13T23:01:46Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-restricted-2pqc | [] | [] |   | us-west1 | {} | [] | {address:10.8.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-base-oae0/regions/us-west1/addresses/dns-forwarding-cb1cd7abee2e33f3 | compute.Address | prj-p-shared-base-oae0 | dns-forwarding-cb1cd7abee2e33f3 | 2024-04-13T23:01:40Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-base-oae0 | [] | [] |   | us-west1 | {} | [] | {address:10.0.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-base-oae0/global/addresses/ga-p-shared-base-spoke-vpc-peering-internal | compute.Address | prj-p-shared-base-oae0 | ga-p-shared-base-spoke-vpc-peering-internal | 2024-04-13T23:01:39Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-base-oae0 | [] | [] |   | global | {} | [] | {address:10.16.24.0} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-restricted-2pqc/regions/us-central1/addresses/dns-forwarding-acba6fc31d22d1ba | compute.Address | prj-p-shared-restricted-2pqc | dns-forwarding-acba6fc31d22d1ba | 2024-04-13T23:01:30Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-restricted-2pqc | [] | [] |   | us-central1 | {} | [] | {address:10.9.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-restricted-2pqc/global/addresses/global-psconnect-ip | compute.Address | prj-p-shared-restricted-2pqc | global-psconnect-ip | 2024-04-13T23:01:25Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-restricted-2pqc | [] | [] |   | global | {} | [] | {address:10.17.0.8} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-base-oae0/regions/us-central1/addresses/dns-forwarding-fe67df536e17d6bc | compute.Address | prj-p-shared-base-oae0 | dns-forwarding-fe67df536e17d6bc | 2024-04-13T23:01:19Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-base-oae0 | [] | [] |   | us-central1 | {} | [] | {address:10.1.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-base-oae0/global/addresses/global-psconnect-ip | compute.Address | prj-p-shared-base-oae0 | global-psconnect-ip | 2024-04-13T23:01:02Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-base-oae0 | [] | [] |   | global | {} | [] | {address:10.17.0.4} |   |   |   |  
//compute.googleapis.com/projects/prj-c-restricted-net-hub-a8d5/regions/us-west1/addresses/dns-forwarding-1533bc833ce66a76 | compute.Address | prj-c-restricted-net-hub-a8d5 | dns-forwarding-1533bc833ce66a76 | 2024-04-13T21:51:56Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-restricted-net-hub-a8d5 | [] | [] |   | us-west1 | {} | [] | {address:10.8.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-c-restricted-net-hub-a8d5/regions/us-central1/addresses/dns-forwarding-c9c8f39f133bf52b | compute.Address | prj-c-restricted-net-hub-a8d5 | dns-forwarding-c9c8f39f133bf52b | 2024-04-13T21:51:43Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-restricted-net-hub-a8d5 | [] | [] |   | us-central1 | {} | [] | {address:10.9.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-c-base-net-hub-5y8h/regions/us-west1/addresses/dns-forwarding-88c4e56d18b5134a | compute.Address | prj-c-base-net-hub-5y8h | dns-forwarding-88c4e56d18b5134a | 2024-04-13T21:51:40Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-base-net-hub-5y8h | [] | [] |   | us-west1 | {} | [] | {address:10.0.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-c-base-net-hub-5y8h/regions/us-central1/addresses/dns-forwarding-4cb255dc12cc4785 | compute.Address | prj-c-base-net-hub-5y8h | dns-forwarding-4cb255dc12cc4785 | 2024-04-13T21:51:31Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-base-net-hub-5y8h | [] | [] |   | us-central1 | {} | [] | {address:10.1.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-c-restricted-net-hub-a8d5/global/addresses/global-psconnect-ip | compute.Address | prj-c-restricted-net-hub-a8d5 | global-psconnect-ip | 2024-04-13T21:51:30Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-restricted-net-hub-a8d5 | [] | [] |   | global | {} | [] | {address:10.17.0.5} |   |   |   |  
//compute.googleapis.com/projects/prj-c-base-net-hub-5y8h/global/addresses/global-psconnect-ip | compute.Address | prj-c-base-net-hub-5y8h | global-psconnect-ip | 2024-04-13T21:51:16Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-base-net-hub-5y8h | [] | [] |   | global | {} | [] | {address:10.17.0.1} |   |   |   |  
//compute.googleapis.com/projects/prj-c-dns-hub-6f4b/regions/us-west1/addresses/dns-forwarding-848d66edb70296a6 | compute.Address | prj-c-dns-hub-6f4b | dns-forwarding-848d66edb70296a6 | 2024-04-13T21:50:39Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-dns-hub-6f4b | [] | [] |   | us-west1 | {} | [] | {address:172.16.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-c-dns-hub-6f4b/regions/us-central1/addresses/dns-forwarding-699b84eba78f848a | compute.Address | prj-c-dns-hub-6f4b | dns-forwarding-699b84eba78f848a | 2024-04-13T21:50:31Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-dns-hub-6f4b | [] | [] |   | us-central1 | {} | [] | {address:172.16.0.130} |   |   |  
//compute.googleapis.com/projects/prj-b-cicd-82vv/regions/us-central1/addresses/dns-forwarding-74d21216b0f67cc2 | compute.Address | prj-b-cicd-82vv | dns-forwarding-74d21216b0f67cc2 | 2024-04-09T16:02:49Z | null | RESERVED | [folders/173484768969,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-b-cicd-82vv | [] | [] |   | us-central1 | {} | [] | {address:10.3.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-b-cicd-82vv/global/addresses/ga-b-cbpools-worker-pool-range | compute.Address | prj-b-cicd-82vv | ga-b-cbpools-worker-pool-range | 2024-04-09T16:02:35Z | null | RESERVED | [folders/173484768969,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-b-cicd-82vv | [] | [] |   | global | {} | [] | {address:192.168.0.0} |   |   |   |  

## dns.ManagedZone,33

## storage.Bucket,29

## orgpolicy.Policy,19

## cloudbuild.BuildTrigger,15

## compute.FirewallPolicy,15

## compute.Network,14

vpc-b-cbpools | compute.Network | prj-b-cicd-82vv | global |   | Apr 9, 2024, 4:02:02 PM |   |   |   |   |   |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
vpc-c-dns-hub | compute.Network | prj-c-dns-hub-6f4b | global |   | Apr 13, 2024, 9:49:43 PM |   |   |   |   |   |  
vpc-c-shared-restricted-hub | compute.Network | prj-c-restricted-net-hub-a8d5 | global |   | Apr 13, 2024, 9:50:44 PM |   |   |   |   |   |  
vpc-c-shared-base-hub | compute.Network | prj-c-base-net-hub-5y8h | global |   | Apr 13, 2024, 9:50:44 PM |   |   |   |   |   |  
vpc-p-shared-base-spoke | compute.Network | prj-p-shared-base-oae0 | global |   | Apr 13, 2024, 11:00:39 PM |   |   |   |   |   |  
vpc-p-shared-restricted-spoke | compute.Network | prj-p-shared-restricted-2pqc | global |   | Apr 13, 2024, 11:00:39 PM |   |   |   |   |   |  
vpc-d-shared-base-spoke | compute.Network | prj-d-shared-base-nlqs | global |   | Apr 13, 2024, 11:12:42 PM |   |   |   |   |   |  
vpc-d-shared-restricted-spoke | compute.Network | prj-d-shared-restricted-j004 | global |   | Apr 13, 2024, 11:12:42 PM |   |   |   |   |   |  
vpc-n-shared-base-spoke | compute.Network | prj-n-shared-base-b12y | global |   | Apr 13, 2024, 11:27:33 PM |   |   |   |   |   |  
vpc-n-shared-restricted-spoke | compute.Network | prj-n-shared-restricted-qnv6 | global |   | Apr 13, 2024, 11:27:33 PM |   |   |   |   |   |  
vpc-p-peering-base | compute.Network | prj-p-bu2sample-peering-snb4 | global |   | Apr 16, 2024, 7:13:42 PM |   |   |   |   |   |  
vpc-p-peering-base | compute.Network | prj-p-bu1sample-peering-ua1b | global |   | Apr 16, 2024, 8:15:50 PM

## compute.Router,12

## cloudresourcemanager.Folder,11

## dns.Policy,10

## compute.ForwardingRule,8

## iam.ServiceAccountKey,8

## servicedirectory.Endpoint,8

## servicedirectory.Namespace,8

## servicedirectory.Service,8

## identity.ServicePerimeter,7

## cloudkms.CryptoKey,6

## cloudkms.CryptoKeyVersion,6

## cloudkms.KeyRing,6

## cloudresourcemanager.TagValue,4

## identity.AccessLevel,4

## artifactregistry.DockerImage,3

## pubsub.Subscription,3

## pubsub.Topic,3

## artifactregistry.Repository,2

## bigquery.Dataset,2

## bigquery.Table,1

## cloudbilling.BillingAccount,1

## cloudbuild.WorkerPool,1

## cloudfunctions.Function,1

## cloudresourcemanager.Organization,1

## cloudresourcemanager.TagKey,1

## compute.Firewall,1

## eventarc.Trigger,1

## identity.AccessPolicy,1

## run.Revision,1

## run.Service,1

## workflows.Workflow,1



20240416: Deployed as-is until 4-projects : common + production

```
serviceusage.Service,513
compute.Route,125
iam.ServiceAccount,88
logging.LogSink,78
logging.LogBucket,75
cloudbilling.ProjectBillingInfo,41
cloudresourcemanager.Project,41
compute.Project,39
compute.Subnetwork,37
compute.Address,36
dns.ManagedZone,33
storage.Bucket,27
orgpolicy.Policy,19
cloudbuild.BuildTrigger,15
compute.FirewallPolicy,13
compute.Network,12
compute.Router,12
dns.Policy,10
cloudresourcemanager.Folder,9
compute.ForwardingRule,8
iam.ServiceAccountKey,8
servicedirectory.Endpoint,8
servicedirectory.Namespace,8
servicedirectory.Service,8
identity.ServicePerimeter,7
cloudkms.CryptoKey,4
cloudkms.CryptoKeyVersion,4
cloudkms.KeyRing,4
cloudresourcemanager.TagValue,4
identity.AccessLevel,4
artifactregistry.DockerImage,3
pubsub.Subscription,3
pubsub.Topic,3
artifactregistry.Repository,2
bigquery.Dataset,2
bigquery.Table,1
cloudbilling.BillingAccount,1
cloudbuild.WorkerPool,1
cloudfunctions.Function,1
cloudresourcemanager.Organization,1
cloudresourcemanager.TagKey,1
compute.Firewall,1
eventarc.Trigger,1
identity.AccessPolicy,1
run.Revision,1
run.Service,1
workflows.Workflow,1
```

### Projects
39 projects (non-production and dev pending in 4-projects)
10 projects across production-bu1/bu2
20 more pending - but I may not run both 
<img width="969" alt="Screenshot 2024-04-16 at 16 31 20" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/24765473/58929d2e-a925-4780-a42b-6cc61b8bff45">
<img width="947" alt="Screenshot 2024-04-16 at 16 32 03" src="https://github.com/GoogleCloudPlatform/pbmm-on-gcp-onboarding/assets/24765473/34ef92a3-9d75-4e34-9dbe-ad9016312ff0">


## CSV Export - 20240416

Name | Resource type | Project Id | Display name | Create time | Update time | Status | Folders | Organization | Parent asset type | Parent full resource name | KMS keys | Direct tags | Description | Location | Labels | Network tags | Additional   attributes |   |   |   |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
//compute.googleapis.com/projects/prj-d-bu1sample-peering-8a3v/regions/us-central1/addresses/dns-forwarding-b3ca453997cfe2d4 | compute.Address | prj-d-bu1sample-peering-8a3v | dns-forwarding-b3ca453997cfe2d4 | 2024-04-17T00:11:31Z | null | RESERVED | [folders/534065666513,folders/353249398002,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-bu1sample-peering-8a3v | [] | [] |   | us-central1 | {} | [] | {address:10.3.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-bu2sample-peering-tts2/regions/us-central1/addresses/dns-forwarding-389c2fc6927b2f91 | compute.Address | prj-d-bu2sample-peering-tts2 | dns-forwarding-389c2fc6927b2f91 | 2024-04-17T00:08:01Z | null | RESERVED | [folders/907431200680,folders/353249398002,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-bu2sample-peering-tts2 | [] | [] |   | us-central1 | {} | [] | {address:10.4.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-bu1sample-peering-ua1b/regions/us-central1/addresses/dns-forwarding-755dd4056d8a8f3a | compute.Address | prj-p-bu1sample-peering-ua1b | dns-forwarding-755dd4056d8a8f3a | 2024-04-16T20:16:41Z | null | RESERVED | [folders/752396647766,folders/206926817949,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-bu1sample-peering-ua1b | [] | [] |   | us-central1 | {} | [] | {address:10.3.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-bu2sample-peering-snb4/regions/us-central1/addresses/dns-forwarding-867cf838acdd71c0 | compute.Address | prj-p-bu2sample-peering-snb4 | dns-forwarding-867cf838acdd71c0 | 2024-04-16T19:14:43Z | null | RESERVED | [folders/896894569287,folders/206926817949,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-bu2sample-peering-snb4 | [] | [] |   | us-central1 | {} | [] | {address:10.4.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-base-b12y/global/addresses/ga-n-shared-base-spoke-vpc-peering-internal | compute.Address | prj-n-shared-base-b12y | ga-n-shared-base-spoke-vpc-peering-internal | 2024-04-13T23:28:53Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-base-b12y | [] | [] |   | global | {} | [] | {address:10.16.16.0} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-restricted-qnv6/global/addresses/ga-n-shared-restricted-spoke-vpc-peering-internal | compute.Address | prj-n-shared-restricted-qnv6 | ga-n-shared-restricted-spoke-vpc-peering-internal | 2024-04-13T23:28:39Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-restricted-qnv6 | [] | [] |   | global | {} | [] | {address:10.16.48.0} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-base-b12y/regions/us-west1/addresses/dns-forwarding-9e9a62e4978605b9 | compute.Address | prj-n-shared-base-b12y | dns-forwarding-9e9a62e4978605b9 | 2024-04-13T23:28:37Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-base-b12y | [] | [] |   | us-west1 | {} | [] | {address:10.0.128.2} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-restricted-qnv6/regions/us-west1/addresses/dns-forwarding-5824518ac0efbcd4 | compute.Address | prj-n-shared-restricted-qnv6 | dns-forwarding-5824518ac0efbcd4 | 2024-04-13T23:28:22Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-restricted-qnv6 | [] | [] |   | us-west1 | {} | [] | {address:10.8.128.2} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-base-b12y/regions/us-central1/addresses/dns-forwarding-584670734a76a336 | compute.Address | prj-n-shared-base-b12y | dns-forwarding-584670734a76a336 | 2024-04-13T23:28:22Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-base-b12y | [] | [] |   | us-central1 | {} | [] | {address:10.1.128.2} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-restricted-qnv6/regions/us-central1/addresses/dns-forwarding-b93763531551665 | compute.Address | prj-n-shared-restricted-qnv6 | dns-forwarding-b93763531551665 | 2024-04-13T23:28:10Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-restricted-qnv6 | [] | [] |   | us-central1 | {} | [] | {address:10.9.128.2} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-base-b12y/global/addresses/global-psconnect-ip | compute.Address | prj-n-shared-base-b12y | global-psconnect-ip | 2024-04-13T23:28:05Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-base-b12y | [] | [] |   | global | {} | [] | {address:10.17.0.3} |   |   |   |  
//compute.googleapis.com/projects/prj-n-shared-restricted-qnv6/global/addresses/global-psconnect-ip | compute.Address | prj-n-shared-restricted-qnv6 | global-psconnect-ip | 2024-04-13T23:27:55Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-n-shared-restricted-qnv6 | [] | [] |   | global | {} | [] | {address:10.17.0.7} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-base-nlqs/global/addresses/ga-d-shared-base-spoke-vpc-peering-internal | compute.Address | prj-d-shared-base-nlqs | ga-d-shared-base-spoke-vpc-peering-internal | 2024-04-13T23:14:02Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-base-nlqs | [] | [] |   | global | {} | [] | {address:10.16.8.0} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-restricted-j004/global/addresses/ga-d-shared-restricted-spoke-vpc-peering-internal | compute.Address | prj-d-shared-restricted-j004 | ga-d-shared-restricted-spoke-vpc-peering-internal | 2024-04-13T23:13:48Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-restricted-j004 | [] | [] |   | global | {} | [] | {address:10.16.40.0} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-base-nlqs/regions/us-west1/addresses/dns-forwarding-61bf45e8fa33b955 | compute.Address | prj-d-shared-base-nlqs | dns-forwarding-61bf45e8fa33b955 | 2024-04-13T23:13:48Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-base-nlqs | [] | [] |   | us-west1 | {} | [] | {address:10.0.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-base-nlqs/regions/us-central1/addresses/dns-forwarding-880fed58e2130c96 | compute.Address | prj-d-shared-base-nlqs | dns-forwarding-880fed58e2130c96 | 2024-04-13T23:13:35Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-base-nlqs | [] | [] |   | us-central1 | {} | [] | {address:10.1.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-restricted-j004/regions/us-west1/addresses/dns-forwarding-f2aa12296942f8fa | compute.Address | prj-d-shared-restricted-j004 | dns-forwarding-f2aa12296942f8fa | 2024-04-13T23:13:30Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-restricted-j004 | [] | [] |   | us-west1 | {} | [] | {address:10.8.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-restricted-j004/regions/us-central1/addresses/dns-forwarding-74336e6a1b978a7f | compute.Address | prj-d-shared-restricted-j004 | dns-forwarding-74336e6a1b978a7f | 2024-04-13T23:13:24Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-restricted-j004 | [] | [] |   | us-central1 | {} | [] | {address:10.9.64.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-base-nlqs/global/addresses/global-psconnect-ip | compute.Address | prj-d-shared-base-nlqs | global-psconnect-ip | 2024-04-13T23:13:16Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-base-nlqs | [] | [] |   | global | {} | [] | {address:10.17.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-d-shared-restricted-j004/global/addresses/global-psconnect-ip | compute.Address | prj-d-shared-restricted-j004 | global-psconnect-ip | 2024-04-13T23:13:05Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-d-shared-restricted-j004 | [] | [] |   | global | {} | [] | {address:10.17.0.6} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-restricted-2pqc/global/addresses/ga-p-shared-restricted-spoke-vpc-peering-internal | compute.Address | prj-p-shared-restricted-2pqc | ga-p-shared-restricted-spoke-vpc-peering-internal | 2024-04-13T23:02:06Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-restricted-2pqc | [] | [] |   | global | {} | [] | {address:10.16.56.0} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-restricted-2pqc/regions/us-west1/addresses/dns-forwarding-5a63ee9ccc9fd8a4 | compute.Address | prj-p-shared-restricted-2pqc | dns-forwarding-5a63ee9ccc9fd8a4 | 2024-04-13T23:01:46Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-restricted-2pqc | [] | [] |   | us-west1 | {} | [] | {address:10.8.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-base-oae0/regions/us-west1/addresses/dns-forwarding-cb1cd7abee2e33f3 | compute.Address | prj-p-shared-base-oae0 | dns-forwarding-cb1cd7abee2e33f3 | 2024-04-13T23:01:40Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-base-oae0 | [] | [] |   | us-west1 | {} | [] | {address:10.0.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-base-oae0/global/addresses/ga-p-shared-base-spoke-vpc-peering-internal | compute.Address | prj-p-shared-base-oae0 | ga-p-shared-base-spoke-vpc-peering-internal | 2024-04-13T23:01:39Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-base-oae0 | [] | [] |   | global | {} | [] | {address:10.16.24.0} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-restricted-2pqc/regions/us-central1/addresses/dns-forwarding-acba6fc31d22d1ba | compute.Address | prj-p-shared-restricted-2pqc | dns-forwarding-acba6fc31d22d1ba | 2024-04-13T23:01:30Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-restricted-2pqc | [] | [] |   | us-central1 | {} | [] | {address:10.9.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-restricted-2pqc/global/addresses/global-psconnect-ip | compute.Address | prj-p-shared-restricted-2pqc | global-psconnect-ip | 2024-04-13T23:01:25Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-restricted-2pqc | [] | [] |   | global | {} | [] | {address:10.17.0.8} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-base-oae0/regions/us-central1/addresses/dns-forwarding-fe67df536e17d6bc | compute.Address | prj-p-shared-base-oae0 | dns-forwarding-fe67df536e17d6bc | 2024-04-13T23:01:19Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-base-oae0 | [] | [] |   | us-central1 | {} | [] | {address:10.1.192.2} |   |   |   |  
//compute.googleapis.com/projects/prj-p-shared-base-oae0/global/addresses/global-psconnect-ip | compute.Address | prj-p-shared-base-oae0 | global-psconnect-ip | 2024-04-13T23:01:02Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-p-shared-base-oae0 | [] | [] |   | global | {} | [] | {address:10.17.0.4} |   |   |   |  
//compute.googleapis.com/projects/prj-c-restricted-net-hub-a8d5/regions/us-west1/addresses/dns-forwarding-1533bc833ce66a76 | compute.Address | prj-c-restricted-net-hub-a8d5 | dns-forwarding-1533bc833ce66a76 | 2024-04-13T21:51:56Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-restricted-net-hub-a8d5 | [] | [] |   | us-west1 | {} | [] | {address:10.8.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-c-restricted-net-hub-a8d5/regions/us-central1/addresses/dns-forwarding-c9c8f39f133bf52b | compute.Address | prj-c-restricted-net-hub-a8d5 | dns-forwarding-c9c8f39f133bf52b | 2024-04-13T21:51:43Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-restricted-net-hub-a8d5 | [] | [] |   | us-central1 | {} | [] | {address:10.9.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-c-base-net-hub-5y8h/regions/us-west1/addresses/dns-forwarding-88c4e56d18b5134a | compute.Address | prj-c-base-net-hub-5y8h | dns-forwarding-88c4e56d18b5134a | 2024-04-13T21:51:40Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-base-net-hub-5y8h | [] | [] |   | us-west1 | {} | [] | {address:10.0.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-c-base-net-hub-5y8h/regions/us-central1/addresses/dns-forwarding-4cb255dc12cc4785 | compute.Address | prj-c-base-net-hub-5y8h | dns-forwarding-4cb255dc12cc4785 | 2024-04-13T21:51:31Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-base-net-hub-5y8h | [] | [] |   | us-central1 | {} | [] | {address:10.1.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-c-restricted-net-hub-a8d5/global/addresses/global-psconnect-ip | compute.Address | prj-c-restricted-net-hub-a8d5 | global-psconnect-ip | 2024-04-13T21:51:30Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-restricted-net-hub-a8d5 | [] | [] |   | global | {} | [] | {address:10.17.0.5} |   |   |   |  
//compute.googleapis.com/projects/prj-c-base-net-hub-5y8h/global/addresses/global-psconnect-ip | compute.Address | prj-c-base-net-hub-5y8h | global-psconnect-ip | 2024-04-13T21:51:16Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-base-net-hub-5y8h | [] | [] |   | global | {} | [] | {address:10.17.0.1} |   |   |   |  
//compute.googleapis.com/projects/prj-c-dns-hub-6f4b/regions/us-west1/addresses/dns-forwarding-848d66edb70296a6 | compute.Address | prj-c-dns-hub-6f4b | dns-forwarding-848d66edb70296a6 | 2024-04-13T21:50:39Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-dns-hub-6f4b | [] | [] |   | us-west1 | {} | [] | {address:172.16.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-c-dns-hub-6f4b/regions/us-central1/addresses/dns-forwarding-699b84eba78f848a | compute.Address | prj-c-dns-hub-6f4b | dns-forwarding-699b84eba78f848a | 2024-04-13T21:50:31Z | null | RESERVED | [folders/652472417643,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-c-dns-hub-6f4b | [] | [] |   | us-central1 | {} | [] | {address:172.16.0.130} |   |   |  
//compute.googleapis.com/projects/prj-b-cicd-82vv/regions/us-central1/addresses/dns-forwarding-74d21216b0f67cc2 | compute.Address | prj-b-cicd-82vv | dns-forwarding-74d21216b0f67cc2 | 2024-04-09T16:02:49Z | null | RESERVED | [folders/173484768969,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-b-cicd-82vv | [] | [] |   | us-central1 | {} | [] | {address:10.3.0.2} |   |   |   |  
//compute.googleapis.com/projects/prj-b-cicd-82vv/global/addresses/ga-b-cbpools-worker-pool-range | compute.Address | prj-b-cicd-82vv | ga-b-cbpools-worker-pool-range | 2024-04-09T16:02:35Z | null | RESERVED | [folders/173484768969,folders/736660879367] | organizations/1064386348915 | cloudresourcemanager.googleapis.com/Project | //cloudresourcemanager.googleapis.com/projects/prj-b-cicd-82vv | [] | [] |   | global | {} | [] | {address:192.168.0.0} |   |   |   |  



