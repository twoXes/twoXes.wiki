![image](https://user-images.githubusercontent.com/64801585/217550958-af98a561-4593-4c3b-a0fc-c35ac7816780.png)

![image](https://github.com/twoXes/twoXes/blob/main/img/cloudSecurity.png)

> Enterprise risk is coalescing around three critical areas: endpoints and cloud workloads, identity and data. - 2022 CrowdStrike Global Threat Report

> (Today) An active defense approach is mandatory...[source](https://github.com/PacktPublishing/Purple-Team-Strategies)

> Attackers think in graphs, defenders think in lists

> Most known cloud security incidents start with a misconfigured IAM or leaked credential (e.g., publicly exposed storage buckets and hardcoded credentials). [source](https://www.paloaltonetworks.com/apps/pan/public/downloadResource?pagePath=/content/pan/en_US/resources/research/executive-summary-unit-42-cloud-threat-report-volume-6)

> A leaked credential with excessive permissions could give attackers a key to the kingdom [source](https://www.paloaltonetworks.com/apps/pan/public/downloadResource?pagePath=/content/pan/en_US/resources/research/executive-summary-unit-42-cloud-threat-report-volume-6)

> Cloud security programs for organizations globally are still in their infancy when it comes to automating security controls...rapid cloud scale and complexity without automated security controls embedded across the entire development pipeline are a toxic combination. [source](https://federalnewsnetwork.com/wp-content/uploads/2021/05/1H21-CTR-full.pdf)

>  infrastructure as code (IaC) offers DevOps and security teams a predictable way to enforce security standards, this powerful
capability continues to go unharnessed...IaC templates, when consistently scanned for common security vulnerabilities,
help secure cloud infrastructure from development through production. [source](https://federalnewsnetwork.com/wp-content/uploads/2021/05/1H21-CTR-full.pdf)

[![Screen-Shot-2023-02-02-at-20-12-09.png](https://i.postimg.cc/gk504dRZ/Screen-Shot-2023-02-02-at-20-12-09.png)](https://postimg.cc/Yh6kq5dr)
Largest Increase by Cloud Security Incident Type Since 2021

> What's getting DevOps and security teams in trouble is the lack of automated security reviews. Just like application code,
IaC templates must be scanned for security issues every time they are created or updated. [source](https://federalnewsnetwork.com/wp-content/uploads/2021/05/1H21-CTR-full.pdf)

> 99% of the cloud users, roles, services, and resources (are) granted excessive permissions. If compromised, adversaries may leverage these...permissions to move laterally or vertically and expand the attack radius...There is a big gap between reality and the
principle of least privilege.... right-sizing permission policies
can be achieved with zero cost and performance hit. [source](https://www.paloaltonetworks.com/apps/pan/public/downloadResource?pagePath=/content/pan/en_US/resources/research/executive-summary-unit-42-cloud-threat-report-volume-6)

> 90% of identities are using less than 5% of permissions granted. [source](https://f.hubspotusercontent10.net/hubfs/4970311/SOCER/CloudKnox_State%20of%20Cloud%20Entitlements%20Report_2021.pdf)

> 62% Of all detections indexed by the CrowdStrike Security Cloud in the fourth quarter of 2021,  were malware-free - "living-off-the-land" with real hacked credentials.

> 60% of organizations worldwide allowed all network traffic into their cloud platforms [source](https://federalnewsnetwork.com/wp-content/uploads/2021/05/1H21-CTR-full.pdf)

>  58% of organizations worldwide exposed port 22. [source](https://federalnewsnetwork.com/wp-content/uploads/2021/05/1H21-CTR-full.pdf)

> 53% of cloud accounts allow weak password usage [source](https://federalnewsnetwork.com/wp-content/uploads/2021/05/1H21-CTR-full.pdf)

> 44% of cloud accounts allow password reuse. [source](https://federalnewsnetwork.com/wp-content/uploads/2021/05/1H21-CTR-full.pdf)

> “36% of data breaches started with a phishing emailv- Verizon 2021 Data Breach Investigations Report

> 28% of global cloud environments have a database receiving direct traffic from the internet. [source](https://federalnewsnetwork.com/wp-content/uploads/2021/05/1H21-CTR-full.pdf)

> (2022) platform as a service (PaaS)and serverless approaches rose 20%, while containerized cloud stayed stable. 


* **Purple teaming** - the act of developing highly skilled internal security teams and strong corporate security cultures
  * In purple teaming, a team of experts takes on the role of both the red team and the blue team with the intention of anticipating attacks
and addressing vulnerabilities and weaknesses before they can be exploited by malicious third parties. They know what a company’s digital
assets (the true value of every organization) are, where they are stored, and how to protect them by building better networks and systems.
  *  With a purple team in place, there is no longer any need to pay external consultants to run a prolonged penetration exercise against a company’s infrastructure, which could cost tens to hundreds of thousands of dollars.
  * It might be regarded more as a process (that engages red and blue together), as opposed to a unique team in its own right.
  * **Blue teaming** - the “white-hat” defenders—those who work on a systems-oriented approach, performing analyses of information systems to ensure security, identify security flaws, verify the effectiveness of security measures, and make sure that all security measures continue to be effective after implementation.
      * Often when you only have a blue team, the final report will be not entirely enacted upon due to - not having the people skills, not having the time, engaging in finger-pointing for weakness discoveries. External security reports are often viewed as a threat to perceived job competency so blue teams become defensive but in the wrong ways. 
      * The blue team must educate themselves around these TTPs, and build and configure their detection and response capability in-line with these known approaches. 
  * **Red teaming** - red teams, which are independent groups of professionals who challenge an organization to improve its effectiveness by assuming the role of adversary (attacker). Red teams use the same tools and techniques that real, malicious hackers use.
    * The red team should be conducting objectives-based assessments that mimic known and quantifiable threat actors. As part of this process, the threat actor’s Tactics, Techniques and Procedures (TTPs) should be known

Blue Team
---

* **Automate Entitlement Audits** 
  *  **Right-sizing permission policies** - achieved with zero cost and performance hit.
  * **Alter default CSP Iam policies** -there are two times more unused or excessive permissions within builtin CSP policies than in customer-created policies.

Threat Intelligence
---

**Advanced Persistent Threats**
- Often nation-state backed 
- Can be on a network for years without getting caught
- Will def be utilizing chatGPT family of models for attack support

* APT1 in [action video](https://youtu.be/mYaTCvA2VLQ) | [APT1 NYT Hack](https://youtu.be/88o-uifbJSE) - have a focus on private sector targets

![image](https://user-images.githubusercontent.com/64801585/217351957-1c97f48d-daa1-4d71-857a-b2a599c1523f.png)



**Private Sector Offensive Actors(PSOAs)**
- "hackers for hire"
- supplementing government capabilities 

**Hactivists** 

Breeches
---
- [Okta](https://www.channelfutures.com/security/okta-confirms-another-breach-this-time-source-code-stolen#:~:text=Okta%20has%20acknowledged%20a%20breach,code%20repositories%2C%E2%80%9D%20it%20said.) - [3x breeched](https://www.spiceworks.com/it-security/data-security/news/okta-source-code-breach/) in 2022 once via Github.

Identify First Security
---

> Access is the gateway to the crown jewels of an organization. Access controls form an important line of defense to protect these assets against inappropriate access. It is essential to address the principle of least privilege and separation of duties while granting the minimum required access only when it is needed. [source](https://www2.deloitte.com/content/dam/Deloitte/us/Documents/risk/us-cloud-and-identity-and-access-management.pdf)

Identity has replaced the network as the new perimeter. The legacy network perimeter model of security posited
that everyone inside the network should be trusted by right of them being inside the perimeter. 

This lead to [**Zero Trust**](https://csrc.nist.gov/publications/detail/sp/800-207/final) - where we assume that the bad guys are already inside the network perimeter and put in place controls to limit their ability to do damage while continuously working to detect them. But... in the cloud, organizations are no longer in control of the network. 

Now that the network’s role in controlling access has been replaced by identity, we need to think about how we utilize those identities in the securest way possible — implementing the
same principles that set forth for Zero Trust, but now focused on identity instead of the network. Initial steps to Identity First Security:
1. MFA everywhere
2. Strict password policies 
3. Map identities and assets 
4. Identify your crown jewels 
5. Periodic access reviews 
6. Restrict external asset exposure

Identity First Security has led to **Cloud Infrastructure Entitlement Management** which offers:
* **Accounts and Entitlement Discovery** 
  * Continuous, event-based discovery, identification and tracking of all identity types
  * Analyzing all access policies
  * Discovery of any federated and native cloud identities, including those from CSP accounts, identity providers, and traditional directories, e.g., Active Directory
* **Cross-cloud Entitlements Correlation** - towards a unified access model 
* **Entitlements Visualization** 
* **Entitlements Optimization** 
* **Entitlements Protection** - detect changes within all managed cloud infrastructure environments and to remediate changes made outside of policy
* **Entitlements Detection** - The analysis process should detect changes made outside of sanctioned processes or changes that are deemed anomalous due to external factors, are atypical, or considered high-risk
* **Entitlements Remediation** - automated & as decision support with policy recommendations 

**Least Privilege Best Practices**
- Least privilege as default posture 
- combine with separation of duties 
- limit number of admin accounts to as few as possible 
- review logs all the time (daily if feasible) (use automation)
- regularly reeevaluate accounts and privileges (monthly or minimum quarterly)  avoid privilege creep 
- time limited privileges 

Secrets (Keys Open Doors)
---

>  If an IT infrastructure does not include a sufficiently reliable management of key information then, having taken possession of it, an attacker may also gain access to the stored information, user accounts, their associated information and any databases [sources](https://arxiv.org/pdf/2109.09905.pdf)

A cryptographic Key Management System (KMS) is a centralized system that provides:
* key generation
* key storage 
* key distribution
* key automatic expiration
* key updating
* key replacement
* key backup 
* key revocation

A Key Management System is used to centrally distribute and store all keys used by an organization and may take various forms, ranging from free small applications that run on conventional computer equipment to complex hardware solutions. 

Simple, open source solutions often rely on a regular database server for storage that stores keys encrypted in the database. 

However, due to the importance of the key management system, an appropriately designed system should include a hardware security module for
key processing.

Typical components of a KMS: 
* KMS Server - the central part of the system, where the actual key management takes place; this module is also responsible for the all operation related to the encryption key lifecycle, from generation, then activation, expiration and then destruction, as well as the key allocation against targets
* KMS Client - provides a graphical user interface for users to manage and operate the KMS server - essential for good UX.
* Hardware Security Module (HSM) - ensure the quality of keys generated and the protection of these keys while in storage or in transit, also performing security-related cryptographic operations such as encryption,
hashing, digital signing, and Message Authentication Codes (MAC) and ensuring that keys are never present in unencrypted form in server memory or client machines 
* Database - stores all data

Secrets are *"anything that gives us access to a system or allows us to authenticate or authorize ourself"*.

Secrets are all over the place - [secret sprawl](https://www.hashicorp.com/resources/what-is-secret-sprawl-why-is-it-harmful). Secret sprawl is due to a lack of visibility and a lack of control. Secrets management is the attempt to solve these problems. 

Secrets management **centralizes secrets** so that sprawl is under control. Instead of secrets in different systems/tools, secrets all in one place.

- [GCP Cloud Key Management](https://cloud.google.com/security-key-management)
- [HashiCorp Vault](https://www.vaultproject.io/)
- [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/basic-concepts)
- [AWS KMS](https://aws.amazon.com/kms/)
- [CyberArk Conjur](https://www.conjur.org/)


**Hashicorp Vault**

Vault allows you to centrally manage and securely store secrets across on-premises infrastructure and the cloud using a single system. Vault, running as a centralized service, enables IT teams and organizations to provide secrets management and data encryption services across large fleets of applications and engineering teams, all while globally managing policies and delivering consistent security through a single workflow.

* Vault API exposes cryptographic operations for developers to secure sensitive data without exposing encryption keys. 
* Vault can act as a certificate authority, providing dynamic short-lived certificates to secure communications with SSL/TLS. 
* Vault enables brokering identities between different platforms, such as Active Directory, AWS IAM, and LDAP into unified identities to allow applications to work across platform boundaries.
* Vault uses policies to codify how applications and users can authenticate, which secrets and operations they are authorized to use, and how auditing should be performed.
* With dynamic secrets, the attack surface can be mitigated with single-use or short TTL. 
* Using Vault as a basis for encryption solves difficult problems faced by security teams such as certificate and key rotation. Vault enables centralized key management to simplify encrypting data in transit and at rest across clouds and datacenters. This helps reduce costs around expensive Hardware Security Modules (HSM) and increases productivity with consistent security workflows and cryptographic standards across the organization.

HCP Vault, the managed service SaaS offering is currently only on AWS and for the regions:
* Oregon (us-west-2)
* Virginia (us-east-1)
* Dublin (eu-west-1)
* London (eu-west-2)
* Frankfurt (eu-central-1)
* Singapore (ap-southeast-1) 
* Sydney (ap-southeast-2)

Hashicorp Enterprise/Open Source are both self managed.



![image](https://user-images.githubusercontent.com/64801585/218635546-c30d9e1b-230b-4a3b-a174-02f60cb2ced5.png)


![image](https://user-images.githubusercontent.com/64801585/218632085-1bffe4c3-5d56-45d3-ba7c-1e720bad96a6.png)
Hashicorp:  Operating Model for Identity-based Security and Secrets Management.


![image](https://user-images.githubusercontent.com/64801585/218632271-f8cf28e8-c7d7-4ec5-993c-78ad8d42af33.png)
Hashicorp: Static to Dynamic infrastructure at the secrets management layer.



[GCP Secrets Manager](https://cloud.google.com/secret-manager)

Shift-Left(Security as Code) 
---

![image](https://user-images.githubusercontent.com/64801585/216858792-fcc7025c-f4d2-4c07-b6e9-097a23319b5a.png)

![image](https://www.mckinsey.com/~/media/mckinsey/business%20functions/mckinsey%20digital/our%20insights/security%20as%20code%20the%20best%20path%20to%20securing%20cloud%20applications%20and%20systems/svg-security-as-code-exhibit-3.svgz)

Application Authentication 
---

**SAML**
* **Identity Provider** — Performs authentication and passes the user’s identity and authorization level to the service provider.
* **Service Provider** — Trusts the identity provider and authorizes the given user to access the requested resource.
* SAML provides a single point of authentication, which happens at a secure IdP. Avoiding credentials replication (shadow accounts) and synchronization, SAML reduces the points of attack for identity theft.

**OpenID Connect/OAuth**

**LDAP**

![image](https://user-images.githubusercontent.com/64801585/217286878-9423ce1c-dd9c-43ae-b0b8-5df76fdc862e.png)



- **Penetration tester** - performs a security assessment of an organization’s computer network. A penetration tester will often work alone and is not expected to perform the same in-depth attack as a red team would.
- **Principle of Least Privilege** - 
- **Risk** - the likelihood/probability of a threat exploiting a vulnerability in an asset -
- **Security posture** is how organizations rate the effectiveness of their cloud security efforts.
- **Security friction** is the degree to which organizations believe cloud security supports or limits their
operations.
- **Tactics, Techniques and Procedures (TTP)** - The behavior of an actor. A tactic is the highest-level description of this behavior, while techniques give a more detailed description of behavior in the context of a tactic, and procedures an even lower-level, highly detailed description in the context of a technique. [NIST source](https://csrc.nist.gov/glossary/term/tactics_techniques_and_procedures)
* **Threat** - an agent or event that could exploit a weakness (vulnerability), where successful exploitation will result in an impact on an asset.
- **Zero Day** - a highly sensitive vulnerability unknown to the product developer and exploited before any available patch has been issued.
- **Zero Trust** 

> Zero trust (ZT) provides a collection of concepts and ideas designed to minimize
uncertainty in enforcing accurate, least privilege per-request access decisions in
information systems and services in the face of a network viewed as compromised. 

> Zero trust architecture (ZTA) is an enterprise’s cybersecurity plan that utilizes zero trust
concepts and encompasses component relationships, workflow planning, and access
policies. 

> Therefore, a zero trust enterprise is the network infrastructure (physical and
virtual) and operational policies that are in place for an enterprise as a product of a zero
trust architecture plan.

Zero trust security models assume that an attacker is present in the environment and that an enterprise-owned environment is no
different—or no more trustworthy—than any nonenterprise-owned environment.

Zero trust requires continual analysis, evaluation of risk to assets/business-functions and mitigation. 

These protections usually involve minimizing access to resources (such as data and compute resources and applications/services) to only those subjects and assets identified as needing access as well as continually authenticating and authorizing the identity and security
posture of each access request.

A zero-trust architecture is designed to prevent data breaches and limit internal lateral movement.

**Zero Trust Principles** 
1. All data sources and computing services are considered resources.
2. All communication is secured regardless of network location.
3. Access to individual enterprise resources is granted on a per-session basis.
4. Access to resources is determined by dynamic policy...
5. The enterprise monitors and measures the integrity and security posture of all owned and associated assets.
6. All resource authentication and authorization are dynamic and strictly enforced before access is allowed.
7. The enterprise collects as much information as possible about the current state of assets, network infrastructure and communications and uses it to improve its security posture.

**Zero Trust Network Assumptions**
1. The entire enterprise private network is not considered an implicit trust zone.
2. Devices on the network may not be owned or configurable by the enterprise.
3. No resource is inherently trusted.
4. Not all enterprise resources are on enterprise-owned infrastructure.
5. Remote enterprise subjects and assets cannot fully trust their local network connection.
6. Assets and workflows moving between enterprise and nonenterprise infrastructure should have a consistent security policy and posture.

PenTesting (GCP)
---

> If you plan to evaluate the security of your Cloud Platform infrastructure with penetration testing, you are not required to contact us. You will have to abide by the Cloud Platform[ Acceptable Use Policy](https://cloud.google.com/terms/aup) and[ Terms of Service](https://cloud.google.com/terms/) and ensure that your tests only affect your projects (and not other customers’ applications).

[GCP Privilege Escalation Tutorial](https://about.gitlab.com/blog/2020/02/12/plundering-gcp-escalating-privileges-in-google-cloud-platform/)

Tools
---

- [Vectr](https://vectr.io/) | [code](https://github.com/SecurityRiskAdvisors/VECTR) - open source purple teaming tool
- [Mitre Caldera](https://caldera.mitre.org/) | [code](https://github.com/mitre/caldera) - open source Automated Adversary Emulation Platform
- [Open Policy Agent](https://www.openpolicyagent.org/)
- [Terraform Compliance](https://github.com/terraform-compliance/cli)
- [Forsetti](https://github.com/forseti-security/forseti-security) - became google [security command center](https://cloud.google.com/security-command-center) 
- [Checkov](https://github.com/bridgecrewio/checkov) - static code analysis for IaC
- [CloudFox](https://github.com/BishopFox/cloudfox)
- [TerraScan](https://github.com/tenable/terrascan) - terraform scanning 
- [TF Sec](https://github.com/aquasecurity/tfsec) - terraform scanning from aqua security 
- [Falco](https://github.com/falcosecurity/falco) - container security scanning 
- [Cloud Custodian](https://github.com/cloud-custodian/cloud-custodian) - rules engine for cloud security & cost 
- [K8s Goat](https://madhuakula.com/kubernetes-goat/docs/) | [Docs](https://madhuakula.com/kubernetes-goat/docs/) - "Vulnerable by Design" cluster environment to learn and practice Kubernetes security
- [CloudSpoit](https://github.com/aquasecurity/cloudsploit) 
- [Wazuh](https://github.com/wazuh/wazuh)
- [Pacu](https://github.com/RhinoSecurityLabs/pacu) - exploitation framework specific to AWS 
- [CloudList](https://github.com/projectdiscovery/cloudlist) - list assets from multiple CSP
- [Security Monkey](https://github.com/Netflix/security_monkey) - archived by netflix and not-maintained 
- [Recon-ng](https://github.com/lanmaster53/recon-ng/wiki/Getting-Started) - reconaissance framework included in Kali Linux
- [Cortex Xsoar Scripts](https://github.com/demisto/content)
- [AirIam](https://www.paloaltonetworks.com/prisma/cloud/cloud-infrastructure-entitlement-mgmt) - scans AWS IAM activity and creates a new template that gives every user or process the exact set of permissions it uses.

Products 
---

**Cloud Infrastructure Entitlement Management (CIEM)**
- [Prisma Cloud CIEM](https://www.paloaltonetworks.com/prisma/cloud/cloud-infrastructure-entitlement-mgmt)

**Auth** 
- [Auth0](https://auth0.com/) - [acquired](https://auth0.com/blog/okta-acquisition-announcement/) by Okta. 


DataSets
---

- [LogHub](https://github.com/logpai/loghub) - github collection of system log datasets for log analysis research 

Links
---

- [Crowdstrike Adversary Universe](https://adversary.crowdstrike.com/en-US/) 
- [Exploit Database](https://www.exploit-db.com/)
- [OSV Dev](https://osv.dev/) - distributed vulnerability database
- [12 Risks for Serverless Applications](https://cloudsecurityalliance.org/blog/2019/02/11/critical-risks-serverless-applications/)
- OWASP [Cloud Native Application Security Top 10](https://owasp.org/www-project-cloud-native-application-security-top-10/)
- OWASP [Top Ten Application Security Risks](https://owasp.org/www-project-top-ten/)

![image](https://user-images.githubusercontent.com/64801585/217550958-af98a561-4593-4c3b-a0fc-c35ac7816780.png)


# Confidential Computing Cloud

There is a secret operating system [watching you](https://www.zdnet.com/article/minix-intels-hidden-in-chip-operating-system/). 

 What is Confidential Compute
---

> By providing security though the lowest layers of hardware, with a minimum of dependencies, it is possible to remove the operating system and device driver vendors, platform and peripheral vendors, and service providers and their admins, from the list of required trusted parties, thereby reducing exposure to potential compromise at any point in the system lifecycle. [Confidential Computing Consortium](https://confidentialcomputing.io/)

> With these increased protections for data-in-use, new use cases become more realistic, e.g. multi-party computations in financial and/or regulated industries or machine learning at the edge, where the data being operated needs protecting from the processing environment owner itself. [Confidential Computing Consortium](https://confidentialcomputing.io/)

Confidential Computing provides end-to-end data protection at-rest, in-transit, and in-use. Data and algorithm are protected in a hardware enclave during processing. 


**Trust**
---

> At the lowest level, in hardware, trust is gained by having reliable root-of-trust flows that guarantee that systems are booted into known and valid states, from trusted read-only images (possibly signed by a known and trusted provider).  Moreover, for isolates, the hardware, in tandem with firmware, must provide services that enable the measurement and cryptographic authentication of their initial contents and state. (2021, ARM)

> In the case of software, trust is enabled by source code which is: i) available and auditable, ii) built into binaries with bit-exact reproducibility, iii) signed by a trusted party, iv) formally verified, v) equipped with verifiable certificates (e.g. in the form of a proof witness). (2021, ARM)

Static trust is measured only once before deployment

**Dynamic trust** is constantly measured throughout the lifecycle, based on the present state of the running system. 


Trusted Execution Environments
---

> Trusted Execution Environment (TEE) is a tamper resistant processing environment that runs on a separation kernel. It guarantees the authenticity of the executed code, the integrity of the runtime states (e.g. CPU registers, memory and sensitive I/O), and the confidentiality of its code, data and runtime states stored on a persistent memory. In addition, it shall be able to provide remote attestation that proves its trustworthiness for third-parties...Attacks performed by exploiting backdoor security flaws are not possible.

> Existing commercial implementations of enclaves like Intel’s SGX lack transparency on formal correctness guarantees and higher level security properties such as confidentiality and integrity. - (2022, [Verifying RISC-V Physical Memory Protection](https://arxiv.org/pdf/2211.02179.pdf))

If you cannot see the code, can you trust the execution? Can closed source really be confidential with the controversial [Intel Minix OS](https://itsfoss.com/fact-intel-minix-case/) as just one example of the obfuscation engaged in by chip makers.

Confidential Computing leverages Trusted Execution Environments. A TEE is a secure area within a processor that runs an isolated environment parrallel to the OS. 

A TEE is defined as assuring:
* **Data confidentiality**: Unauthorized entities cannot view data while it is in use within the TEE.
* **Data integrity**: Unauthorized entities cannot add, remove, or alter data while it is in use within the TEE.
* **Code integrity**: Unauthorized entities cannot add, remove, or alter code executing in the TEE.

TEE may also provide:
* code confidentiality (example an algo that is IP)
* authentication 
* code trusting 

ARM
---

>  Once the capability of delegating computations safely to untrusted third-parties is developed, it no longer really matters, from a privacy point-of-view, where compute happens. (2021, ARM)

> Establishing trust in the hardware and software that underlies strong isolation technology is a foundational aspect in delivering on the promises of Confidential Compute. (2021, ARM)

[ARM Confidential Compute Architecture](https://www.arm.com/architecture/security-features/arm-confidential-compute-architecture) (ARM CCA)

[Realm Management Extenstion](https://developer.arm.com/documentation/den0126/0100/Overview) -  A Realm is an isolate protected from privileged—and other non-privileged, but unrelated—software surrounding it, including the operating system, hypervisor, and TrustZone firmware. An untrusted operating system manages the memory and CPU resources of a Realm but cannot access nor interfere with its content or state.

Intel SGX
---

[SGX Step](https://github.com/jovanbulck/sgx-step)

[Intel TDE](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-trust-domain-extensions.html) - Trust Domain Extention 


[AWS Nitro Enclaves](https://docs.aws.amazon.com/enclaves/latest/user/nitro-enclave.html#nitro-enclave-reqs)
---

[Confidential Computing: An AWS Perspective](https://aws.amazon.com/blogs/security/confidential-computing-an-aws-perspective/)

* Uses "Enclave Image File" (.EIF) format
* Provide only secure local socket connectivity with their parent instance - vsock socket 
* No persistent storage
* No interactive access 
* No external networking 
* Attestation feature, which allows you to verify an enclave's identity and ensure that only authorized code is running inside it
* Integrated with the AWS Key Management Service
* No additional charges for using Nitro Enclaves. Billed standard charges for the Amazon EC2 instance
* Uses [Nitro Enclave CLI](https://docs.aws.amazon.com/enclaves/latest/user/nitro-enclave-cli.html)
* Enclave application has two components 
  * application that runs on parent instance
  * application that runs inside the enclave 
* AWS Enclave Developer [AMI](https://aws.amazon.com/marketplace/pp/prodview-37z6ersmwouq2)

> Using the Nitro Enclaves SDK, an enclave can request a signed attestation document from the Nitro Hypervisor that includes its unique measurements. This document can be attached to requests from the enclave to an external service. The external service can validate the measurements included in the attestation document against the values in the access policy to determine whether to grant the enclave access to the requested operation.

[GCP Confidential Computing](https://cloud.google.com/confidential-computing)
---

[GCP Confidential VM](https://cloud.google.com/compute/confidential-vm/docs/about-cvm)

* Confidential VM is a type of Compute Engine VM
* Confidential VM runs on hosts with AMD EPYC processors which feature - [AMD Secure Encrypted Virtualization (SEV)](https://developer.amd.com/sev/)
  * How does AMD Platform Security Processor [AMD Secure Technology(p. 157)](https://www.amd.com/system/files/TechDocs/52740_16h_Models_30h-3Fh_BKDG.pdf) effect real security?   
* Use [Virtual Trusted Platform Module](https://trustedcomputinggroup.org/resource/trusted-platform-module-tpm-summary/) Attestation. 

GPU Trusted Execution Environments 
---

[NVIDIA H100](https://resources.nvidia.com/en-us-tensor-core)

* **Secure boot** - set of hardware/software ensuring GPU started from 
known secure state permitting only authenticated firmware and microcode authored by NVIDIA to run while GPU booting.
* **Measured boot** - process for collecting, securely storing, and reporting characteristics of boot process determining GPU’s secure state. 
* **Attestation and verification** - are the means of comparing measurements to reference values to ensure that the device is an expected secure state.

Full VM/GPU TEE created by: 

* **On-Die Root of Trust (RoT)** - before OS -> GPU communication, GPU uses ROT to confirm firmware authenticity 
* **Device Attestation** - authenticate NVIDIA GPU with CC enabled & trusted firmware/hardware configuration
* **ES-GCM 256** - CPU <-> GPU data transfers encrypted using hardware AWS256-GCM FIPS 140-3 level 2.

No CUDA application code changes are required to use the NVIDIA confidential computing technology

WebAssembly Confidential Compute
--- 

ARM has collaborated with the Veracruz project which is based in Web Assembly. 

[VeraCruz](https://veracruz-project.com/) | [Code](https://github.com/veracruz-project/veracruz) 

* "Veracruz’s platform abstraction also means it is an effective way of deploying computations across a host of different isolation technologies, and makes Veracruz a central pillar in realizing our vision: providing both a means for a group of mutually mistrusting individuals to collaborate, and a substrate through which computations can be safely moved around: write once, isolate anywhere." 
* Veracruz aims to support similar use-cases to Advanced Cryptographic techniques, like homomorphic encryption, functional encryption, and secure multi-party computations, but uses a mixture of strong containerization technology, remote attestation, and transport layer security protocols — instead of pure cryptography — to affect these computations.
* Currently creates a Docker dev image on AWS Nitro or Linux with no trusted execution environment. 
 
[Enarx - Confidential Computing in WebAssembly](https://enarx.dev/)

> Enarx aims to minimize the trust relationships required when executing applications, meaning that the only components which need to be trusted are: the CPU and associated firmware, the workload itself, and the Enarx middleware, which is fully open source and auditable. 

**the problem with "trusting the CPU + firmware" are - what if you can't trust the CPU and firmware - ala the secret operating system to which you have no access**

* provides a WebAssembly runtime, based on [wasmtime](https://github.com/bytecodealliance/wasmtime)
* designed to work across silicon architectures transparently to the user

Risc V Confidential Compute 
---

- [Keystone TEE Open Framework for RISC V](https://keystone-enclave.org/)
- [Alibaba Risc V Dev Chip Platform w/ GlobalPlatform Standard (TEE) security certification](https://www.computerweekly.com/news/252524139/Alibaba-Cloud-unveils-RISC-V-chip-development-platform)
- [RISC Zero](https://www.risczero.com/) | :keyboard: [code](https://github.com/risc0/risc0) - The RISC Zero zeroKnowledgeVirtualMachine (zkVM) emulates a small RISC-V computer, allowing it to run arbitrary code in any language, so long as a compiler toolchain exists that targets RISC-V. One party (the prover) to convince another party (the verifier) that something is true without revealing all the details.
- [GoTee](https://github.com/usbarmory/GoTEE) - Extend Go language to allow execution of a goroutine within an enclave, to use low-overhead channels to communicate between the trusted and untrusted environments, and to rely on a compiler to automatically extract the secure code and data. Achieves a 5.2x throughput, and a 2.3x latency improvement over the Intel SGX SDK

- [Confidential Computing Consortium](https://confidentialcomputing.io/)
- [Open Titan](https://opentitan.org/) - open source reference design and integration guidelines for silicon root of trust 
- [Free and Open Source Silicon Foundation](https://www.fossi-foundation.org/)
- [lowRisc](https://lowrisc.org/) - Non-profit steward of Open Titan 
- [GlobalPlatform TEE Committee](https://globalplatform.org/technical-committees/trusted-execution-environment-tee-committee/)
- [Keylime](https://keylime.dev/) | :keyboard: [github](https://github.com/keylime/keylime) | :crab: [rust official keylime agent](https://github.com/keylime/rust-keylime) - Open Source remote boot attestation and runtime integrity measurement
