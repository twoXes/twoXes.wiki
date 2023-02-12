 **Compliance Modernization** aka **Cloud-Native Compliance** aka **Policy Intelligence Tools**

 The goal of PaC is to prevent policy violations rather than just detect them. The entire future of computing is policy because the workload should run anywhere - but how can you defend it given this age of Advanced Persistent threats? 

 Where IaC is focused on the infrastructure that enables workloads to run anywhere, PaC is focused on the all the other layers that make it happen (such as security, compliance, data policy enforcement).

[Open Policy Agent](https://www.openpolicyagent.org/)
---

OPA has a set of APIs:
* **bundle service api** - searches for new version of policy and pulls/applies not
* **status service api** - determines current status of service including active policy version 
* **decision log service api** - logs for policy decisions. log batches sent to for Auditing 

Policy Decision Model 
![image](https://docs.aws.amazon.com/images/prescriptive-guidance/latest/saas-multitenant-api-access-authorization/images/opa.png)

There are many flexible ways to implement OPA including [Web Assembly](https://www.openpolicyagent.org/docs/latest/wasm/). This flexibility allows teams to have their own policy setups. 
![image](https://5401795.fs1.hubspotusercontent-na1.net/hubfs/5401795/Screen%20Shot%202022-01-26%20at%203.58.55%20PM.png?width=1200&name=Screen%20Shot%202022-01-26%20at%203.58.55%20PM.png)


```rego 
# Allow cylon leaders to view all cylon model numbers 
# Allow request if method is GET, the path is: 
# /model_number/cylon_id
# and user is one of the finalFive 

default allow = false 
allow = true {
    input.method = "GET"                    # this only works for GET, not Post...
    input.path = ["model_number", cylon_id] # cylon_id is a variable here so not quoted 
    final_five[input.user]

    final_five = {"Sam Anders", "Tory Foster", "Ellen Tigh", "Saul Tigh", "Galen Tyrol", "Six"}
    
}
```

Though their website claims all the many "policy based controls for cloud native environments" - the documentation is heavily focused on K8's - such as  [Open Policy Agent Gatekeeper](https://github.com/open-policy-agent/gatekeeper) via K8's custom resource definition(crd's).

Without PaC
---
![image](https://user-images.githubusercontent.com/64801585/214695776-1d0b09a4-3612-475a-8952-ce694764d370.png)

With PaC
---
![image](https://user-images.githubusercontent.com/64801585/214695926-ad1e56f9-6672-4595-b578-6491aef183b7.png)

Example with Open Policy Agent
---
![image](https://user-images.githubusercontent.com/64801585/214696202-14eb3776-7432-4692-9d2c-40c818755c13.png)



---

GCP
---

[Resource Manager](https://cloud.google.com/resource-manager)
 
 CIS GCP Policy
---

- [Hashicorp GCP Sentinal CIS Networking Policies](https://github.com/hashicorp/policy-library-gcp-networking-terraform)
- [Hashicorp GCP Sentinal CIS Compute Policies](https://github.com/hashicorp/policy-library-gcp-compute-terraform)
- [Hashicorp GCP Sentinal CIS Storage Policies](https://github.com/hashicorp/policy-library-gcp-storage-terraform)
- [Hashicorp GCP Seintianl CIS Databases Policies](https://github.com/hashicorp/policy-library-gcp-databases-terraform)

IAM
---

| Recommendation | Policy | 
|     ---        |   ---  | 
| Only corporate emails have access to GCP | [Domain Restricited Identities](https://cloud.google.com/resource-manager/docs/organization-policy/restricting-domains) | 
| MFA Everywhere | [2 Step Verification](https://support.google.com/accounts/answer/185839?hl=en&ref_topic=71891950) |
| Security Key Enforcement is enabled for all admin accounts | |
| there are only GCP-managed service account keys for each service account | | 
|  Service Account has no Admin privileges | | 
| IAM users are not assigned the Service Account User or Service Account Token Creator roles at project level | |
| user-managed/external keys for service accounts are rotated every 90 days or less | | 
|  Separation of duties is enforced while assigning service account related roles to users ||
|  Cloud KMS cryptokeys are not anonymously or publicly accessible ||
|  encryption keys are rotated within a period of 90 days ||
|  Separation of duties is enforced while assigning KMS related roles to user || 
|  keys are not created for a project | |
|  keys are restricted to use by only specified Hosts and Apps | |
|  keys are restricted to only APIs that application needs access | |
|  keys are rotated every 90 days | |

Logging & Monitoring
---

| Recommendation | Policy | 
|     ---        |   ---  | 
|  Cloud Audit Logging is configured properly across all services and all users from a project | |
|  sinks are configured for all log entries | |
|  retention policies on log buckets are configured using Bucket Lock | |
|  log metric filter and alerts exist for project ownership assignments/changes | |
| log metric filter and alerts exist for Audit Configuration changes | | 
|  log metric filter and alerts exist for Custom Role changes  | |
|  log metric filter and alerts exist for VPC Network Firewall rule changes  | |
| log metric filter and alerts exist for VPC network route change | | 
| log metric filter and alerts exist for VPC network changes | | 
| log metric filter and alerts exist for Cloud Storage IAM permission changes | |
| log metric filter and alerts exist for SQL instance configuration changes | | 
| Cloud DNS logging is enabled for all VPC networks  | |

Networking
---

| Recommendation | Policy | 
|     ---        |   ---  | 
|  default network does not exist in a project | |
| legacy networks do not exist for a project | |
|  DNSSEC is enabled for Cloud DNS | | 
| RSASHA1 is not used for the key-signing key in Cloud DNS DNSSEC | |
| RSASHA1 is not used for the zone-signing key in Cloud DNS DNSSEC  | |
| SSH access is restricted from the internet | |
| DP access is restricted from the Internet | |
| VPC Flow Logs is enabled for every subnet in a VPC Network | |
| HTTPS or SSL proxy load balancers permit SSL policies with weak cipher suites | | 
| Firewall Rules for instances behind Identity Aware Proxy (IAP) only allow the traffic from Google Cloud Loadbalancer (GCLB) Health Check and Proxy Addresses | |

Virtual Machines
---

| Recommendation | Policy | 
|     ---        |   ---  | 
| instances are not configured to use the default service account | |
| instances are not configured to use the default service account with full access to all Cloud APIs | | 
| "Block Project-wide SSH keys" is enabled for VM instances | | 
| oslogin is enabled for a Project | |
| 'Enable connecting to serial ports' is not enabled for VM Instance | |
| IP forwarding is not enabled on Instances | |
| VM disks for critical VMs are encrypted with Customer-Supplied Encryption Keys (CSEK)  | |
| Compute instances are launched with Shielded VM enabled | |
| Compute instances do not have public IP addresses | | 
| App Engine applications enforce HTTPS connections | | 
| Compute instances have Confidential Computing enabled  | |

Terraform
---

 ![image](https://developer.hashicorp.com/_next/image?url=https%3A%2F%2Fcontent.hashicorp.com%2Fapi%2Fassets%3Fproduct%3Dterraform%26version%3Drefs%252Fheads%252Fv1.3%26asset%3Dwebsite%252Fimg%252Fdocs%252Fintro-terraform-workflow.png%26width%3D2038%26height%3D1773&w=3840&q=75)

Terraform can guarantee a one-to-one mapping when it creates objects and records their identities in the state.

By default, Terraform stores state locally in a file named terraform.tfstate. When working with Terraform in a team, use of a local file makes Terraform usage complicated because each user must make sure they always have the latest state data before running Terraform and make sure that nobody else runs Terraform at the same time.

With **[remote state](https://developer.hashicorp.com/terraform/language/state/remote)**, Terraform writes the state data to a remote data store, which can then be shared between all members of a team.

Remote state is implemented by a [backend](https://developer.hashicorp.com/terraform/language/settings/backends/configuration)

A terraform module is a collection of config files in a dedicated directory. Modules are both .tf files stacked together and a way of extending Terraform configs with existing parts of reusable code. 

A typical module has 
* main.tf
* outputs.tf 
* variables.tf 


[Terraform Google Org Policy](https://github.com/terraform-google-modules/terraform-google-org-policy) allows for org policies to be set at root level and then disabled on projects + folders in code. 

Links
---

- [Terraform CDK](https://github.com/hashicorp/terraform-cdk)
- [Pulumi](https://www.pulumi.com/) | [code](https://github.com/pulumi/pulumi)
