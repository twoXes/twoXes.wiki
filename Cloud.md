[Saving $7M not being on the Cloud](https://world.hey.com/dhh/we-stand-to-save-7m-over-five-years-from-our-cloud-exit-53996caa)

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
* Backup and Restore
  *  mitigate against regional disaster by replicating data to another region
  * mitigate lack of redundency for workloads deployed to a single AZ. 
  * use IaC to restore workload in recovery region to meet RTO.
* Pilot Light
  * you replicate your data from one Region to another and provision a copy of your core workload infrastructure. 
  * Resources required to support data replication and backup, such as databases and object storage, are always on. 
  * Other elements, such as application servers, are loaded with application code and configurations, but are "switched off" and are only used during testing or when disaster recovery failover is invoked
* Warm Standby
  * ensuring that there is a scaled down, but fully functional, copy of your production environment in another Region. 
  * This approach extends the pilot light concept and decreases the time to recovery because your workload is always-on in another Region.
* Multi-site Active/Active  
  * You can run your workload simultaneously in multiple Regions as part of a multi-site active/active or hot standby active/passive strategy. 
  * Multi-site active/active serves traffic from all regions to which it is deployed, whereas hot standby serves traffic only from a single region, and the other Region(s) are only used for disaster recovery. 
  * With a multi-site active/active approach, users are able to access your workload in any of the Regions in which it is deployed.
