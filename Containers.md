# Kubernetes

* **Cluster** - 
  * A Kubernetes cluster consists of:
    * a set of **worker machines [nodes](https://kubernetes.io/docs/concepts/architecture/nodes/)** that run containerized applications. Every cluster has at least one worker node.
    * **Control plane nodes** that manage worker nodes. 
  * Clusters have limits: 
    * No more than 110 pods per node
    * No more than 5,000 nodes
    * No more than 150,000 total pods
    * No more than 300,000 total containers
* **Namespace** - isolate different workloads on the same cluster
* **Node** - VM/server. Nodes are the machines where containers managed by the cluster are run. 
* **Pods** - a group of one or more containers with shared storage, networking etc. Smallest unit in K8s. Usually running one application in multiple containers. 
* **Service** - static ip address & DNS name for a set of pods + and acts as a load balancer. Allows you to persist an IP address even if a pod dies. 

- It's important to keep in mind that Kubernetes is designed for sharing, and not for isolation and security.
 
Worker Node 
---

* **[kubelet](https://kubernetes.io/docs/concepts/overview/components/#kubelet)** 
    * runs on each node in the cluster
    * makes sure that containers are running in a pod
    * takes **PodSpecs** and ensures that the containers described in specs are running and healthy
    * communicating with the control plane, making sure containers are running as instructed by control plane
    * reports container status/data back to control plane. 
    * watches for pod changes 
    * configures container runtime to:
      * pull images 
      * create namespaces 
      * run containers 
![kubelet](https://github.com/twoXes/twoXes/blob/main/img/kubelet.png)
* **[container runtime](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)** 
  * not built into k8
  * can be any runtime supported - example - Podman, [docker](https://www.docker.com/) - until [version 1.2.0](https://kubernetes.io/blog/2020/12/02/dont-panic-kubernetes-and-docker/), [containerd](https://containerd.io/), [cri-o](https://cri-o.io/)
* **[kube-proxy](https://kubernetes.io/docs/concepts/overview/components/#kube-proxy)** - network proxy running on each node, providing networking between containers and services in the cluster, providing routing and filtering rules for ingress traffic to pods. 
  * These network rules allow network communication to your Pods from network sessions inside or outside of your cluster.
  * implements part of the [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/) concept.
  * In Kubernetes, a [Service](https://youtu.be/T4Z7visMM4E) is an abstraction which defines a logical set of Pods and a policy by which to access them (sometimes this pattern is called a micro-service)
  * With Kubernetes you don't need to modify your application to use an unfamiliar service discovery mechanism. Kuebernetes can: 
    * gives Pods their own IP addresses 
    * give a single DNS name for a set of Pods
    * load-balance across them
* **IpTables**
* **Pods**

Control Plane Node
---
* **[kube-apiserver](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/)** - serves the k8s api which is the interface to the control plane. 
  * Exposes the Kubernetes API.The resources available to those applications
  * The policies around how those applications behave, such as restart policies, upgrades, and fault-tolerance
  * Designed to scale horizontally—that is, it scales by deploying more instances. 
  * You can run several instances of kube-apiserver and balance traffic between those instances.
    * services REST operations 
    * provides the frontend to the cluster's shared state through which all other components interact.
* **[etcd](https://etcd.io/)** - storage for all data related to state of cluster.
* **[kube-scheduler](https://kubernetes.io/docs/concepts/overview/components/#kube-scheduler)** - selects available node in cluster to run container. Watches for newly created Pods with no assigned node, and selects a node for them to run on. Factors include:
  * individual and collective resource requirements
  * hardware/software/policy constraints
  * affinity and anti-affinity specifications
  * data locality
  * inter-workload interference
  * deadlines 
* **[kube-controller manager](https://kubernetes.io/docs/concepts/overview/components/#kube-controller-manager)** - manages the controllers that carry out automation tasks on k8 clusters, via loop it watches cluster state and changes current state to desired state.
  * runs controller processes
  * a control loop is a non-terminating loop that regulates the state of a system.
  * In Kubernetes, controllers are control loops that watch the state of your cluster, then make or request changes where needed.
  * Each controller tries to move the current cluster state closer to the desired state.
  * As a tenet of its design, Kubernetes uses lots of controllers that each manage a particular aspect of cluster state.
  * It's useful to have simple controllers rather than one, monolithic set of control loops that are interlinked.
  * Logically, each controller is a separate process, but to reduce complexity, they are all compiled into a single binary and run in a single process.
  * A controller tracks at least one Kubernetes resource type (object). 
    * These [objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/kubernetes-objects/#kubernetes-objects) have a spec field that represents the desired state. 
    * Kubernetes objects are persistent entities in the Kubernetes system
    * Kubernetes uses these entities to represent the state of your cluster.
    * The Kubernetes control plane continually and actively manages every object's actual state to match the desired state you supplied
    * Objects can describe:
      * What containerized applications are running (and on which nodes)
      * The resources available to those applications
      * The policies around how those applications behave, such as restart policies, upgrades, and fault-tolerance
      * A Kubernetes object is a "record of intent"--once you create the object, the Kubernetes system will constantly work to ensure that object exists.
      * By creating an object, you're effectively telling the Kubernetes system what you want your cluster's workload to look like; this is your cluster's desired state.
      * Almost every Kubernetes object includes two nested object fields that govern the object's configuration: 
        * **object spec** - a description of the characteristics you want the resource to have: its desired state.
        * **object status** - The status describes the current state of the object, supplied and updated by the Kubernetes system and its components.
* [cloud-controller manager](https://kubernetes.io/docs/concepts/overview/components/#cloud-controller-manager) - embeds cloud-specific control logic. 
  * lets you link your cluster into your cloud provider's API
  * separates out the components that interact with that cloud platform from components that just interact with your cluster.
  * only runs controllers that are specific to your cloud provider.
  * on-prem and local clusters do not have a cloud controller manager.
   * All in the kube system namespace

## Pods 

* Each Pod in a Kubernetes cluster has a unique IP address
  * each container runs on a different port 
  * containers talk to each other via localhost
* Each pod can have a shared storage volume attached 
  * all containers share same volume 
* When the last container dies, the pod dies 
  * when replacement pod is created, the pod will have an IP address assigned 
  * IP addresses are temporary for pods 

Taints & Tolerations
---

Taints and tolerations allow you to ensure that pods are not placed on inappropriate nodes. 

**Taints** are added to nodes. When you taint a node it will repel all pods except those that have a toleration for the taint. Most K8s distributions will automatically taint the master node so that one of the pods that manages the control plane is scheduled onto them. This ensures that master nodes are dedicated to run control plane pods.  A taint provide three effects: 
* **NoSchedule** - K8s scheduler will only allow scheduling pods that have tolerations for tainted nodes 
*  **PreferNoSchedule** - K8s scheduler will try to avoid scheduling pods that dont have toleration 
* **NoExecute** - K8s will evict running pods from nodes if pods dont have tolerations for tainted nodes. 

Tolerations are defined in the PodSpec. 

## Services 

* A Service in Kubernetes is an abstraction which defines a logical set of Pods and a policy by which to access them.
* The set of Pods targeted by a Service is usually determined by a label selector.
* Although each Pod has a unique IP address, those IPs are not exposed outside the cluster without a Service.

**Service types**

* ![ClusterIp](https://github.com/twoXes/twoXes/blob/main/img/clusterIp.png) (default) - Exposes the Service on an internal IP in the cluster. This type makes the Service only reachable from within the cluster. Randomly forward traffic to any podset with target port. Used for internal traffic.  External traffic will not reach the service
* NodePort - Exposes the Service on the same port of each selected Node in the cluster using NAT. Makes a Service accessible from outside the cluster using <NodeIP>:<NodePort>. Superset of ClusterIP.
* LoadBalancer - Creates an external load balancer in the current cloud (if supported) and assigns a fixed, external IP to the Service. Superset of NodePort.
* ExternalName - Maps the Service to the contents of the externalName field (e.g. foo.bar.example.com), by returning a CNAME record with its value. No proxying of any kind is set up. This type requires v1.7 or higher of kube-dns, or CoreDNS version 0.0.8 or higher.

A pod without a service will have a dynamic IP address. 
- allows you to set traffic policies to determine how ingress traffic is routed. Two types of traffic policies:
  * **External Traffic Policy** - how traffic from external sources is routed. Has two possibilities: 
    * Cluster - route external traffic to all ready endpoints 
    * Local - route external traffic only to ready local-node endpoints  
  * **Internal Traffic Policy** - how traffic from internal sources is routed 
    * Cluster - route internal traffic to all ready endpoints 
    * Local - route internal traffic only to ready local-node endpoints 

## Ingress 

Kubernetes ingress defines how traffic from the internet access internal K8s cluster services (via HTTP or HTTPS).  

Typically Ingress lists a set of routing rules within an Ingress resource which the controller uses to execute the rules. 

An ingress controller is responsible for fulfulling the Ingress, usually with a load balancer. 


## Namespaces 

K8s starts with 4 initial namespace: 
* **default** - where all pods and services run unless a namespace is specified 
* **kube-public** - for resources that are publicly visible and readable 
* **kube-system** - stores objects created by K8s system - usually not meant to be accessed. 
* **kube-node-lease - used to detect failures by sending heartbeats.

There are multiple categories in which K8s components can be namespaced. Some can only be in one namespace, others multiple, and components can never be in a namespace: 
* Single NameSpace K8s Component examples:
  * ConfigMaps
  * Secrets 
* Multi Namespace K8s Components examples: 
  * Services
  * Pods 
* Cluster Wide K8s component examples (cannot be in a namespace): 
  * Volumes
  * Nodes 

Namespaces are principal unit of security isolation & identity in Kubernetes control plane:
 
  * Enforce **Exclusivity** - every namespaced object may belong to only one namespace
    * 2 objects of different Kinds (for example, a Service and an Endpoint) may share same name
    * No two objects of same Kind may share same name within a namespace
  * Allow **Grouping**
    *  Exclusive grouping makes them a natural target for sets of related resources.
    * Example: namespaces are default target for various policies such as:
      *  Role Bindings
      *  Network Policies
      *  Extensions to Kubernetes, such as Istio policies.


[Hiearchal NameSpaces](https://github.com/kubernetes-sigs/multi-tenancy/blob/master/incubator/hnc/docs/user-guide/concepts.md#basic)
---

**Hiearchal NameSpace Controller**: 

    * Allows you to organize your namespaces into trees
    * Allows you to apply policies to those trees (or their subtrees)
    *  Including ability to create new namespaces within those trees.
    * Solves:
      * When you want many namespaces having similar policies applied to them:
        * Difficult Because Role Bindings operate at the level of individual namespaces, you will be forced to create such Role Bindings in each namespace individually, which can be tedious and error-prone.
      * When you might want to allow some teams to create namespaces themselves as isolation units for their own services. 
        * Difficult because namespace creation is a privileged cluster-level operation, and you typically want to control this privilege very closely.

*  every namespace may have either zero or one parent
* A namespace with no parents is known as a **root namespace**
*  all namespaces with the same parent are known as the children of that namespace
* Non-root namespaces may have children of their own; there is no hard limit to the number of levels of hierarchy
*  All namespaces that are descendants of a root namespace, along with the root itself, are called a **tree.**
* The set of all namespaces that descend from any namespace, along with that namespace, is called a **subtree**. 
* Namespaces without children are called **leaves.**
* The set of all trees in the cluster is known as **the forest of namespaces.**

Monitoring
---

Common monitoring in K8s:
* node health
* cluster cpu/memory capacity (Disk Pressure) 
* pod health checks 
* networking 
* application logs 
* Crash Loops

Security
---

> While IAM is used to authenticate individuals, it still relies on the native Kubernetes role-based access controls (RBACs) for management, which may need to be adjusted. A cluster's creator will automatically be granted master permissions in its RBAC configuration, as a result granting limitless administrative permissions. To prevent bad actors from taking advantage of these permissions, security teams should only enable this role for cluster creation and delete it after the configuration map is defined. [source](https://www.darkreading.com/attacks-breaches/combating-kubernetes-the-newest-iam-challenge-)

> Organizations should establish a creator role with the least access necessary to configure a cluster. Further, as stated above, since the role's only purpose is to set up the cluster, it should be deleted after the cluster is developed.

* Assign permissions at the namespace level. Use RoleBindings insteard of ClusterRoleBinding to give user rights only within specific namespaces.
* A Role sets permissions within a particular namespace. A ClusterRole is non-namespaced. To define a role cluster-wide, use a ClusterRole.

RBAC objects: 
* Role
* ClusterRole
* RoleBinding - grants the permissions defined in a role to a user or set of users. It holds a list of subjects (users, groups, service accounts), and a reference the role being granted
* ClusterRoleBinding - same as role binding but effects made cluster wide in all namespaces.  

# Links

- [KubeCTL commands docs](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands)
- [Kind](https://kind.sigs.k8s.io/) - for testing K8s 
- [MiniKube](https://minikube.sigs.k8s.io/docs/)
- [Micro K8s](https://microk8s.io/)
- [Learn k8s - how many clusters?](https://learnk8s.io/how-many-clusters)
- [K8 Rbac compromised for cryptominin](https://www.bleepingcomputer.com/news/security/kubernetes-rbac-abused-to-create-persistent-cluster-backdoors/)

# Commands 

* `kubectl get namespace`
* `kubectl get pod <podname> -o yaml > <outputfile.yaml>`
* `kubectl describe pod <name>`
* `kubectl logs <podname> -c <container-name>`
* `kubectl describe nodes | grep 'Name:\|Allocated' -A 5 | grep 'Name:\|cpu'` (see scheduled resource utilization) 
* `kubectl cluster-info`


# Helm

A Helm chart can either be an application or a library.
* **Application Chart** - collection of templates that can be packaged into versioned archives for deployment
* **Library Chart** - utilities for the chart developer. A dependency of application charts injected into the rendering pipeline. Do not define templates thus cannot be deployed  

Helm Charts are structured like this: 

```
mychart/
  Chart.yaml
  values.yaml
  charts/
  templates/
```

- The `templates/` directory is for template files. 
  * The templated directory contains all the Kubernetes manifest files that form an application. 
  * These manifest files can be templated to access values from values.yaml file.
  * When Helm evaluates a chart, it will send all of the files in the `templates/` directory through the template rendering engine. It then collects the results of those templates and sends them on to Kubernetes. 
- The `values.yaml` file contains the default values for a chart. These values may be overridden by users during helm install or helm upgrade
- The `Chart.yaml` file contains a description of the chart
- The `charts/` directory may contain other charts (which we call subcharts). 


```yaml 

# Example Chart.yaml file
apiVersion: The chart API version (required)
name: The name of the chart (required)
version: A SemVer 2 version (required)
kubeVersion: A SemVer range of compatible Kubernetes versions (optional)
description: A single-sentence description of this project (optional)
type: The type of the chart (optional)
keywords:
  - A list of keywords about this project (optional)
home: The URL of this projects home page (optional)
sources:
  - A list of URLs to source code for this project (optional)
dependencies: # A list of the chart requirements (optional)
  - name: The name of the chart (nginx)
    version: The version of the chart ("1.2.3")
    repository: (optional) The repository URL ("https://example.com/charts") or alias ("@repo-name")
    condition: (optional) A yaml path that resolves to a boolean, used for enabling/disabling charts (e.g. subchart1.enabled )
    tags: # (optional)
      - Tags can be used to group charts for enabling/disabling together
    import-values: # (optional)
      - ImportValues holds the mapping of source values to parent key to be imported. Each item can be a string or pair of child/parent sublist items.
    alias: (optional) Alias to be used for the chart. Useful when you have to add the same chart multiple times
maintainers: # (optional)
  - name: The maintainers name (required for each maintainer)
    email: The maintainers email (optional for each maintainer)
    url: A URL for the maintainer (optional for each maintainer)
icon: A URL to an SVG or PNG image to be used as an icon (optional).
appVersion: The version of the app that this contains (optional). Needn't be SemVer. Quotes recommended.
deprecated: Whether this chart is deprecated (optional, boolean)
annotations:
  example: A list of annotations keyed by name (optional).

```

![Template Directive](https://github.com/twoXes/twoXes/blob/main/img/templateDirective.png)

Commands
---

- `helm create mychart`
- `helm package mychart`
- `helm install mychart <directory>`
 

# Envoy 

Envoy is an L7/L4 proxy writtin in C++. 

Envoy's life of a request is: 
* A TCP connection from downstream is accepted by an Envoy Listener running on a [worker thread](https://www.envoyproxy.io/docs/envoy/v1.26.2/intro/arch_overview/intro/threading_model#arch-overview-threading) 
 * **[Listeners](https://www.envoyproxy.io/docs/envoy/v1.26.2/intro/arch_overview/listeners/listeners#arch-overview-listeners)** - listen on a port for downstream clients - the address and port Envoy proxy listens on is a listener. The types of listeners:  
  * [TCP](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/listeners/listeners#tcp)
  * [UDP](://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/listeners/listeners#tcp)
 * **Threading model**  - single process multi-threaded model 
  * each thread is bound to single connection - once a connection is accepted by a listener, the connection spends the rest of its lifetime bound to a single worker thread. 
  * no coordination between threads - threads do not know anything about what is happening with other threads.
  * a single primary thread controls coordination and a number of worker threads perform listening, filtering and forwarding. 
  * Envoy is generally 100% non-blocking. 
  * For most workloads the configured number of worker threads should be equal to the number of hardware threads on the machine. 
  * all worker threads independently attempt to accept connections on each listener and rely on the kernal to perform balancing between threads. 
     * [connection_balance_config](https://www.envoyproxy.io/docs/envoy/v1.26.2/api-v3/config/listener/v3/listener.proto#envoy-v3-api-field-config-listener-v3-listener-connection-balance-config) currently only applicable to TCP listeners. Default is to not attempt to balance active connecitons between worker threads. 

At L7 possible protocols are set in the `protocol.h` file:
* Http 1.0
* Http 1.1
* Http 2 
* Http 3 


* Anything in front of Envoy is downstream
  * request come from downstream
* Anything in back of Envoy is upstream 
  * responses come from upstream 

* **Clusters** are groups of hosts/endpoints. A cluster has a load balancing policy. 
* **Listeners** - listen on a port for downstream clients. **Network filters** are applied to listeners.
  * the address and port Envoy proxy listens on is a listener 
  * [TCP](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/listeners/listeners#tcp)
  * [UDP](://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/listeners/listeners#tcp)
* **Routes** - attached to listers are routes - a set of rules that map virtual hosts to clusters. 
* **Network Filters** map listeners to Clusters.
* **Connection Pool** each host in a cluster gets 1 or more connections pools. Each protocol gets a pool and are per worker threads. out
* **Threading model**  - single process multi-threaded model 
  * each thread is bound to single connection 
  * no coordination between threads - threads do not know anything about what is happening with other threads.

Envoy Supported Load Balancers
---



When a filter needs to acquire a connection to a host in upstream cluster, cluster manager uses a load balancing policy to determine which host is selected. 

* **Round Robin** - each healthy upstream host is selected in round robin order
* **Weighted Least Request** - select two random hosts and pick the host with fewer active requests. 
* **Random** - a healthy host is selected at random. Random performs better than round robin with no health check policy configured. 
* **Panic Threshold** - Envoy generally only considers healthy hosts, if the percentage of healthy hosts in the cluster becomes too low - Envoy will disregard health status and balance among all hosts. The default is 50%. 

# Istio 

An istio service mesh is split into:
* data plane - envoy proxies set up as a side car. 
  * Control all network communucation between services
  * Collect and report telemetry on all mesh traffic. 
* control plane  - now known as Istiod providing:
  * service discovery
  * configuration
  * certificate management - acts as certificat authority and generates certificates to allow secure mTLS
  * security:
    * service-to-service authentication 
    * end-user authentication with built-in identity and credential management
    * upgrade unencrypted traffic in a service mesh 
    * enforce policies  based on service identity 
    * authorization

## Traffic management

* Control the flow of traffic and API calls between services. 
* Relies on Envoy proxies deployed with your services. 
* All traffic that your mesh services send and receive (data plane traffic) are proxied through Envoy.

### Virtual Services 

Virtual services let you configure how requests are routed to a service. 
  * **Without virtual services**, Istio distributes traffic using least requests load balancing
    * least request ensures most heavily loaded host will not receive requests until no more loaded than any other host. 
  * **With virtual services** you can specify traffic behavior for one or most hostnames - for example making better load balancing decisions based on what you know about workloads (example usecase - A/B testing

Virtual Services consists of routing rules that are evaluated in order strongly decoupling where clients send requests from the destination workloads that implement the request  
 
A typical use case is to send traffic to different versions of a service. This allows for many deployment types including A/B testing & [canary deployments](https://istio.io/latest/blog/2017/0.1-canary/) 

### Istio Ingress Gateway


Istio gateway [is based](https://www.istioworkshop.io/09-traffic-management/01-ingress-gateway/#:~:text=Istio%20Gateway%20is%20based%20on,in%20the%20service%20mesh%20network.) on envoy proxy. 

* Gateway configurations are applied to standalone Envoy proxies that are running at the edge of the mesh, rather than sidecar Envoy proxies running alongside service workloads. 
* Receive incoming or outgoing HTTP/TCP connections. Exposes services withing the mesh to the external world. 

## Istio Observability 

Istio Telemetry provides:
* **Metrics** - four golden signals (latency, traffic, errors, saturation) and mesh control plane metrics 
  * metrics for all service traffic in, out and within the mesh. 
  * Envoy generated metrics provide monitoring of the mesh at the granularity of Envoy resources (for instance listeners and clusters)
  * By default, Istio enables only a small subset of Envoy generated statistics
  * [Standard Istio metrics](https://istio.io/latest/docs/reference/config/metrics/) are exported to Prometheus by default 
* **Traces** - per service, details on call flows and service dependencies within mesh
  * Istio supports distributed tracing through Envoy proxies. These proxies automatically generate trace spans on behalf of the applications they proxy. 
  * Istio supports many tracing backends - Zipkin, Jaegar, Lightstep, DataDog
* **Access logs** - record of each request including source and destination metadata 
  * [Envoy Access Logging](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/usage) seems to be a superset of [Istio Acccess Logs](https://istio.io/latest/docs/tasks/observability/logs/access-log/)

### Standard Istio Metrics 

**Layer 7 Metrics**
* Request Count 
* Request Duration (milliseconds) 
* Request Size (bytes)
* Response Size (bytes)
* gRPC message Request/Response count

**Layer 4 Metrics**
* Tcp Bytes sent    
* Tcp Bytes recevied 
* Tcp connections open   
* Tcp connections closed 

## Istio Security

The goals of Istio security are:
* security by default - no changes needed to application code or infrastructure  
* defense in depth - integrate  with existing security system
* zero-trust network

## Istio Ambient mesh
---

[ZTunnel](https://github.com/istio/ztunnel)
