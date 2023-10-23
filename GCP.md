# VPC 

Network virtualization requires supporting isolated virtual networks for individual customers with the illusion that VMs in the virtual network are running on their own private IP network.

Virtual version of a physical network implemented in Google by using [Andromeda](https://www.usenix.org/system/files/conference/nsdi18/nsdi18-dalton.pdf). Andromeda is: 


Andromeda Control Plane -  a global hierarchy coupled with the overall Cloud cluster management layer
  * The Andromeda control plane maintains information about where every VM in the network currently runs,and all higher-level product and infrastructure state such as firewalls, load balancers, and routing policy. 
  * The control plane installs selected subsets of this state in individual servers through a hierarchy of controllers.
  * A cluster is a collection of colocated machines with uniform network connectivity that share the same hardware failure domain.
    * For isolation, we run separate control stacks in every cluster.

The control plane is 3 layers:
* Cluster Management Layer - provisions networking, storage and compute resources for users
* Fabric Management Layer - high level API for the CM layer to configure virtual networks 
* Switch Layer - software switches for encapsulation, firewalls, load balancers. Each VM host has a virtual switch that is based on [Open vSwitch](https://www.openvswitch.org/)


Andromeda Data Plane - a set of flexible user-space packet processing paths  
  * The VM host **Fast Path** is the first path in the dataplane hierarchy and targets raw performance over flexibility
    * High performance, latency-critical flows are processed end to end on the Fast Path.
  *  Andromeda forwards other flows from the Fast Path to **Hoverboards or Coprocessors** for additional processing. 
     * On-host software Coprocessors running in per-VM floating threads perform per-packet work that is
CPU-intensive or without strict latency targets. 
     * Coprocessors decouple feature growth from Fast Path performance, providing isolation, ease of programming, and scalability
  * Andromeda sends packets that do not match a flow rule on the VM host to Hoverboards, dedicated gateways that perform virtual network routing. 

![andromeda stack](https://github.com/twoXes/twoXes/blob/main/img/andromeda_stack.jpeg)

# Load Balancer 

GCP Front End is:
* Cloud Load Balancer 
* Cloud CDN 
* Google Cloud Armor 

Load Balancer
---

![Global Load Balancer](https://github.com/twoXes/twoXes/blob/main/img/globalLB.png)

GCP traffic begins with [Maglev](https://cloud.google.com/blog/products/networking/google-cloud-networking-in-depth-cloud-load-balancing-deconstructed). The Maglev [paper](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/44824.pdf) describes a software based network load balancer running on linux servers distributing packets evenly via [Equal Cost Multi-path algorithm](https://avinetworks.com/glossary/equal-cost-multi-path-routing-ecmp/).

* Maglev is a userspace application running on commodity Linux servers. 
* Since the Linux kernel network stack is rather computationally expensive, Maglev bypasses the kernel entirely for packet processing. 
* To reduce the number of expensive boundary-crossing operations, packets are proccessed in batches whenever possible.
* Packet threads do not share any data with each other 
* Packet threads are pinned to a dedicated CPU core to ensure performance. 
* When Maglev is started, it pre-allocates a packet pool that is shared between the NIC and the forwarder.
* Maglev uses an altered version of consistent hashing (rendevous hashing) with consistent hashing consisting of generating a large lookup table with each backend taking a number of entires in the table. 
  * in consistent hashing each backend will receive an almost equal number of connections 
  * in consistent hashing when the set of backends changes, a connection will likely be sent to the same backend as before. 
  * Maglev hashing adds to this by assigning a preference list of all the lookup table positions to each backend. All backends take turns filling their most-preferred table positions that are still empty until the lookup table is entirely filled in. 

For Googles giant workload software loadbalancers allow for a *"scale-out model"* which improves availability and reliability and: 
* capacity of the load balancer can be improved by increasing the number of machines in the system
* ECMP forwarding traffic evenly across all machines 

![maglev image](https://github.com/twoXes/twoXes/blob/main/img/maglevs.png)

How Maglev Works  
--- 

![maglev internal](https://github.com/twoXes/twoXes/blob/main/img/maglevInternal.png)

* Every google service has a virtual ip address, served by multiple service endpoints behind Maglev. 
* Maglev associates each VIP with a set of service endpoints and announces it to the router over BGP
* Aggregations of the VIP networks are announced to the Internet to make them globally accessible.
* Maglev handles both IPv4 and IPv6 traffic      
* When a user tries to access a Google service served on www.google.com, her browser first issues a DNS query, which gets a response (possibly cached) from one of
Google’s authoritative DNS servers.
* The DNS server assigns the user to a nearby frontend location taking into account both her geolocation and the current load at each location, and returns a VIP belonging to the selected location in response
* The browser will then try to establish a new connection with the VIP.
* When the router receives a VIP packet, it forwards the packet to one of the Maglev machines in the cluster through ECMP, since all Maglev machines announce
the VIP with the same cost
* When the Maglev machine receives the packet, it selects an endpoint from the set of service endpoints associated with the VIP, and encapsulates the packet using Generic Routing Encapsulation(GRE) with the outer IP header destined to the endpoint.
* When the packet arrives at the selected service endpoint, it is decapsulated and consumed.
* The response, when ready, is put into an IP packet with the source address being the VIP and the destination address being the IP of the users
* Direct Server Return (DSR) send responses directly to the router so that Maglev does not need to handle returning packets, which are typically larger in size.

The forwarder is a critical component of Maglev, as it needs to handle a huge number of packets quickly and reliably.
The Maglev forwarder needs to process packets as fast as possible in order to cost-effectively scale the serving capacity to the demands of Google’s traffic...it forward packets at line rate – typically 10Gbps in Google’s clusters today. This translates to 813Kpps (packets per second) for 1500-byte IP packets.
  * The forwarder receives packets from the NIC (Network Interface Card), rewrites them with proper GRE/IP headers and then sends them back to the NIC. The Linux kernel is not involved in this process
  * Packets received by the NIC are first processed by the steering module of the forwarder, which calculates the 5-tuple hash (based on source ip, destination IP, source port, destination port, and protocol) of the packets and assigns them to different receiving queues depending on the hash value. 
  * Each receiving queue is attached to a packet rewriter thread. The packet thread first tries to match each packet to a configured VIP
  * Then it recomputes the 5-tuple hash of the packet and looks up the hash value in the connection tracking table
  * The connection table stores backend selection results for recent connections. If a match is found and the selected backend is still healthy, the result is simply reused. Otherwise the thread consults the consistent hashing module and selects a new backend for the packet; it also adds an entry to the connection
table for future packets with the same 5-tuple.
      * Maglev’s connection tracking table uses a fixed-size hash table mapping 5-tuple hash values of packets to backends. If the hash value of a packet does not exist in the table, Maglev will assign a backend to the packet and store the assignment in the table. Otherwise Maglev will simply reuse the previously assigned backend. This guarantees that packets belonging to the same connection are always sent to the same backend, as long as the backend is still able to serve them.
  * A packet is dropped if no backend is available.
  * The forwarder maintains one connection table per packet thread to avoid access contention. 
  * After a backend is selected, the packet thread encapsulates the packet with proper GRE/IP headers and sends it to the attached transmission queue.
  * The muxing module then polls all transmission queues and passes the packets to the NIC.
img

![maglev sre 01](https://github.com/twoXes/twoXes/blob/main/img/maglevSRE01.png)

![maglev sre 02](https://github.com/twoXes/twoXes/blob/main/img/maglevSRE02.png)

* Non classic load balancer uses Envoy proxy to add traffic management capabilities, much more advanced. It is transparent to the user, so it is not on their cluster, it is at the cloud load balancer layer. Classic Load Balancer does not use Envoy.


Network Endpoint Groups
---

A group of Ip address and port pairs for containers. 

NEGs enable you to directly specify a container endpoint as opposed to first directing traffic to the node on which it resides and then redirecting to the container using kube-proxy.

As a result, you can deliver lower latency, greater throughput and higher fidelity health checks for your services using NEGs.

Going from instance based load balancing to "service based load balancing."

## Cloud Armor

Cloud Armor has Security Policies that protect your application by providing Layer 7 filtering and by scrubbing incoming requests for common web attacks or other Layer 7 attributes to potentially block traffic before it reaches your load-balanced backend services. 

Each security policy is made up of a set of rules that filter traffic based on conditions such as an incoming request's IP address, IP range, region code, or request headers.

Google Cloud Armor security policies enable you to allow, deny, rate-limit, or redirect requests to your backend services at the Google Cloud edge, as close as possible to the source of incoming traffic. This prevents unwelcome traffic from consuming resources or entering your Virtual Private Cloud (VPC) networks.

* In Premium Tier, user traffic directed to an external load balancer enters the PoP closest to the user. It is then load balanced over Google's global network to the closest backend that has sufficient capacity available. 
* In Standard Tier, user traffic enters Google's network through peering, ISP, or transit networks in the region where you have deployed your Google Cloud resources.

### Security Policy Rules 

A Google Cloud Armor **security policy rule** consists of a match condition and an action to take when that condition is met. Conditions can be as simple as whether the incoming traffic's source IP address matches a specific IP address or CIDR range (also known as IP address allowlist and denylist rules). When an incoming request matches a condition in a security policy rule, Google Cloud Armor allows, denies, or redirects the request, based on whether the rule is an allow rule, a deny rule, or a redirect rule. 

Types of Rules: 
* IP Address Allow/Deny Rules 
* Source Geography Rules - allow/deny requests from geographical areas by country code 
* PreConfigured WAF rules - based on [OWASP modsecurity core rule set (CRS)](https://github.com/coreruleset/coreruleset/). The CRS Protects against:
  * SQL Injection (SQLi)
  * Cross Site Scripting (XSS)
  * Local File Inclusion (LFI)
  * Remote File Inclusion (RFI)
  * PHP Code Injection
  * Java Code Injection	HTTPoxy
  * Shellshock
  * Unix/Windows Shell Injection
  * Session Fixation
  * Scripting/Scanner/Bot Detection
  * Metadata/Error Leakages
* Bot Management Rules - recaptcha + 
* Preconfigured rules for named IP address lists

# Cloud Armor Logging 

Google Cloud Armor [logs](https://cloud.google.com/armor/docs/request-logging#verbose-logging) are part of the Cloud Load Balancing logs.

Cloud Armor log generation is subject to the log sampling rate configured for your load balancer. If you reduce the sampling rate for your load balancer, your Google Cloud Armor requests logs are sampled at that reduced rate.

Using logging, you can view every request evaluated by a Google Cloud Armor security policy and the outcome or action taken.

Google Cloud Armor per-request logs for: 
* security policy name 
* match rule priority
* associated actions 
are logged as part of logging for external Application Load Balancers and external proxy Network Load Balancers.

Logging for new backend services is disabled by default, so you must enable logging to record complete logging information for Google Cloud Armor.

### Cloud Armor Notes 

* When you use Google Cloud Armor to protect a hybrid deployment or a multicloud architecture, the backends must be internet NEGs.
* Cloud Armor and Istio Security do very different things. WAF protects unknown traffic, external traffic attacks, and vulnerabilties. You need WAF (Clour Armor) at the edge and Istio for your internal traffic. 
* Create Cloud Armor policies in terraform - attach the security policy to the K8s BackendConfig. 
* Edge policies are specific to putting things in a cache at the edge (pop?) that lives in front of the GFE and responds to client requests. 
* You can associate a Google Cloud Armor security policy with one or more backend services. A backend service can have only one security policy associated with it, but your backend services do not all need to be associated with the same security policy. Security policies can be one-to-many for backend services. 
* If a Google Cloud Armor security policy is associated with any backend service, it can't be deleted. A backend service can be deleted regardless of whether it has an associated security policy.
* Rule evaluation order is determined by rule priority, from the lowest number to the highest number. 
* Each Google Cloud Armor security policy has a field fingerprint. The fingerprint is a hash of the contents stored in the policy. when you update a security policy, you must specify the current fingerprint, which you get when you export or describe the policy. The fingerprint protects you from overriding another user's update. If the fingerprint that you provide is out of date, it means that the security policy was updated since you last retrieved the fingerprint. 
* Cloud Armor [Standard vs Managed Protection Plus](https://cloud.google.com/armor/docs/managed-protection-overview)
* Cloud Armor [Pricing](https://cloud.google.com/armor/pricing)

# GCP Logging Overall

General Log Types:
* Audit Logs 
* Cluster Level logs
* Node Logs
* Container Logs 

[Log Retention Period](cloud.google.com/logging/quotas)

|Log bucket |  Default retention period | Custom retention | 
|   ---     |     ---                   | ---              | 
| _Required |          400 days         | Not configurable |
| _Default  |          30 days          |  Configurable    |
| User-defined |       30 days          |  Configurable    | 

Audit Logs:
* _Required:
  * Admin Activity
  * System Event
* _Default (not turned on by default):
  * Data Access 
  * Policy Denied 

Cluster Logs in GCP: 
* log_id("events") = same as kubectl output 

Node logs in GCP:
* resource.type = "K8s_node"

Container Logs in GCP:  
* resource.type = "K8s_container"
* log_id("stdout")
* log_id("stderr")

Other Important Log Fields:
* resource.labels.namespace_name=
* resource.labels.cluster_name=
* resource.labels.project_id=


# GCP SLA

| Product | Uptime | 
|   ---   |  ---   | 
| GKE Zonal Cluster (control plane)     | 99.5%  | 
| GKE Regional Cluster (control plane)  | 99.95% |
| GKE Autopilot Cluster (control plane)	| 99.95% |
| GKE Autopilot Pods in Multiple Zones	| 99.9%  | 
| GCP Cloud Armor                       | [99.99%](https://cloud.google.com/armor/sla) |
| GCP Operations (logging/monitoring api & alertig) | [99.95](https://cloud.google.com/operations/sla) |  

# SRE

> The number one source of outages is change: pushing new features, applying security patches, deploying new hardware, and scaling up to meet customer demand will impact that 100% target. Sooner or later, your service will stagnate and your customers will go elsewhere, which is not great for anyone’s bottom line.

g bucket    Default retention period    Custom retention
_Required   400 days    Not configurable
_Default    30 days Configurable
User-defined    30 days Configurable
* SLOs - binding target for a collection of SLIs  
  * SLOs are upper and lower bounds, if you are always hitting the upper bound your probably focused to much on reliability and not enougn on integrating new features. 
  * SLI - service level indicator
  * While many numbers can function as an SLI, we generally recommend treating the SLI as the ratio of two numbers: the number of good events divided by the total number of events.
  * examples: request latency, batch throughput, failures per request 
  * example: Number of successful HTTP requests / total HTTP requests (success rate)
  * example: Number of gRPC calls that completed successfully in < 100 ms / total gRPC procurement-requests

* Monitoring
* Alerting 
* Toil Reduction 
* Simplicity 

SLA is the agreement about what happens if you dont meet your SLO's. SLIs drive SLOs. 

Golden Signals 
* Latency 
* Errors   
* Traffic 
* Saturation 



## Monitoring 


### Logs 

Sinks 
---

* Sinks control how Cloud Logging routes logs. The sink routes the log entry according to the sinks contained by that resource
* Why Sinks?   
  * To store logs that are unlikely to be read but that must be retained for compliance purposes.
  * To organize your logs in buckets in a format that is useful to you.
  * To use big-data analysis tools on your logs.
  * To stream your logs to other applications, other repositories, or third parties.
* Sinks belong to a given Google Cloud resource: Google Cloud projects, billing accounts, folders, and organizations.
* You can use combinations of sinks to route logs to multiple destinations.
* Cloud Logging provides two predefined sinks: Required + Default
  * All logs that are generated in a resource are automatically processed through these two sinks
* The routing behavior for each sink is controlled by configuring the inclusion filter and exclusion filters 
* You usually create sinks at the Google Cloud project levelif
* If you want to combine and route logs from the resources contained by a Google Cloud organization or folder, you can create aggregated sinks.
* Aggregated sinks combine/route log entries from resources contained by an organization or folder
  * Because neither Google Cloud projects nor billing accounts contain child resources, you can't create aggregated sinks for those.
  * To avoid routing too many log entries and to limit destination charges, configure your aggregated sink filter carefully
* The Log Router stores the logs temporarily.

GKE has Cloud Operations for GKE pre-installed. 

Cloud Debugger 
* captures application state at a specific line locationn
* capture local variables 
* captures call stack 

Cloud Trace  
* distributed tracing system
* collects latency data from apps 

[Terraform Log Export Module](https://registry.terraform.io/modules/terraform-google-modules/log-export/google/latest) -  create log exports at the project, folder, organization, or billing account level. Involves: 
* the aggregated export
* a service account (logsink writer)
* a destination - cloud storage bucket, bigQuery dataset 



# Security

Much of life on GCP begins with the Security Foundations [Blueprint](https://cloud.google.com/architecture/security-foundations) which comes with an example organizational [foundation](https://cloud.google.com/architecture/security-foundations/using-example-terraform).

Buried within 1000s of github repos is the important [Cloud Foundation Fabric](https://github.com/GoogleCloudPlatform/cloud-foundation-fabric) which are further expounded terraform scripts for creating a secure cloud foundation. This includes [Terraform BluePrints](https://cloud.google.com/docs/terraform/blueprints/terraform-blueprints) and further [Terraform Example Foundations](https://github.com/terraform-google-modules/terraform-example-foundation). There are only 3000 sometimes conflicting ways to do things so there is no way to be confused for instance by the [terraform docs samples](https://github.com/terraform-google-modules/terraform-docs-samples). This is often checked against [google policies](https://github.com/GoogleCloudPlatform/policy-library) | [examples](https://github.com/GoogleCloudPlatform/policy-library/tree/master/samples)

After clawing your way through the mountains of foundation documentation you finally arrive at the [Resource Manager Api](https://cloud.google.com/resource-manager/reference/rest/) which is different than the [Organizational Policy Api](https://cloud.google.com/resource-manager/docs/reference/orgpolicy/rest).

Google eventually donated [Knative](https://knative.dev/docs/) to the community perhaps because they use it to power their [GDC Virtual](https://cloud.google.com/blog/topics/anthos/anthos-on-prem-and-bare-metal-are-now-gdc-virtual) (formerly Anthos-On-Prem) offering? 

IAM (who do you think you are?)
---

In IAM, you don't directly grant permissions. Instead, you grant roles, which contain one or more permissions.

You cannot define custom roles at the folder level. If you need to use a custom role within a folder, define the custom role at the organization level.

![image](https://user-images.githubusercontent.com/64801585/219259229-62144f3e-c56f-459d-91dd-37ed605b0955.png)


![image](https://user-images.githubusercontent.com/64801585/219258989-eb64ba6f-0822-4224-83f5-ba82ea6f6623.png)


## GKE 

* **Standard Mode** - don't scale down to zero because sometimes system pods do not recover. The only way to shutdown completely is to kill the cluster. If not killing the cluster - the control plane remains alive (with a cost of the control plane still being up). A standard cluster is not meant to scale down to zero as a result. 
* **AutoPilot** - can scale down to zero with no costs.

## Secrets 

[Container Storage Interface](https://github.com/container-storage-interface/spec/blob/master/spec.md) is a container orchestration agnostic standard form
  * provisioning and deprovisioning volumes
  * attaching/detaching volumes from a node
  * mounting/unmounting volume from a node  
  * more 

* [Secret Store CSI Driver](https://github.com/kubernetes-sigs/secrets-store-csi-driver) - allows Kubernetes to mount multiple secrets, keys, and certs stored in enterprise-grade external secrets stores into their pods as a volume. Once the Volume is attached, the data is mounted into the container file system. 
  * `secrets-store.csi.k8s.io`
  * Similar to Kubernetes secrets, on pod start and restart, the Secrets Store CSI driver communicates with the provider using gRPC to retrieve the secret content from the external Secrets Store specified in the SecretProviderClass custom resource. 
  * Then the volume is mounted in the pod as tmpfs and the secret contents are written to the volume.
  * The Secrets Store CSI Driver is a [daemonset](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) that facilitates communication with every instance of Kubelet.
On pod delete, the corresponding volume is cleaned up and deleted.
* [Google Secret Manager Provider for Secret Store CSI Driver] - will become an officially supported product for GKE when merged into AutoPilot. 

This should all be automated at cluster creation via Terraform and Helm to create the resources. 

**Service Account Impersonation** - 

---

GCP [Organizational Policy Service](https://cloud.google.com/resource-manager/docs/organization-policy/overview)
---
[Understanding Hierarchal Evaluation](https://cloud.google.com/resource-manager/docs/organization-policy/understanding-hierarchy)

![image](https://user-images.githubusercontent.com/64801585/214754457-62a01d53-8fcd-414f-ae88-eed61fef8179.png)

- When an organization policy is set on a resource hierarchy node, all descendants of that node inherit the organization policy by default.
- You can set custom organization policy on child nodes, which will overwrite or merge with the inherited policy based on the rules of hierarchy evaluation.
- Deny values always take precedence during policy reconciliation.
---

Default GCP Policies (2023) 
---

| Policy | Default | Sane Setting| External Recco | 
| ---   |  ---     | ---         | ---            |
| Skip Default Network Creation | Not Enforced | Enforced | [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/disable-default-network-creation.html) |
| Shielded VM's | Not Enforced | Varies | | 
| Shared Reservations Owner Projects | Deny All | Allow by list | | 
| Sets the internal DNS setting for new projects to Zonal DNS Only | Not Enforced | | |
| Retention policy duration in seconds | Any Duration | | | 
| Restrict which services may create resources without CMEK | Allow All | | | 
| Restrict which projects may supply KMS CryptoKeys for CMEK | Allow All |||
| Restrict which KMS CryptoKey types may be created | ALlow All | ||
| Restrict VPN Peer IPs | Allow All | Allow w/ custom rule | [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/restrict-vpn-peer-ips.html#:~:text=By%20default%2C%20any%20IP%20address,meet%20security%20and%20compliance%20requirements.) |
| Restrict VPC peering usage | Allow All | Allow w/custom rule |[TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/restrict-vpc-peering-usage.html#:~:text=With%20%22Restrict%20VPC%20Peering%20Usage,and%20comply%20with%20internal%20regulations.)|
| Restrict VM IP Forwarding | Allow All | Allow w/custom rule | [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/enable-ip-forwarding-restriction-policy.html)|
| Restrict Shared VPC Subnetworks | Allow All | Allow w/custom rule |  [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/restrict-shared-vps-subnetworks.html) | 
| Restrict shared VPC project lien removal | Not Enforced | | | 
| Restrict Shared VPC Host Projects | Allow All | | |
| Restrict Shared VPC Backend Services | Allow All | | | 
| Restrict Resource Service Usage | Allow All | | |
| Restrict removal of Cross Project Service Account liens  | Not Enforced | | | 
| Restrict Public IP access on Cloud SQL instances | Not Enforced | | |
| Restrict Protocol Forwarding Based on type of IP Address | Allow All | | |
| Restrict Partner Interconnect usage | Deny All | | |
| Restrict Non-Confidential Computing | Allow All | | | 
| Restrict non-compliant workloads for Cloud SQL instances | Not Enforced | | |
| Restrict Load Balancer Creation Based on Load Balancer Types | Allow All | | |
| Restrict Dedicated Interconnect usage | Allow All | | |
| Restrict Cloud NAT usage | Allow All | | |
| Restrict Authorized Networks on Cloud SQL instances | Allow All | Allow w/ custom rule | |
| Restrict access on marketplace services | Deny All | Deny All | |
| Require VPC Connector (Cloud Functions) | Not Enforced | | | 
| Require predefined policies for VPC flow logs | Allow All | | | 
| Require OS Login  | Not Enforced | | |
| Require Firestore Service Agent for import/export | Not Enforced | | |
| Require Enabled Services Allow List for Cross-Organization Move | Denied All | Denied All | |
| GCP Resource Location Restriction | Allow All | Allow w/custom rule | |
| GCP Detailed Audit Logging Mode | Not Enforced | Varies by compliance requirement | |
| Enforce uniform bucket-level access | Not Enforced | Enforce | [Aqua](https://aquasecurity.github.io/tfsec/v1.6.2/checks/google/storage/enable-ubla/) |
| Enforce Public Access Prevention | Not Enforced | Enforced (if fits use case)  | |
| Enforce FIPS-compliant machine types | Not Enforced | Choice | | 
| Enable settings required for compliance memory protection workloads | Not Enforced | | |
| Domain restricted sharing | Allow All | Restrict to your domain | [IoActive](https://ioactive.com/the-risk-of-cross-domain-sharing-with-google-cloud-iam-policies/) |
| Domain restricted contacts | Allow All | Choice | |
| Disable Workload Identity Cluster Creation | Not Enforced | Enforce if fits use case | [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/disable-workload-identity-cluster-creation.html) | 
| Disable VPC Internal IPv6 usage | Not Enforced  | | | 
| Disable VPC External IPv6 usage | Not Enforced | | | 
| Disable VM serial port logging to Stackdriver | Not Enforced | | |
| Disable VM serial port access | Not Enforced | Enforced | [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/disable-serial-port-access-support.html) |  
| Disable VM nested virtualization | Not Enforced | Choice | | 
| Disable SSH in browser | Not Enforced | Choice | | 
| Disable Source Code Download | Not Enforced | | |
| Disable Service Account Key Upload | Not Enforced | Enforced | [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/disable-service-account-key-upload.html) |
| Disable service account key creation | Not Enforced | Enforced | [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/disable-service-account-key-creation.html) | 
| Disable service account creation | Not Enforced | Choice | [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/prevent-service-account-creation.html) | 
| Disable Public Marketplace | Not Enforced | Enforce (unless needed) | | 
| Disable Project Security Contacts | Not Enforced | Enforce (if you have folder + > security team) | | 
| Disable Private Service Connect for Consumers | Allow All | | |
| Disable Internet Network Endpoint Groups | Not Enforced | | | 
| Disable Instance Data Access APIs | Not Enforced | | |
| Disable Hybrid Cloud IPv6 usage | Not Enforced | | |
| Disable Guest Attributes of Compute Engine metadata | Not Enforced | Enforce | [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/disable-using-guest-attributes.html) | 
| Disable Global Load Balancing | Not Enforced | | | 
| Disable Global Access to VM Serial Ports | Not Enforced | | |
| Disable Enabling Identity-Aware Proxy (IAP) on regional resources | Not Enforced | | | 
| Disable Enabling Identity-Aware Proxy (IAP) on global resources | Not Enforced | | | 
| Disable diagnostic and administrative access pathways in Cloud SQL to meet compliance requirements | Not Enforced | | |
| Disable diagnostic administrative access pathways in GKE | Not Enforced | | | 
| Disable Creation of global self-managed SSL Certificates | Not Enforced | | |
| Disable Creation of Cloud Armor Security Policies | Not Enforced | | | 
| Disable Cloud Logging for Cloud Healthcare API | Not Enforced | Enforce (unless relevant) | | 
| Disable Cloud Deploy service labels | Not Enforced | | | 
| Disable BigQuery Omni for Cloud Azure | Not Enforced | Enforce unless service used | | 
| Disable BigQuery Omni for Cloud AWS | Not Enforced | Enforce unless service used | | 
| Disable Automatic IAM Grants for Default Service Accounts | Not Enforced | ||
| Disable Audit Logging exemption | Not Enforced   | | | 
| Disable All IPv6 usage | Not Enforced | | |
| Define trusted image projects | Not Enforced | | | 
| Define allowed external IPs for VM instances | Allow All | | | 
| Datastream - Block Public Connectivity Methods | Not Enforced | | | 
| Compute Storage resource use restrictions (Compute Engine disks, images, and snapshots) | Allow All | | |
| Cloud Storage - restrict authentication types | Allow All | | | 
| Allowed Worker Pools (Cloud Build) | Allow All | | |
| Allowed VPC Service Controls mode for Anthos Service Mesh Managed Control Planes | Allow All | | |
| Allowed VPC egress settings (Cloud Run) | Allow All | | | 
| Allowed VPC Connector egress settings (Cloud Functions) | Allow All | | |
| Allowed target types for jobs | Allow All | | | 
| Allowed Sources for Importing Resources | Deny All | Deny All | | 
| Allowed Integrations (Cloud Build) | Allow All | | |
| Allowed ingress settings (Cloud Run) | Allow All | | |
| Allowed ingress settings (Cloud Functions) | Allow All | | |
| Allowed external Identity Providers for workloads in Cloud IAM | Allow All | | | 
| Allowed Destinations for Exporting Resources | Deny All | Deny All | |
| Allowed Binary Authorization Policies (Cloud Run) | Allow All | | | 
| Allowed AWS accounts that can be configured for workload identity federation in Cloud IAM | Allow All | Deny All unless used | |
| Allow extending lifetime of OAuth 2.0 access tokens to up to 12 hours | Deny All | Deny All | |  

-  **Skip default network creation** - skips creation of default network during GCP resource creation
    * The default VPC comes with a predefined network configuration that automatically generates a set of over-permissive, insecure firewall rules, that are not included in the audit logging.
    * A default VPC might be suitable for getting started quickly with your GCP project, however, when you deploy complex, production applications that use multi-tier architectures, you may need to keep parts of your network private or to customize the network model yourself, therefore it is **strongly recommended to enforce using non-default VPC networks**.
- **[Shielded VMs](https://cloud.google.com/compute/shielded-vm/docs/shielded-vm)** - requires that all new Compute Engine VM instances use Shielded disk images with Secure Boot, vTPM, and Integrity Monitoring options enabled. Secure Boot can be disabled after creation, if desired. 
    * Shielded VM instances run firmware which is signed and verified using Google's Certificate Authority, ensuring that the instance's firmware is unmodified and establishing the [root of trust](https://uefi.org/sites/default/files/resources/UEFI%20RoT%20white%20paper_Final%208%208%2016%20%28003%29.pdf) for Secure Boot.
    * We recommend you launch Compute instances with Shielded VM enabled to defend against advanced threats, and ensure that the boot loader and firmware on your VMs are signed and untampered. Shielded VM instances run firmware signed and verified using Google's Certificate Authority, ensuring the instance's firmware is unmodified and the root of trust for Secure Boot is established. [source](https://docs.bridgecrew.io/docs/bc_gcp_general_y)
- **[Shared Reservations](https://cloud.google.com/compute/docs/instances/reservations-shared) Owner Projects** - A [shared reservation](https://cloud.google.com/compute/docs/instances/reservations-overview) is similar to a local reservation, except that instead of being consumable by only owner projects, they can be consumed by other Compute Engine projects in the resource hierarchy. 
    * This list constraint defines the set of projects that are allowed to create and own shared reservations in the org
    * A shared reservation can be used by the project that created the reservation (owner project) and by the projects the reservation is shared with (consumer projects). 
    * By using shared reservations, you can improve the utilization of your reservations and reduce the number of reservations that you need to create and manage.
    * With reservations, 95% of VMs start in less than 120 seconds.
    * Regardless of how much you use your reserved resources, the reservation prevents anyone else from using your reserved resources.
    * Because a reservation occupies resources as much as unreserved running VMs, reserved resources are charged at the same on-demand rates as running VMs, including any applicable discounts.
- **Sets the internal DNS setting for new projects to [Zonal DNS](https://cloud.google.com/compute/docs/internal-dns#instance-fully-qualified-domain-names) Only** 
    *  VPC networks on GCP have an internal DNS service that lets VM instances in the same network access each other by using internal DNS names. Internal A records for VMs are created in a DNS zone...As you manage your VMs, Google Cloud automatically creates, updates, and removes these DNS records. The internal DNS name of a VM only resolves to its primary internal IP address. Internal DNS names cannot be used to connect to the external IP addresses of a VM. 
    * Google strongly recommends using zonal DNS because it offers higher reliability guarantees by isolating failures in the DNS registration to individual zones
    * VM names must be unique within each zone. But with zonal DNS you can reuse VM names across zones. For example, you can have several VMs named instance-1 as long as the VMs are in different zones.
    * Zonal DNS is default for all organizations/standalone projects enabling Compute Engine API after September 06, 2018.
    * Global DNS (default before 2018) VM names had be unique across the project with VM names not be reused within the project.
    * By default, this constraint is set to `False` and newly created projects will be using the default DNS type.
    * Example: 
       * VM_NAME: the name of the VM. For zonal DNS, this value must be unique within the zone but can be repeated across zones. For global DNS, the VM name must be unique across the project.
       * ZONE: the zone where your instance is located.
       * PROJECT_ID: the project to which the VM belongs.
- **[Retention policy duration](https://cloud.google.com/storage/docs/bucket-lock) in seconds** - This list constraint defines the set of durations for retention policies that can be set on Cloud Storage buckets.
    * If a bucket does not have a retention policy, you can delete or replace objects in the bucket at any time. 
    *  If a bucket has a retention policy, objects in the bucket can only be deleted or replaced once their age is greater than the retention period. Placing a retention policy on a bucket ensures that all current and future objects in the bucket cannot be deleted or replaced until they reach the age you define in the retention policy.
    * A retention policy retroactively applies to existing objects in the bucket as well as new objects added to the bucket.
    * Unless the [retention policy is locked](https://cloud.google.com/storage/docs/bucket-lock#policy-locks), you can increase, decrease, or remove the retention policy from a bucket
    * You can use the retention policy constraint in your organization policies to require that retention policies with specific retention periods be included as part of creating a new bucket or as part of adding/updating the retention policy on an existing bucket.
    * By default, if no organization policy is specified, a Cloud Storage bucket can have a retention policy of any duration. Any insert, update, or patch operation on a bucket in the organization resource must have a retention policy duration that matches the constraint. 
-  **Restrict which services may create resources without [CMEK](https://cloud.google.com/storage/docs/encryption/customer-managed-keys)** - This list constraint defines which services require Customer-Managed Encryption Keys (CMEK). Setting this constraint to Deny (i.e. deny resource creation without CMEK) requires that, for the specified services, newly created resources must be protected by a CMEK key. Setting this constraint to Deny All is not permitted. Setting this constraint to Allow is not permitted.
- **Restrict which projects may supply KMS CryptoKeys for CMEK** - Setting this constraint to Allow (i.e. only allow CMEK keys from these projects) ensures that CMEK keys from other projects cannot be used to protect newly created resources.
-  **Restrict which KMS CryptoKey types may be created**
-  **Restrict [VPN Peer IPs](https://cloud.google.com/network-connectivity/docs/vpn/how-to/restrict-peer-ip-addresses#:~:text=The%20peer%20gateway%20IP%20addresses,Resource%20Manager%20constraint%20constraints%2Fcompute.)** - This list constraint defines the set of valid IP-v4 addresses that can be configured as VPN peer IPs. 
    * The peer gateway IP addresses are the IP addresses of either on-premises VPN gateways or other Cloud VPN gateways.
    * By default, any IP can be a VPN peer IP for a VPC network. 
    * Allowing this default to be open is not a [best practice](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/restrict-vpn-peer-ips.html#:~:text=By%20default%2C%20any%20IP%20address,meet%20security%20and%20compliance%20requirements.) It should be ensured that only trusted IPv4 addresses can be configured as VPN peer IPs as this is an attack vector for an internal adversary. 
    * Limiting the IP addresses that users can specify for a peer VPN gateway is a strategy for preventing the creation of unauthorized VPN tunnels.
![image](https://user-images.githubusercontent.com/64801585/218493952-1c57b1a1-6b3d-4786-a688-60ec342a4092.png)
- **Restrict [VPC peering](https://cloud.google.com/vpc/docs/vpc-peering) usage** - This list constraint defines the set of VPC networks that are allowed to be peered with the VPC networks belonging to this project, folder, or organization. 
    * VPC network peering allows private connectivity across two VPC networks regardless of whether they belong to the same Google Cloud project, folder, or organization. 
    * VPC peering enables you to peer VPC networks so that workloads in different networks can communicate in private [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) space.
    * By default, a Network Admin for one network can peer with any other network. 
    * This can pose a major security risk if the process is not managed correctly (e.g. when peering development and production networks) or if someone peers your VPC network with a malicious entity. [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/restrict-vpc-peering-usage.html#:~:text=With%20%22Restrict%20VPC%20Peering%20Usage,and%20comply%20with%20internal%20regulations.)
    * To avoid breaking existing cloud infrastructure, you should test this constraint policy on non-production projects and folders within your organization. For example, when not used properly, this constraint can prevent the creation of a GKE private cluster when there is no existing VPC network peering connection to the GKE master`s VPC network. [TrendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/restrict-vpc-peering-usage.html#:~:text=With%20%22Restrict%20VPC%20Peering%20Usage,and%20comply%20with%20internal%20regulations.)
- **Restrict VM IP Forwarding** - When IP forwarding is enabled on a virtual machine`s network interface (NIC), it allows the VM to act as a router and receive traffic addressed to other destinations. 
    * Because IP forwarding is rarely required, except when the virtual machine (VM) is used as a network virtual appliance, the feature must be enabled only on those VM instances that requires it. 
    * With "Restrict VM IP Forwarding" constraint policy, you can define the set of virtual machine instances that can enable IP forwarding within your GCP organization.* [source](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/enable-ip-forwarding-restriction-policy.html)
    * By default, any virtual machine instance can enable IP forwarding in any VPC network.
- **Restrict [Shared VPC](https://cloud.google.com/vpc/docs/shared-vpc) Subnetworks** - By default, eligible Google Cloud resources can use any shared Virtual Private Cloud (VPC) subnetwork 
    * *Imagine a scenario where an organization designates a project and a subnetwork within a Shared VPC for use by each team within the organization. Let’s also assume that one user is part of multiple teams, and therefore is able to login into multiple projects. Given how Shared VPC subnetwork sharing works, this user will be able to deploy workloads in any of the subnetworks that have been shared with her/him; regardless of the specific project she/he is logged into. So it could happen that when creating resources in one of the projects the user may accidentally use the incorrect subnetwork: this can lead to confusion and potentially to connection problems due to mismatched deployment of firewalls rules.* [source](https://medium.com/google-cloud/how-to-make-sure-your-teams-always-use-the-right-subnetwork-in-a-shared-vpc-architecture-eef3dc581a04) | [TrendMicro suggestion](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/restrict-shared-vps-subnetworks.html)
- **Restrict [shared VPC project lien removal](https://cloud.google.com/vpc/docs/provisioning-shared-vpc#protectsharedvpc)** - The accidental deletion of a host project would lead to outages in all service projects attached to it. When a project is configured to be a Shared VPC host project, a special lock—called a lien—is placed upon it. As long as the lien is present, it prevents the project from being deleted accidentally. The lien is automatically removed from the host project when it is no longer configured for Shared VPC.
    * This boolean constraint restricts the set of users that can remove a Shared VPC host project lien without organization-level permission where this constraint is set to True.
    * Enforcing this constraint requires that permission be granted at the organization level.
- **Restrict [Shared VPC Host Projects](https://cloud.google.com/vpc/docs/shared-vpc#concepts_and_terminology)** - A project that participates in Shared VPC is either a host project or a service project. A host project contains one or more [Shared VPC networks](https://cloud.google.com/vpc/docs/shared-vpc#shared_vpc_networks). A [Shared VPC Admin](https://cloud.google.com/vpc/docs/shared-vpc#iam_in_shared_vpc) must first [enable](https://cloud.google.com/vpc/docs/provisioning-shared-vpc#enable-shared-vpc-host) a project as a host project. After that, a Shared VPC Admin can attach one or more service projects to it. A service project is any project that has been [attached](https://cloud.google.com/vpc/docs/provisioning-shared-vpc#create-shared) to a host project by a Shared VPC Admin. This attachment allows it to participate in Shared VPC. It's a common practice to have multiple service projects operated and administered by different departments or teams in your organization.
    * Use of a Shared VPC network is not mandatory. For example, instance admins can create instances in the service project that use a VPC network in that project.
    * This list constraint defines the set of Shared VPC host projects that projects at or below this resource can attach.
    * By default, a project can attach to any host project in the same organization, thereby becoming a service project.
- **Restrict Shared VPC [Backend Services](https://cloud.google.com/load-balancing/docs/backend-service)** - A backend service defines how Google Cloud load balancers distribute traffic. The backend service configuration contains a set of values, such as the protocol used to connect to backends, various distribution and session settings, health checks, and timeouts. These settings provide fine-grained control over how your load balancer behaves. Backend types that can be allowed or restricted by this policy:
    * Instance group containing virtual machine (VM) instances. An instance group can be a [managed instance group](https://cloud.google.com/compute/docs/instance-groups/creating-groups-of-managed-instances), with or without [autoscaling](https://cloud.google.com/compute/docs/autoscaler), or it can be an [unmanaged instance group](https://cloud.google.com/compute/docs/instance-groups/creating-groups-of-unmanaged-instances). More than one backend service can reference an instance group, but all backend services that reference the instance group must use the same balancing mode.
    * [Zonal NEG](https://cloud.google.com/load-balancing/docs/negs/zonal-neg-concepts)
    * [Serverless NEG](https://cloud.google.com/load-balancing/docs/negs/serverless-neg-concepts)
    * [Internet NEG](https://cloud.google.com/load-balancing/docs/negs/internet-neg-concepts)
    * [Hybrid connectivity NEG](https://cloud.google.com/load-balancing/docs/negs)
    * [Private Service Connect NEG](https://cloud.google.com/vpc/docs/private-service-connect)
    * [Service Directory service bindings](https://cloud.google.com/traffic-director/docs/service-directory-integration)
- **Restrict Resource Service Usage** - This constraint defines the set of Google Cloud resource services that can be used within an organization, folder, or project, such as compute.googleapis.com and storage.googleapis.com. By default, all Google Cloud resource services are allowed 
- **Restrict resource query visibility** - when enforced on an organization resource, defines the set of Google Cloud resources that are returned in list and search methods for users in the domain of the organization where this constraint is enforced. This can be used to limit what resources are visible in various parts of the Cloud Console
- **Restrict removal of Cross Project Service Account liens** - when ENFORCED, prevents users from removing a Cross Project Service Account lien without organization-level permission. By default, any user with the permission to update liens can remove a Cross Project Service Account lien. 
- **Restrict Public IP access on Cloud SQL instances** - restricts configuring Public IP on Cloud SQL instances where this constraint is set to True. This constraint is not retroactive, Cloud SQL instances with existing Public IP access will still work even after this constraint is enforced. 
*Ensure that "Restrict Public IP access on Cloud SQL instances" policy is enforced for your Google Cloud organizations. Due to strict security and compliance regulations, you can't allow GCP members to configure security-critical database instances with public IPs.* 
- **Restrict [Protocol Forwarding](https://cloud.google.com/load-balancing/docs/protocol-forwarding) Based on type of IP Address** 
- **Restrict [Partner Interconnect](https://cloud.google.com/network-connectivity/docs/interconnect/concepts/partner-overview) usage** - defines the set of Compute Engine networks that are allowed to use Partner Interconnect. By default, networks are allowed to use any type of Interconnect. 
- **Restrict Non-Confidential Computing** - By default, new resources are not required to use Confidential Computing. While this list constraint is enforced, Confidential Computing cannot be disabled throughout the lifecycle of the resource. 
- **Restrict non-compliant workloads for Cloud SQL instances** 
- **[Restrict Load Balancer Creation](https://cloud.google.com/load-balancing/docs/org-policy-constraints)** Based on Load Balancer Types - This list constraint defines the set of load balancer types which can be created for an organization, folder, or project. Every load balancer type to be allowed or denied must be listed explicitly. By default, creation of all types of load balancers is allowed.
* Load Balancer Types 
* INTERNAL_TCP_UDP for the internal TCP/UDP load balancer
* INTERNAL_HTTP_HTTPS for the internal HTTP(S) load balancer
* EXTERNAL_NETWORK_TCP_UDP for the network load balancer
* EXTERNAL_TCP_PROXY for the external TCP proxy load balancer
    * EXTERNAL_SSL_PROXY for the external SSL proxy load balancer
* EXTERNAL_HTTP_HTTPS for the global external HTTP(S) load balancer (classic)
    * EXTERNAL_MANAGED_HTTP_HTTPS for the regional external HTTP(S) load balancer
    * REGIONAL_INTERNAL_MANAGED_TCP_PROXY for the internal regional TCP proxy load balancer
    * GLOBAL_EXTERNAL_MANAGED_HTTP_HTTPS for the global external HTTP(S) load balancer
    - **[Restrict Dedicated Interconnect usage](https://cloud.google.com/network-connectivity/docs/interconnect/how-to/restricting-usage)** - This list constraint defines the set of Compute Engine networks that are allowed to use Dedicated Interconnect. By default, networks are allowed to use any type of Interconnect.
    - **Restrict [Cloud NAT usage](https://cloud.google.com/nat/docs/overview)** - This list constraint defines the set of subnetworks that are allowed to use Cloud NAT. By default, all subnetworks are allowed to use Cloud NAT.
    - **Restrict Authorized Networks on Cloud SQL instances** - Deny IAM members to add authorized networks in order to provide access to your security-critical SQL database instances [source](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/restrict-authorized-networks.html)
    - **Restrict access on marketplace services** - This list constraint defines the set of services allowed for marketplace organizations - default is deny all 
    - **Require VPC Connector (Cloud Functions)** - This boolean constraint enforces setting a VPC Connector when deploying a Cloud Function. When this constraint is enforced, functions will be required to specify a [VPC Connector](https://cloud.google.com/vpc/docs/serverless-vpc-access). 
    - **Require predefined policies for [VPC flow logs](https://cloud.google.com/vpc/docs/flow-logs)** - By default VPC Flow logs may be configured with any settings in each subnet.
    * VPC Flow Logs record a sample of network flows sent from and received by VM instances, including instances used as [Google Kubernetes Engine nodes](https://cloud.google.com/kubernetes-engine/docs). These logs can be used for network monitoring, forensics, real-time security analysis, and expense optimization.
    * Minimum Sampling rates
    * ESSENTIAL (allows values >= 0.1 and < 0.5)
*  LIGHT (allows values >= 0.5 and < 1.0)
    *  COMPREHENSIVE (allows values == 1.0)].
    - **Require [OS Login](https://cloud.google.com/compute/docs/oslogin)** - Use OS Login to manage SSH access to your instances using IAM without having to create and manage individual SSH keys. OS Login maintains a consistent Linux user identity across VM instances and is the recommended way to manage many users across multiple instances or projects. 
    * OS Login simplifies SSH access management by linking your Linux user account to your Google identity. Administrators can easily manage access to instances at either an instance or project level by setting IAM permissions.
    * You can directly tie a Linux user account to a user's Google identity so that the same Linux account information is used across all instances in the same project or organization.
    * By default, the OS Login feature is disabled on Compute Engine projects
    * Project and instance-level administrators can use IAM to grant SSH access to a user's Google identity without granting a broader set of privileges. For example, you can grant a user permissions to log into the system, but not the ability to run commands such as sudo. Google checks these permissions to determine whether a user can log into a VM instance.
    * **Fine grained authorization using Google IAM** With OS Login, permissions are updated automatically when an administrator changes IAM permissions. For example, if you remove IAM permissions from a Google identity, then access to VM instances is revoked. Google checks permissions for every login attempt to prevent unwanted access.
    * **Automatic permission updates** Administrators can choose to optionally synchronize Linux account information from Active Directory (AD) and Lightweight Directory Access Protocol (LDAP) that are set up on-premises. For example, you can ensure that users have the same user ID (UID) in both your Cloud and on-premises environments.
    * OS Login provides [audit logging](https://cloud.google.com/compute/docs/oslogin/view-audit-logs) that you can use to monitor connections to VMs for OS Login users
    - **Require Firestore [Service Agent](https://cloud.google.com/iam/docs/service-agents) for import/export** - By default, Firestore imports and exports may use the App Engine service account. 
    Tags
    - **Require Enabled Services Allow List for [Cross-Organization Move](https://cloud.google.com/resource-manager/docs/project-migration)**
    - **Resource Location Restriction** - constraint defines the set of locations where location-based GCP resources can be created. By default, resources can be created in any location. Restrict by compliance requirements. 
    - **Detailed Audit Logging Mode** - When Detailed Audit Logging Mode is enforced, both the request and response are included in Cloud Audit Logs. This Org Policy is highly encouraged in coordination with Bucket Lock when seeking compliances such as SEC Rule 17a-4(f), CFTC Rule 1.31(c)-(d), and FINRA Rule 4511(c). This policy is currently only supported in Cloud Storage.
    - **Enforce uniform bucket-level access** - Enforcing uniform bucket-level access disables Access Control Lists (ACLs) for all Cloud Storage resources (buckets and objects) so that the access is granted exclusively through Cloud IAM service which is more efficient and secure. 
    * This type of access is also used to unify and simplify how you grant access to your Cloud Storage resources. 
    * Uniform bucket-level access disables the evaluation of ACLs assigned to Cloud Storage objects in the bucket. Consequently, only IAM policies grant access to objects in these buckets.
    * Enabling uniform bucket-level access guarantees that if a Storage bucket is not publicly accessible, no object in the bucket is publicly accessible either.
    * ACLs are difficult to manage and often lead to incorrect/unintended configurations.
    * Once this policy is implemented, any new bucket created inside your GCP organization should have uniform bucket-level access enabled, and no existing buckets within the organization can disable uniform bucket-level access.  
    - **Enforce Public Access Prevention** - Secure your Cloud Storage data from public exposure by enforcing public access prevention. This governance policy prevents existing and future resources from being accessed via the public internet by disabling and blocking ACLs and IAM permissions that grant access to allUsers and allAuthenticatedUsers. 
    * Enforce this policy on the entire organization (recommended), specific projects, or specific folders to ensure no data is publicly exposed. 
    * Use public access prevention if you know your data should never be exposed on the public internet 
    * GCPs public access evaluation mechanism is [not perfect](https://blog.lightspin.io/gcp-buckets-publicly-accessible)
    - **Enforce [FIPS-compliant](https://cloud.google.com/security/compliance/fips-140-2-validated) machine types** - disables creation of VM instance types that do not comply with [FIPS requirements](https://www.wolfssl.com/license/fips/?gclid=CjwKCAiA3KefBhByEiwAi2LDHLdIJPRnXKOOgLCrCQub-MHLXxkDDeqO0HwjffJ5mgm0NfOaFVd_ihoCs8AQAvD_BwE).
    - **Enable settings required for compliance memory protection workloads** - Do not configure or modify this policy. This constraint is automatically configured during Assured Workloads onboarding and is only intended for advanced regulatory control for Assured Workloads. 
    - **[Domain restricted sharing](https://cloud.google.com/resource-manager/docs/organization-policy/restricting-domains)**  - Organization policies can use this constraint to limit resource sharing to a specified set of one or more Google Workspace domains, and exceptions can be granted on a per-folder or per-project basis
    * By default, all user identities are allowed to be added to IAM policies | [terraform module](https://registry.terraform.io/modules/terraform-google-modules/org-policy/google/latest/submodules/domain_restricted_sharing)
    - **Domain restricted contacts** - defines the set of domains that email addresses added to Essential Contacts can have. By default, email addresses with any domain can be added to Essential Contacts.
    - **Disable [Workload Identity](https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity) Cluster Creation**  - The applications running on GKE clusters must authenticate to use Google Cloud APIs such as the Compute APIs, Storage and Database APIs, or Machine Learning APIs. With Workload Identity feature, you can configure a Kubernetes service account to act as a Google service account in order to access Google Cloud APIs. This enables you to assign fine-grained identity and authorization for applications in your GKE cluster. 
    * From a security perspective, Workload Identity allows Google Kubernetes Engine (GKE) service to assert Kubernetes service account identities that can be authorized to access Google Cloud resources. 
    * Administrators who have taken actions to isolate GKE workloads from other Google Cloud resources, like disabling service account creation or disabling service account key creation, might also want to disable Workload Identity for GKE clusters. [trendMicro](https://www.trendmicro.com/cloudoneconformity/knowledge-base/gcp/ResourceManager/disable-workload-identity-cluster-creation.html)
    - **Disable VPC Internal IPv6 usage** - Disables the creation of or update to subnetworks with a stack_type of IPV4_IPV6 and ipv6_access_type of INTERNAL. By default, anyone with appropriate Cloud IAM permissions can create or update subnetworks with stack_type of IPV4_IPV6 in any projects, folders, and organizations. [GCP IPv6](https://www.tachyondynamics.com/2022/06/06/google-cloud-platform-gcp-and-new-ipv6-support/)
    - **Disable VPC External IPv6 usage** - 
    - **Disable [VM serial port logging](https://cloud.google.com/compute/docs/troubleshooting/viewing-serial-port-output) to Stackdriver** - A virtual machine (VM) instance has four virtual serial ports. The instance's operating system, BIOS, and other system-level entities often write output to the serial ports, which makes serial port output useful for troubleshooting crashes, failed boots, startup issues, or shutdown issues. Cloud Logging can retain serial port output even after an instance is stopped or deleted
    * If you enable serial port output logging, Cloud Logging [provides the first 50 gibibytes (GiB) per month of logging for free](https://cloud.google.com/stackdriver/pricing) and retains logs for [30 days](https://cloud.google.com/logging/quotas#logs_retention_periods)
    - **Disable VM serial port access** - A virtual machine instance has four virtual serial ports. Interacting with a serial port is similar to using a terminal window: input and output is entirely in text mode with no graphical interface or mouse support. The instance's BIOS operating system and other system-level entities write output to the serial ports and accept input, for example, commands and responses to prompts. Typically, these system-level entities use the first serial port (port 1). Serial port 1 is often referred to as the serial console. The interactive serial console does not support IP-based access restrictions, for example, an IP whitelist. 
    * If you enable the interactive serial console on an instance, clients can connect to that instance from any IP address. 
    * This allows anybody with the correct SSH key, username, project ID, zone, and instance name to connect to that instance. To stop this type of access interactive serial console support should be disabled. [source](https://docs.bridgecrew.io/docs/bc_gcp_networking_11)
    * By default, customers can enable serial port access for Compute Engine VMs on a per-VM or per-project basis using metadata attributes.  
    - **Disable VM [nested virtualization](https://cloud.google.com/compute/docs/instances/nested-virtualization/overview)** - Disables hardware-accelerated nested virtualization for all Compute Engine VMs belonging to the organization, project, or folder where this constraint is set to True. By default, hardware-accelerated nested virtualization is allowed for all Compute Engine VMs running on Intel Haswell or newer CPU platforms. Nested virtualization lets you run virtual machine (VM) instances inside of other VMs so you can create your own virtualization environments
    - **Disable Source Code Download** - Disables code downloads of source code previously uploaded to App Engine.
    - **Disable Service Account Key Upload** - User-managed keys are extremely powerful credentials and they can pose a security risk if they are not managed correctly. If the user-managed service account keys are compromised, anyone who has access to these credentials will be able to access your Google Cloud Platform (GCP) resources through their associated service account. 
    * You can limit their use by applying the "Disable Service Account Key Upload" organization policy to projects, folders, or your entire organization. 
    * Once this resource constraint is active, you can enable user-managed key upload in well-controlled environments, to minimize the potential risk caused by unmanaged keys.
    * By default, users can upload public keys to service accounts based on their Cloud IAM roles and permissions.
    - **Disable service account key creation** - User-managed keys are extremely powerful credentials, and they can pose a security risk if they are not managed correctly. 
    * If the user-managed service account keys are compromised, anyone who has access to these credentials will be able to access your Google Cloud Platform (GCP) resources through their associated service account. 
    * You can limit their use by applying the "Disable Service Account Key Creation" (i.e. iam.disableServiceAccountKeyCreation) organization policy to projects, folders, or your entire organization. 
    * After applying the constraint, you can enable user-managed keys in well-controlled locations, to minimize the potential risk caused by the unmanaged keys. | [article on service account keys](https://jryancanty.medium.com/stop-downloading-google-cloud-service-account-keys-1811d44a97d9)
    * By default, service account external keys can be created by users based on their Cloud IAM roles and permissions.
    - **Disable service account creation** - By default, service accounts can be created by users based on their Cloud IAM roles and permissions.  Through Google Cloud organization policies, you have centralized and programmatic control over your organization's cloud resources. As a Google Cloud organization administrator, you will be able to configure restrictions across your entire resource hierarchy. To define and establish constraints for your development teams in order to stay within the compliance boundaries set for your organization, you may want to use the "iam.disableServiceAccountCreation" boolean constraint to disable the creation of new service accounts. Preventing the creation of Cloud IAM service accounts for certain projects within your organization can will significantly reduce the chances that a compromised service account can be used without your knowledge to access certain Google Cloud components and resources. Ensure that the creation of Cloud IAM service accounts is prevented within your Google Cloud organization through the "Disable Service Account Creation" organization policy. This allows you to easily centralize the management of your service accounts while not restricting the other permissions that your developers and administrators have on the projects within the organization. A Cloud IAM service account is a special account that can be used by services and applications running on your Compute Engine instances to interact with other Google Cloud APIs. Applications can use service account credentials to authorize themselves to a set of APIs and perform actions within the permissions granted to the service account. This is particularly difficult - would tags be a better way of handling this? 
    - **Disable Project Security Contacts** - allows organization policy administrators to ensure that only contacts assigned at the organization or folder level can receive security notifications. 
- **Disable [Private Service Connect](https://cloud.google.com/vpc/docs/private-service-connect#:~:text=Private%20Service%20Connect%20lets%20a,can%20support%20multiple%20service%20consumers.&text=With%20this%20endpoint%20type%2C%20consumers,IP%20address%20that%20they%20define.) for Consumers** - 
- **Disable Internet Network Endpoint Groups** - By default, any user with appropriate IAM permissions can create Internet NEGs in any project.
- **Disable Instance Data Access APIs** - Do not configure or modify this policy. This constraint is automatically configured during Assured Workloads onboarding and is only intended for advanced regulatory control for Assured Workloads.
- **Disable Hybrid Cloud IPv6 usage** -  By default, anyone with appropriate Cloud IAM permissions can create or update hybrid cloud resources with stack_type of IPV4_IPV6 in any projects, folders and organizations.
- **Disable [Guest Attributes](https://cloud.google.com/compute/docs/metadata/manage-guest-attributes#:~:text=Guest%20attributes%20are%20a%20specific,these%20guest%20attribute%20metadata%20values.) of Compute Engine metadata** - Guest attributes are a specific type of custom metadata that your applications can write to while running on your virtual machine (VM) instance. Use guest attributes only for use cases that require small amounts of data that don't change frequently. 
    * Any application or user on your VM instance can both read and write data to the guest attribute metadata values. 
    * Guest attributes are generally used for virtual machine startup scripts, configuration management agents, inventory management agents, and workload orchestration software. 
     * By default, the Compute Engine API can be used to access Compute Engine VM guest attributes.
- **Disable Global Load Balancing** - When enforced, only regional load balancing products without global dependencies can be created. By default, creation of global load balancing is allowed.
- **Disable Global Access to VM Serial Ports** - By default, customers can enable serial port access for Compute Engine VMs on a per-VM or per-project basis using metadata attributes.
- **Disable Enabling [Identity-Aware Proxy (IAP)](https://cloud.google.com/iap/docs/concepts-overview) on regional resources** - IAP lets you establish a central authorization layer for applications accessed by HTTPS, so you can use an application-level access control model instead of relying on network-level firewalls. IAP policies scale across your organization. You can define access policies centrally and apply them to all of your applications and resources. When you assign a dedicated team to create and enforce policies, you protect your project from incorrect policy definition or implementation in any application.
    * Use IAP when you want to enforce access control policies for applications and resources
    * IAP secures authentication and authorization of all requests to App Engine, Cloud Load Balancing (HTTPS), or internal HTTP load balancing.
    * By default, enabling IAP on regional resources is allowed.
- **Disable Enabling Identity-Aware Proxy (IAP) on global resources**  - By default, enabling IAP on global resources is allowed.
- **Disable diagnostic and administrative access pathways in Cloud SQL to meet compliance requirements** - 
- **Disable diagnostic administrative access pathways in GKE** - This constraint is automatically configured during Assured Workloads onboarding and is only intended for advanced regulatory control for Assured Workloads. When this boolean constraint is enforced, all access paths for diagnostics and other customer support use cases that do not comply with Assured Workloads requirements will be disabled.
    * During Assured Workloads setup, you create an environment and select your compliance regime. When you create resources in the environment, Assured Workloads restricts the regions you can select for those resources based on the compliance regime you chose
    * "Do not configure or modify this policy."
- **Disable Creation of global self-managed SSL Certificates** - By default, you can create global self-managed SSL Certificates in any organization, folder, or project
- **Disable Creation of [Cloud Armor Security Policies](https://cloud.google.com/armor/docs/security-policy-overview)** -  By default, you can create [Cloud Armor security policies](https://cloud.google.com/armor/docs/security-policy-overview) in any organization, folder, or project 
    * Google Cloud Armor security policies enable you to allow, deny, rate-limit, or redirect requests to your global external HTTP(S) load balancer, global external HTTP(S) load balancer (classic)s, external TCP proxy load balancers, or external SSL proxy load balancers at the Google Cloud edge, as close as possible to the source of incoming traffic. This prevents unwelcome traffic from consuming resources or entering your Virtual Private Cloud (VPC) networks.
- **Disable Cloud Logging for Cloud Healthcare API**
- **Disable [Cloud Deploy](https://cloud.google.com/deployment-manager/docs/manage-cloud-resources-deployment) service labels** - Google Cloud Deployment Manager is an infrastructure deployment service that automates the creation and management of Google Cloud resources.  This boolean constraint, when enforced, prevents Cloud Deploy from adding [Cloud Deploy identifier labels](https://cloud.google.com/deployment-manager/docs/creating-managing-labels) to deployed objects.By default, labels identifying Cloud Deploy resources are added to deployed objects during release creation. By default, labels identifying Cloud Deploy resources are added to deployed objects during release creation.
- **Disable [BigQuery Omni](https://cloud.google.com/bigquery/docs/omni-introduction) for Cloud Azure** - run [BigQuery](https://cloud.google.com/bigquery/docs/introduction) analytics on data stored in Azure Blog Storage
- **Disable [BigQuery Omni](https://cloud.google.com/bigquery/docs/omni-introduction) for Cloud AWS** - run [BigQuery](https://cloud.google.com/bigquery/docs/introduction) analytics on data stored in Amazon Simple Storage Service (Amazon S3)
    * Many organizations store data in multiple public clouds. Often, this data ends up being siloed, because it's hard to get insights across all of the data. You want to be able to analyze the data with a multi-cloud data tool that is inexpensive, fast, and does not create additional overhead of decentralized data governance. By using BigQuery Omni, we reduce these frictions with a unified interface.
![image](https://user-images.githubusercontent.com/64801585/218509107-30feb9da-69f0-4244-9440-f00ab9d2a232.png)
![image](https://user-images.githubusercontent.com/64801585/218509133-17029f16-674c-4387-86be-1f41e6f08873.png)
- **Disable Automatic IAM Grants for Default Service Accounts** - There are Google Cloud services that require you to create default service accounts for your GCP projects. When enforced, prevents the default App Engine and Compute Engine service accounts that are created in your projects from being automatically granted any IAM role on the project when the accounts are created. By default, these service accounts automatically receive the Editor role when they are created.
    *  To enhance access security and meet compliance requirements, it is strongly recommended to disable the automatic IAM role grant.
- **Disable [Audit Logging exemption](https://cloud.google.com/logging/docs/audit/configure-data-access#configuration_overview)** - You can exempt specific principals from having their data accesses recorded. For example, you can exempt your internal testing accounts from having their Cloud Debugger operations recorded.
- **Disable All IPv6 usage** - when set to True, disables the creation of or update to any Google Compute Engine resources involved in IPv6 usage. By default, anyone with appropriate Cloud IAM permissions can create or update Google Compute Engine resources with IPv6 usage in any projects, folders, and organizations
-  **Define [trusted image](https://cloud.google.com/compute/docs/images/restricting-image-access) projects** - By default, instances can be created from images in any project that shares images publicly or explicitly with the user
    * You might want to restrict principals so that they can create boot disks only from images that contain approved software that meets your policy or security requirements.
    * Use the Trusted image feature to define an organization policy that allows principals to create persistent disks only from images in specific projects.
- **Define allowed external IPs for VM instances** - By default, all VM instances are allowed to use external IP addresses. 
    * Ensure this policy is enforced in order to enable you to define the set of virtual machine (VM) instances that are allowed to use external IP addresses. 
    * This constraint helps you to minimize your instance's exposure to the Internet. 
    * To reduce the attack surface, not all virtual machine instances should have public IP addresses attached.
- **[Datastream](https://cloud.google.com/datastream/docs/overview)  Block Public Connectivity Methods** - Datastream is a serverless change data capture (CDC) and replication service. It allows you to synchronize data across heterogeneous databases and applications with minimal latency/downtime. Datastream supports streaming data from Oracle, MySQL and PostgreSQL databases into BigQuery and Cloud Storage. By default, Datastream connection profiles can be created with public or private connectivity methods.
- **Compute Storage resource use restrictions (Compute Engine disks, images, and snapshots)** - By default, anyone with appropriate Cloud IAM permissions can access Compute Engine resources. When using this constraint, users must have Cloud IAM permissions, and they must not be restricted by the constraint to access the resource.
- **Cloud Storage: [restrict authentication types](https://cloud.google.com/storage/docs/org-policy-constraints#restrict-auth-types)** - The constraint defines the set of authentication types that would be restricted from accessing any storage resources under the organization in Cloud Storage. [hash-based message authentication code keys](https://cloud.google.com/storage/docs/authentication/hmackeys) are useful when you want to move data between other cloud storage providers and Cloud Storage, because HMAC keys allow you to [reuse your existing code](https://cloud.google.com/storage/docs/aws-simple-migration) to access Cloud Storage.  Supported values are 
    * USER_ACCOUNT_HMAC_SIGNED_REQUESTS - restricts requests [signed](https://cloud.google.com/storage/docs/authentication/signatures#signing-process) by user account HMAC keys
    * SERVICE_ACCOUNT_HMAC_SIGNED_REQUESTS - Restricts requests signed by service account HMAC keys
    * in:ALL_HMAC_SIGNED_REQUESTS: Restrict requests signed by either user account or service account HMAC keys. If you need to meet data sovereignty requirements, it's recommended that you restrict all HMAC signed requests
- **Allowed Worker Pools (Cloud Build)** - When this constraint is enforced, builds will be required to build in a Worker Pool that matches one of the allowed values. By default, Cloud Build can use any Worker Pool.
- **Allowed [VPC Service Controls](https://cloud.google.com/vpc-service-controls) mode for [Anthos Service Mesh](https://cloud.google.com/anthos/service-mesh) Managed Control Planes** - This constraint determines what VPC Service Controls modes can be set when provisioning a new [Anthos Service Mesh Managed Control Plane](https://cloud.google.com/service-mesh/docs/managed/vpc-sc). Valid values are "NONE" and "COMPATIBLE".
- **Allowed VPC egress settings (Cloud Run)** -  defines the allowed VPC Connector egress settings for deployment of a Cloud Function. When this constraint is enforced, functions will be required to have VPC Connector egress settings that match one of the allowed values. By default, Cloud Functions can use any VPC Connector egress settings
- **Allowed [target types](https://cloud.google.com/scheduler/docs/limiting) for jobs** - This list constraint defines the list of target types, such as App Engine HTTP, HTTP, or Pubsub, allowed for [Cloud Scheduler](https://cloud.google.com/scheduler/docs/overview) jobs.
- **Allowed Sources for Importing Resources** - This list constraint defines the set of external Organizations from which resources can be imported, and denies all moves from all other Organizations. By default, resources cannot be moved between Organizations. If this constraint is applied to a resource, imported resources directly under this resource must be explicitly allowed by this constraint. Moves within an Organization are not governed by this constraint. The move operation will still require the same IAM permissions as normal resource moves.
- **Allowed Integrations (Cloud Build)** - By default, Cloud Build processes all webhooks for projects that have at least one LIVE trigger.
- **Allowed ingress settings (Cloud Run)** - By default, Cloud Run services can use any ingress settings.
- **Allowed ingress settings (Cloud Functions)** - By default, Cloud Functions can use any ingress settings.
- **Allowed external Identity Providers** for workloads in Cloud IAM
- **Allowed Destinations for Exporting Resources** - This list constraint defines the set of external Organizations to which resources can be moved, and denies all moves to all other Organizations. By default, resources cannot be moved between Organizations. If this constraint is applied to a resource, the resource can be moved only to Organizations that are explicitly allowed by this constraint. Moves within an Organization are not governed by this constraint. The move operation will still require the same IAM permissions as normal resource moves. 
- **Allowed Binary Authorization Policies (Cloud Run)** - By default, resources may specify any Binary Authorization policy.
- **Allowed AWS accounts** that can be configured for workload identity federation in Cloud IAM
- **Allow extending lifetime of OAuth 2.0 access tokens to up to 12 hours** - By default, the maximum lifetime for these access tokens is 1 hour.
 
[Terraform Google Provider](https://github.com/hashicorp/terraform-provider-google) 

[Terraform Google Beta Provider](https://github.com/hashicorp/terraform-provider-google-beta) 

[Terraform Org Policies](https://registry.terraform.io/modules/terraform-google-modules/org-policy/google/latest)



**Labels have been deprecated now that tags can be attached to billing. GCP recommends using tags in all cases.**

---

GCP Security
---

GCP Security was originally based on [Foresetti](https://forsetisecurity.org/) - however development has stalled "Forseti Security team does not plan to add any new custom scanners or expand the existing custom scanners." - timed with google puchase of Mandiant. 

[Security Command Center (SCC)](https://cloud.google.com/security-command-center) seems to have taken in Forsetti as a managed service and will now add Mandiant into its tooling for enterprise customers. Threat detection for applications on App Engine, GKE, and Compute Engine.

![image](https://user-images.githubusercontent.com/64801585/215857811-33dc9262-2f8c-48f3-86c7-32573cf4f0a1.png)

Some container types in GCP automatically [comply with CIS Level 1](https://cloud.google.com/container-optimized-os/docs/how-to/cis-compliance) however Arm instances do not. 


GCP Security Checklist
---

## Initial setup
- [ ] Configure org policies
  - [ ] Restrict allowed IAM domains
  - [ ] Disable SA key creation
  - [ ] Disable SA key upload
  - [ ] Skip default network
  - [ ] Disable external IPs
  - [ ] Restrict prod networks to folder
  - [ ] Require shielded VM
  - [ ] Require OSLogin
  - [ ] Require uniform bucket access
  - [ ] Disable lein removal
- [ ] Prepare for VPC service controls (data protection)
  - [ ] Create access policy (one per org)
- [ ] Disable org-level roles
  - [ ] Billing admin
  - [ ] Project creator
- [ ] Define disaster recovery plan
  - [ ] DR team and contacts
  - [ ] Geographical regions
  - [ ] RTO, RPO
  - [ ] Data backups
  - [ ] Configuration management
  - [ ] Continuous deployment
  - [ ] Test schedule (at least annual)
- [ ] Establish user groups in GSuite / Cloud Identity
  - [ ] Organization Admin
  - [ ] Network Admin
  - [ ] Security Admin
  - [ ] Billing Admin
  - [ ] Devops
  - [ ] Developers
  - [ ] Data Scientists
  - [ ] Contractors
  - [ ] Teams (project or folder-level as you grow)
- [ ] Establish resource hierarchy
  - [ ] Define folder and project hierarchy
  - [ ] Define environment data security perimeters (VPC service controls)
  - [ ] Set up IAM permissions
    - [ ] Billing
    - [ ] Org
      - [ ] Folder
        - [ ] Project
    - *Tips:*
      - [ ] assign **only groups** IAM roles (not users)
      - [ ] use `conditions` where possible to limit access scope
      - [ ] set minimal permissions at each level as needed
      - [ ] highest permission `Editor` for any project
  - [ ] Set up Network
    - [ ] Document IP address ranges (IPAM)
      - [ ] Clusters
        - [ ] secondary ranges
      - [ ] VMs
      - [ ] Databases
      - [ ] Connectors
      - [ ] Managed services
      - [ ] Bastion (jump host)
    - [ ] Create shared VPC (host project)
      - [ ] VPCs
        - [ ] Subnets
        - [ ] Firewall rules
      - [ ] Cloud Router
      - [ ] NAT
    - [ ] Serverless VPC Connector
  - [ ] Set up Security project
    - [ ] Enable audit logging at org level
    - [ ] Create audit logging storage bucket
    - [ ] Create aggregated audit log sinks to security project
  - [ ] Set up Devops project
    - [ ] Override key download policy (for this project)
    - [ ] Create Terraform service account(s)
      - [ ] Admin
      - [ ] Developer (optional)
    - [ ] Create artifact registry
      - [ ] Service account permissions
      - [ ] Container analysis
      - [ ] Binary authorization
    - [ ] Cloud Build
      - [ ] Service account permissions
      - [ ] Connect Git repositories
  - [ ] Set up Billing project
    - [ ] Create BigQuery dataset to store billing data
    - [ ] Create billing export to bq dataset (only 1 per billing ID)
    - [ ] Define resource labeling plan
  - [ ] Set up Monitoring project
    - [ ] Create initial workspace and add projects above
    - [ ] Create logging bucket(s)
    - [ ] Create notification channels
- [ ] Set up monitoring / alerts
  - [ ] Billing / budget alerts
  - [ ] [CIS Benchmarks](https://gist.github.com/mikesparr/3408145208716ba821d51aa9d10c1650)

## Project considerations
- [ ] Add project leins to prevent accidental deletion (i.e. production)
- [ ] Audit log sink to `security` project
- [ ] Log sink to `monitoring` project logging bucket
  - [ ] Add exclusion filters or disable `_Default`
- [ ] Ensure network resources available
  - [ ] Plan out or request network resources from shared VPC
  - [ ] Add as service project
- [ ] Set up Service Accounts
  - [ ] CI/CD
  - [ ] Cache
  - [ ] Database
  - [ ] Storage
  - [ ] App Runtime
- [ ] Add only permissions required for tasks
- [ ] OS Login
- [ ] Considerations:
  - [ ] Storage bucket policy and lifecycle
  - [ ] Data replications and RPO
  - [ ] Data security perimeter
  - [ ] Data loss prevention and PII
  - [ ] Label resources
  - [ ] Quotas
  - [ ] Cloud IAP
  - [ ] Firewall rules
  - [ ] Monitoring
    - [ ] Uptime checks
    - [ ] Define SLO / SLI
    - [ ] Dashboards
    - [ ] Alerts
 
CIS GCP Policy Checklist
---

### IAM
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

### Logging & Monitoring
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

### Networking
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

### Virtual Machines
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

Anthos
---

* Anthos is built around the concept of the **fleet** - a logical grouping of K8s clusters that can be managed together. 
* Within a fleet of clusters, some K8s objects such as namespaces in different clusters are treated as if they were the same thing when they have the same name. 
* The fleet sameness principle provides guidance around how to set up namespaces, services and identities. 
* Each fleet is associated with a specific GCP project, known as your fleet host project, which you use to manage and view your fleet, but can include clusters from other projects. 
* You could have fleet for environments or a fleet for lines of business. Clusters that have large amounts of cross-service communication benefit the most from being managed together in a fleet. 
* Anthos Config Management monitors a central git repository containing your configuration and automatically applies any changes to its specified target clusters, wherever they happen to be running. 
* Fleets have a deployment called the [Connect Agent](https://cloud.google.com/anthos/fleet-management/docs/connect-agent) - establishing a connection between clusters outside Google cloud and the Google Cloud fleet host project. 
* Two options for setting up Anthos on-prem:
  * [VMware](https://cloud.google.com/anthos/clusters/docs/on-prem/latest/overview)
  * [Bare Metal](https://cloud.google.com/anthos/clusters/docs/bare-metal/latest/concepts/about-bare-metal)
:

 FinOps/Billing
---

> We recommend the creation of one central Cloud Billing account that lives in your Organization. To grant or limit access to Cloud Billing, you can set an IAM policy at the organization level, the Cloud Billing account level, and the project level.

**Driving Cloud Finops w/ Tags**

To avoid problems with Labels or Tags, we suggest starting with a “demand side” approach to generating tagging policies, rather than a “supply side” approach. 
  * In the **“supply side” approach**, technical leaders and FinOps practitioners conjure their own tagging taxonomies based on their personal ideas of what Tags or Labels “may” be useful. This can lead to unnecessary key-value pairs or a lack of useful key-value pairs, which is why we suggest avoiding this approach. 
 * In a **“demand side” approach**, on the other hand, all interested parties in finance, accounting, management, and technical teams share their current and anticipated reporting needs in working sessions to determine Tag and Label taxonomies. From there, practitioners should determine which tag or label key-value pairs will support the desired reporting, and ensure that those key-value pairs and only those key value pairs are enforced as part of the policy. Ideally, teams should clearly document tagging and labeling policies, including details on permitted values, governance measures in place, and rationale for the key-value pairs.
  * To maintain strong governance, it’s critical that you perform a **regular cadence of checks for tagging coverage** to ensure that values are accurate and conform to the policies.
  * **junk labelling** - “Production,” “prod,” “prd,” and various misspellings in the Production State label. 

Tag Admins, Tag Users, and Tag Viewers are each defined using the IAM Policy Engine before a single Tag can be created.
* Tag Admins have the ability to define not only the Tag fields but a full, restricted set of possible values for each. Admins can also define what level of enforcement to employ — such as constraints on untagged resources. 
* Tag Users have the ability to populate the tag fields
* Tag Viewer can report against tags.

Tag values are inherited, which greatly facilitates reporting at the level of parent billing organizers. 

- [Tags](https://cloud.google.com/resource-manager/docs/tags/tags-overview) provide a way to conditionally allow or deny policies based on whether a resource has a specific tag. 
- Tags are a separate tool that are used to provide fine-grained control over policies.
  * Administrators can control the usage of tags by restricting who can create, update, delete, and attach tags to resources.
  * After you create a tag, you can apply it to resources. You can then create policies that are conditional based on whether a tag is attached to a resource. The policy will take effect based on the presence or absence of the tags attached to resources.
  * Maximum of 1000 tags in an organization, though this is a soft limit. 

![image](https://user-images.githubusercontent.com/64801585/215375068-761015d7-d069-46bd-a1ff-790b12075896.png)

^ tag hierarchy 

---
Labels as FinOps tool** (Tags have replaced and deprecated Labels)

*Labels in GCP ensure that the right teams are paying for the cloud services they use. By introducing a consistent labeling structure, detailed granular costs are categorized and the results can then be made transparent in Reporting.* 
* *A labeling strategy should follow your **organization’s chargeback mechanism**, which will help identify the kinds of labels necessary so it is easy to see who to charge during invoicing.* 
* *Cost allocation labeling should be done at the project level.* 
* *A set of globally-applicable labels that are applied to all projects at creation should be agreed upon.*
* *Avoid multi-tenant GCP projects in which you need to label costs at the resource level as this adds much complexity.*
* *You will need to understand cost center reporting requirements before defining this labeling strategy. For example, do costs need to be 
aggregated and split by department? Business unit? Environment?*
* *Apply labels according to the labeling strategy at project creation via an automation process.*
* *To guard against configuration drift or noncompliance, periodically scan your environment for labeling violations.*
---

Dashboards/Reporting/Forecasting

![image](https://user-images.githubusercontent.com/64801585/220439897-109f20f1-5edb-4da5-b675-aa055c1397ce.png)

![image](https://user-images.githubusercontent.com/64801585/220446561-e6b20c43-f0ab-4596-b530-e8c6d516ece4.png)

![image](https://github.com/twoXes/twoXes/blob/main/img/Screen%20Shot%202023-02-21%20at%2015.04.43.png)

**Billing Account Administrator** role is an owner role for a billing account. Use it to manage payment instruments, configure billing exports, view cost information, link and unlink projects and manage other user roles on the billing account. The role has ~90 permissions over several APIs:
* [Cloud Billing](https://cloud.google.com/billing/docs)
  * [Billing Budgets](https://cloud.google.com/billing/docs/reference/budget/rest/v1beta1/billingAccounts.budgets) - A budget is a plan that describes what you expect to spend on Cloud projects, plus the rules to execute as spend is tracked against that plan, (for example, send an alert when 90% of the target spend is met). The budget time period is configurable, with options such as month (default), quarter, year, or custom time period.
* [Cloud Support](https://cloud.google.com/support/docs/reference/support-api) 
* [Compute Comittments](https://cloud.google.com/compute/docs/instances/committed-use-discounts-overview)
* [Consumer Procurement](https://cloud.google.com/marketplace/docs/governance/procurement-requests) - purchase and manage commercial products on Cloud Marketplace
* [Reccommender](https://cloud.google.com/recommender/docs/key-concepts#recommendations) - A recommender is a service on Google Cloud that provides optimization recommendations for Google Cloud products and resources.
  * [Recommender Insights](https://cloud.google.com/recommender/docs/insights/using-insights#insights) - Machine learning to provide detailed and high quality insights. Insights are findings that you can use to proactively focus on important patterns in resource usage. 
  * [Committed Use Discount Recommender](https://cloud.google.com/docs/cuds-recommender)
  * [Spend vs Resource Based Commitments](https://cloud.google.com/docs/cuds#spend_versus_resource_commitments)
  * [Spend Based Committed Use Discounts](https://cloud.google.com/docs/cuds-spend-based)


| Permission | Description | 
| ---        |    ---      |
| billing.accounts.close | |
| billing.accounts.get ||
| billing.accounts.getCarbonInformation | |
| billing.accounts.getIamPolicy | |
| billing.accounts.getPaymentInfo | |
| billing.accounts.getPricing | |
| billing.accounts.getSpendingInformation | grants permission to a user to view the costs of all projects under a Cloud Billing account |
| billing.accounts.getUsageExportSpec | |
| billing.accounts.list | |
| billing.accounts.move | |
| billing.accounts.redeemPromotion | |
| billing.accounts.removeFromOrganization | |
| billing.accounts.reopen | |
| billing.accounts.setIamPolicy | | 
| billing.accounts.update | |
| billing.accounts.updatePaymentInfo | |
| billing.accounts.updateUsageExportSpec | |
|billing.budgets.create | |
|billing.budgets.delete | |
|billing.budgets.get | |
|billing.budgets.list | |
|billing.budgets.update | |
|billing.credits.list | |
|billing.resourceAssociations.create | |
|billing.resourceAssociations.delete | |
|billing.resourceAssociations.list | |
|billing.subscriptions.create | | 
|billing.subscriptions.get | |
|billing.subscriptions.list | |
|billing.subscriptions.update | | 
|cloudnotifications.activities.list | | 
|cloudsupport.properties.get | | 
|cloudsupport.techCases.create | | 
|cloudsupport.techCases.escalate | |
|cloudsupport.techCases.get | | 
|cloudsupport.techCases.list | |
|cloudsupport.techCases.update | |
|commerceoffercatalog.documents.get | |
|commerceoffercatalog.offers.get | |
|compute.commitments.create | |
|compute.commitments.get | |
|compute.commitments.list | |
|compute.commitments.update | |
|compute.commitments.updateReservations | |
|consumerprocurement.accounts.create || 
|consumerprocurement.accounts.delete | |
|consumerprocurement.accounts.get | |
|consumerprocurement.accounts.list| | 
|consumerprocurement.consents.check | |
|consumerprocurement.consents.grant | |
|consumerprocurement.consents.list | |
|consumerprocurement.consents.revoke | |
|consumerprocurement.orderAttributions.get | |
|consumerprocurement.orderAttributions.list | |
|consumerprocurement.orderAttributions.update| |
|consumerprocurement.orders.cancel | |
|consumerprocurement.orders.get | |
|consumerprocurement.orders.list | |
|consumerprocurement.orders.modify | |
|consumerprocurement.orders.place| |
|dataprocessing.datasources.get | |
|dataprocessing.datasources.list | |
|dataprocessing.groupcontrols.get | |
|dataprocessing.groupcontrols.list | |
|logging.logEntries.list | |
|logging.logServiceIndexes.list | |
|logging.logServices.list | |
| logging.logs.list | |
|logging.privateLogEntries.list| |
|recommender.commitmentUtilizationInsights.get | view resource-based committed use discount recommendations: |
|recommender.commitmentUtilizationInsights.list | view resource-based committed use discount recommendations |
|recommender.commitmentUtilizationInsights.update| modify resource-based committed use discount recommendations |
|recommender.costInsights.get| view Estimated amount of money that you are projected to save (or incur) if you apply a given Insight |
|recommender.costInsights.list| list Estimated amount of money that you are projected to save (or incur) if you apply a given Insight |
|recommender.costInsights.update| modify Estimated amount of money that you are projected to save (or incur) if you apply a given Insight |
|recommender.spendBasedCommitmentInsights.get | view spend-based committed use discount Insights |
|recommender.spendBasedCommitmentInsights.list| view spend-based committed use discount Insights |
|recommender.spendBasedCommitmentInsights.update| modify spend-based committed use discount Insights |
|recommender.spendBasedCommitmentRecommendations.get| view spend-based committed use discount recommendations |
|recommender.spendBasedCommitmentRecommendations.list| view spend-based committed use discount recommendations|
|recommender.spendBasedCommitmentRecommendations.update| modify spend-based committed use discount recommendations |
|recommender.spendBasedCommitmentRecommenderConfig.get| |
|recommender.spendBasedCommitmentRecommenderConfig.update| |
|recommender.usageCommitmentRecommendations.get| view resource-based committed use discount recommendations |
|recommender.usageCommitmentRecommendations.list| view resource-based committed use discount recommendations |
|recommender.usageCommitmentRecommendations.update | modify resource-based committed use discount recommendations |
|resourcemanager.projects.createBillingAssignment| |
|resourcemanager.projects.deleteBillingAssignment| |
|resourcemanager.projects.get| |
|resourcemanager.projects.list| |

# GCP Networking 
 
 [RFC 1918](https://datatracker.ietf.org/doc/html/rfc1918) describes *address allocation for private internets* which is the mechanism for much of CSP networking.

Building Secure and Reliable Systems Book
---

> Security and privacy are closely related concepts. In order for a system to respect user privacy, it must be fundamentally secure and behave as intended in the presence of an adversary. Similarly, a perfectly secure system doesn’t meet the needs of many users if
it doesn’t respect user privacy. While this book focuses on security, you can often apply the general approaches we describe to achieve privacy objectives, as well.

Use the CIA triad - Confidentiality, integrity, and availability have traditionally been considered fundamental attributes of secure systems 

**Reliability and security**—unlike many other system characteristics—**are emergent properties** of a system’s design. Both are also difficult to bolt on after the fact, so you should ideally take both into account from the earliest design stages. 

Reliability and security are mostly invisible when everything is going well.

**Defense in depth** is the application of multiple, sometimes redundant, defense mechanisms.
- Employing independent encryption layers for sensitive data is a common mechanism for defense in depth.

**Distinct failure domains** limit the “blast radius” of a failure and therefore also increase reliability. You can implement distinct failure domains by compartmentalizing permissions or restricting the scope of credentials. 

**The principle ofleast privilege can mitigate insider threats. It dictates that a user should have the minimal set of privileges required to perform their job at a given time.**

During an emergency, teams must work together quickly and smoothly because problems can have immediate consequences...Well-rehearsed
collaboration and good incident management are critical for timely responses in these situations. During a crisis, it is essential to have a clear chain of command and a solid set of checklists, playbooks, and protocols.

**Safe Proxies** 

Safe proxies are a framework that allows authorized persons to acces or modify the state of physical servers, virtual machines, and applications. 
They are used to add security and reliability capabilities for access control, forwarding traffic after performing pre/post processing for validation and logging. 

At google, we use safe proxies to review, approve and run risky commands without establishing an SSH connection to systems. 
Safe proxies represent a single entry point between networks enabling us too: 
* audit every operation in the fleet
* control access to resources 
* protect production from human mistakes at scale 

Zero Touch Prod requires every change in production to made by automation (instead of humans), prevalidated by software, or triggered through an audited breakglass mechanism. 
13% of all Google evaluated outages could have been prevented with Zero Touch.

Proxies provide: 
* A central point to enforce multi-party authorization (MPA), where we make the access decisions for requests that interact with sensitive data
* Administrative usage auditing, where we can track when a given request was performed and by whom
* Rate limiting, where changes like a system restart take effect gradually, and we can potentially restrict the blast radius of a mistake
* Compatibility with closed-source third-party target systems, where we control the behavior of components (that we cannot modify) through additional functionality in the proxy 

However, proxies have increased cost, are a potential single point of failure, rely on policy configuration which can be a source of errors. 

**Reliability and security**—unlike many other system characteristics—**are emergent properties** of a system’s design. Both are also difficult to bolt on after the fact, so you should ideally take both into account from the earliest design stages. 

Reliability is an emergent property of design. Reliability emerges from:
* componentization of applications
* dependency management
* communication routing, load balancing 
* testing design 
* monitoring 

Security emerges from:
* componentization 
* system design implementation 
* security design, reviews, testing, validation 
* tooling for monitoring, logging, anomoly detection, incident management 

**Google Design Document Template** (similar to Well Architected Framework?)


**Scalability**
* How does your system scale? Consider both data size increase (if applicable) and
traffic increase (if applicable).
* What initial resources will you need?

**Redundancy and reliability**
* How will the system handle local data loss and transient errors (e.g., tem‐
porary outages), and how each affects your system 
* Which systems or components require data backup? How is the data backed up? How is it restored? What happens between the time data is lost and the time it’s
restored?In the case of a partial loss, can you keep serving? Can you restore only missing portions of your backups to your serving data store?

**Dependency considerations**
* What happens if your dependencies on other services are unavailable for a
period of time?
* Which services must be running in order for your application to start?

**Data integrity**
* How will you find out about data corruption or loss in your data stores?
What sources of data loss are detected (user error, application bugs, storage plat‐
form bugs, site/replica disasters)? How long will it take to notice each of these types of losses?
* What is your plan to recover from each of these types of losses?

**SLA requirements**
* What mechanisms are in place for auditing and monitoring the service level guarantees of your application?
* How can you guarantee the stated level of reliability?

**Security and privacy considerations**
* What type of potential attacks are relevant for this design and describe the worst-case impact it would have, along with the
countermeasures you have in place to prevent or mitigate each attack.
* List any known vulnerabilities or potentially insecure dependencies.


Accommodating security and reliability requirements in an existing system often requires significant design changes, major refactorings, or even partial rewrites, and can become very expensive and time consuming. 

In order to apply the most appropriate controls and avoid an all-or-nothing mentality, you need to classify access based on impact, security risk, and/or criticality - **classify access based on risk**. Your classifications should be clearly defined, consistently applied, and broadly understood so people can design systems and services that "speak" that language. 

**Least Privilege** best practices applied:  
* **Small Functional Apis** - avoid open-ended interactive interfaces—instead, design around small functional APIs. This approach allows you to apply the classic security principle of
least privilege and grant the minimum permissions necessary to perform a particular function. 
* **Audit authorization**
  * collect quality audit logs 
  * assign an auditor that focuses on best practices and security 
  * test for least privilege and with least privilege to make sure everything operates as it is supposed too. Run role based scenarios. 



Links
---

- [GCP Shifting Left on Security](https://cloud.google.com/static/files/shifting-left-on-security.pdf)
- [Securing Cloud Run Terraform Scripts](https://github.com/GoogleCloudPlatform/terraform-google-cloud-run)
- [Google Data Loss Prevention Demo](https://cloud.google.com/dlp/demo/#!/)
- [Tink](https://developers.google.com/tink) - cryptographic library by google
- [Best practices for enterprise](https://cloud.google.com/docs/enterprise/best-practices-for-enterprise-organizations)
- [GCP for AWS professionals](https://cloud.google.com/docs/compare/aws)
- [Identity best practices](https://cloud.google.com/architecture/identity/best-practices-for-planning)
- [Inter-region latency and throughput](https://datastudio.google.com/u/0/reporting/fc733b10-9744-4a72-a502-92290f608571/page/70YCB)
- [Lowest-latency region check](https://gcping.com)
- [Creating organizations](https://cloud.google.com/resource-manager/docs/creating-managing-organization)
- [Migrating projects to org](https://cloud.google.com/resource-manager/docs/migrating-projects-billing)
- [Migrating projects from org](https://cloud.google.com/resource-manager/docs/project-migration)
- [GSuite and Cloud Identity](https://cloud.google.com/identity)
- [Enforce MFA login](https://cloud.google.com/identity/solutions/enforce-mfa)
- [Service account keys best practices](https://medium.com/@jryancanty/stop-downloading-google-cloud-service-account-keys-1811d44a97d9)
- [Log exports for compliance](https://cloud.google.com/solutions/exporting-stackdriver-logging-for-compliance-requirements)
- [Log exclusion filters](https://cloud.google.com/logging/docs/exclusions)
- [Centralize logs across projects](https://blog.doit-intl.com/centralize-logs-from-multiple-projects-on-google-cloud-platform-79aa7256ed0a)
- [Storage object lifecycles](https://cloud.google.com/storage/docs/lifecycle)
- [Monitoring and workspaces](https://cloud.google.com/monitoring/workspaces)
- [Request Annotation with logging](https://medium.com/google-cloud/request-annotation-with-cloud-audit-logging-and-monitoring-on-gcp-ce8e8671c086) 
- [Service monitoring (SLO/SLI)](https://cloud.google.com/service-monitoring)
- [Disaster recovery](https://cloud.google.com/solutions/dr-scenarios-planning-guide)
- [Velero Kubernetes backups](https://blog.doit-intl.com/google-kubernetes-engine-cluster-migration-with-velero-4a140b018f32)
- [Project liens](https://cloud.google.com/resource-manager/docs/project-liens)
- [Labeling best practices](https://blog.doit-intl.com/google-cloud-platform-resource-labeling-best-practices-66fded7ba57)
- [Billing data exports](https://cloud.google.com/billing/docs/how-to/export-data-bigquery)
- [VPC service controls](https://cloud.google.com/vpc-service-controls)
- [Data loss prevention](https://cloud.google.com/dlp)
- [Remove PII from logs](https://polleyg.dev/posts/bigquery-new-tables-dlp/)
- [Compliance manager and audit reports](https://cloud.google.com/security/compliance/compliance-reports-manager)
- [Setting up budget alerts](https://cloud.google.com/billing/docs/how-to/budgets)
- [Budget alert notifications](https://cloud.google.com/billing/docs/how-to/notify/)
