
[Cloud Native](https://www.capitalone.com/software/blog/what-is-cloud-native/) 
---

> "Cloud native infrastructure is infrastructure that is hidden behind useful abstractions, controlled by APIs, managed by software, and has the purpose of running applications. Running infrastructure with these traits gives rise to a new pattern for managing that infrastructure in a scalable, efficient way." 


A cloud native application is engineered to run on a platform and is designed for: 
* **Resiliency**  
  * Embraces failures instead of trying to prevent them; it takes advantage of the dynamic nature of running on a platform.  
  * Resilience (roughly synonymous with fault tolerance) is a measure of how well a system withstands and recovers from errors and faults. A system can be considered resilient if it can continue operating correctly—possibly at a reduced level—rather than failing completely when some part of the system fails. Capital One 
* **Agility** allows for fast deployments and quick iterations.  
* **Operability** adds control of application life cycles from inside the application instead of relying on external processes and monitors.  
* **Observability** provides information to answer questions about application state.

MulitCloud
---
* **Workflow portability** -  developers have one workflow with cloud-independent DevOps processes and frameworks for making deployment decisions.  
* **Application portability** -  applications can run on any cloud + cloud-specific services are abstracted. Application portability is hard to attain because it requires engineering interfaces as abstractions. It also leaves organizations using only the features that are common to all clouds so they miss out on any specialty capabilities that could improve their processes. 
* **DR portability** - applications can fail over to another cloud with limited downtime. 
** Workload portability** - organizations shift application workloads between multiple clouds dynamically (for example: autoscaling servers for background jobs). 
* **Data portability** - lets users take their data from a service and transfer or “port” it elsewhere, typically through an API.
  * **Data Gravity** Data and applications are naturally attracted to each other, primarily because the closer apps are to data, the more they can avoid latency and increase throughput...As datasets grow larger (and gain more “gravity”) they pull more applications, services and processing power into their orbit...as you amass more data in one cloud, and more of your apps and services rely on that data, it becomes increasingly difficult, not to mention costly, to move that data to another cloud. It’s a vicious cycle that can impede companies from effectively operating a distributed architecture across multiple clouds.  

Cloud SaaS Products
---

Multi-tenant Cloud SaaS products require a deep strategy for: 
* onboarding
* tenant isolation
* data partitioning
* tenant deployment pipeline
* observability

# [Tenant Isolation](https://d1.awsstatic.com/whitepapers/saas-tenant-isolation-strategies.pdf)

Enables SaaS providers to reassure customers that—even in a multi-tenant environment - their resources cannot be accessed by other tenants.

The strategies and approaches to achieving this isolation are not universal.

AWS tenet isolation principles:
* Isolation is not optional 
* Authentication and authorization are not equal to isolation 
* Isolation enforcement should not be left to service developers
* If there’s not out-of-the box isolation solution, you may have to build it yourself 
* Isolation is not a resource-level construct
* Domains may impose specific isolation requirements

Silo Isolation
--- 

**Pros**
* **Supporting challenging compliance models** - dedicated model fits regulated industries 
*  **No noisy neighbor concerns** - no customers with potential of having their workloads impacted by the activity
of other tenants using the system
*  **Tenant cost tracking** - coarse-grained nature of the silo model provides us with a simple way to capture
and associate infrastructure costs with each tenant.
* **Limited blast radius** –  any failures that occur within a given tenant’s environment will likely be constrained to that environment.

**Cons**
* **Scaling issues** 
* **Costs** - with every tenant running in its own environment, we’re missing much of
the cost efficiency that is traditionally associated with SaaS solutions
* **Agility** - the highly decentralized nature of the silo model adds
complexity that impacts your ability to easily manage, operate, and support your
tenants
* **Onboarding automation** - The provisioning
of a new tenant will require the provisioning of new infrastructure and, potentially,
the configuration of new account limits. These added moving parts introduce
overhead that introduces additional dimensions of complexity into the overall
onboarding automation, enabling you to focus less time on your customers.
* **Decentralized management and monitoring** - While there are mechanisms that will enable you
to create an aggregate view of your tenants, the effort and energy needed to
build and manage this experience is more complex in a siloed model.


Pool Isolation
---

the efficiency, agility, and cost benefits of being able to have their tenants share some or all
of their underlying infrastructure.

even though this is a more challenging environment to isolation—
you cannot use this as a rationale to relax the isolation requirements of your
environment. If anything, these shared model increases the chance for cross-tenant
access and, as such, it represents an area that requires you to be especially diligent
about ensuring that resources are isolated.


**Pros**
* Agility 
* Cost efficiency 
* Simplified management and operations 
* Innovation 

**Cons** 
* Noisy neighbor
* Tenant cost tracking 
* Blast radius 
* Compliance pushback

Bridge Model of Isolation
---

As you look at real application problems and
you decompose our systems into smaller services, you will often discover that your
solution will require a mix of the silo and pool models. This mixed model is what we
would refer to as a bridge model of isolation

your view of silo and pool will be much more granular for environments that are decomposed into a
collection of services that have varying isolation requirements.

Disaster Recovery (DR) 
---

* Recovery Time Objective (RTO) - acceptable delay between interuption and restoration
* Recovery Point Objective (RPO) - acceptable amount of time since last data recovery point (acceptable loss of data)

Disaster [recovery strategies](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html), ranging from lost cost and low complexity to high cost and high complexity.
* **Backup and Restore**
  *  mitigate against regional disaster by replicating data to another region
  * mitigate lack of redundency for workloads deployed to a single AZ. 
  * use IaC to restore workload in recovery region to meet RTO.
* **Pilot Light**
  * you replicate your data from one Region to another and provision a copy of your core workload infrastructure. 
  * Resources required to support data replication and backup, such as databases and object storage, are always on. 
  * Other elements, such as application servers, are loaded with application code and configurations, but are "switched off" and are only used during testing or when disaster recovery failover is invoked
* **Warm Standby**
  * ensuring that there is a scaled down, but fully functional, copy of your production environment in another Region. 
  * This approach extends the pilot light concept and decreases the time to recovery because your workload is always-on in another Region.
* **Multi-site Active/Active**  
  * You can run your workload simultaneously in multiple Regions as part of a multi-site active/active or hot standby active/passive strategy. 
  * Multi-site active/active serves traffic from all regions to which it is deployed, whereas hot standby serves traffic only from a single region, and the other Region(s) are only used for disaster recovery. 
  * With a multi-site active/active approach, users are able to access your workload in any of the Regions in which it is deployed.

Links
---

[Saving $7M not being on the Cloud](https://world.hey.com/dhh/we-stand-to-save-7m-over-five-years-from-our-cloud-exit-53996caa)

