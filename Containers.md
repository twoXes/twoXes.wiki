# Kubernetes

* **Cluster**
* **Namespace** - isolate different workloads on the same cluster
* **Node** - VM/server. Nodes are the machines where containers managed by the cluster are run. A cluster can have any number of nodes. Two types of nodes:
  * Worker node - where your application/workload runs
  * Control Plane node - manages your worker nodes
* **Pods** - a group of one or more containers with shared storage, networking etc. Smallest unit in K8s. Usually running one application in multiple containers. 
* **Service** - static ip address & DNS name for a set of pods + and acts as a load balancer. Allows you to persist an IP address even if a pod dies. 
 
Worker Node 
---

* **kubelet** 
  * **k8s agent** running on each node 
  * communicating with the control plane
  * uses PodSpec files to determine what images to pull and containers to run 
  * ensures containers are run on the node as instructed by control plane
  * reports container status/data back to control plane. 
  * watches for pod changes 
  * configures container runtime to:
     * pull images 
     * create namespaces 
     * run containers 
![kubelet](https://github.com/twoXes/twoXes/blob/main/img/kubelet.png)
* **container runtime** 
  * not built into k8
  * can be any runtime supported - example - Podman, Docker, containerd
* **kube-proxy** - network proxy running on each node, providing networking between containers and services in the cluster, providing routing and filtering rules for ingress traffic to pods. 
* **IpTables**
* **Pods**

Control Plane Node
---
* **kube-api-server** - serves the k8s api which is the interface to the control plane. 
* **etcd** - storage for all data related to state of cluster.
* **kube-scheduler** - selects available node in cluster to run container
* **kube-controller-manager** - manages the controllers that carry out automation tasks on k8 clusters, via loop it watches cluster state and changes current state to desired state.
* **cloud-controller-manager** - replaces controller-manager for a CSP
* All in the kube system namespace

## Pods 

* Each pod gets its own IP address 
  * each container runs on a different port 
  * containers talk to each other via localhost
* Each pod can have a shared storage volume attached 
  * all containers share same volume 
* When the last container dies, the pod dies 
  * when replacement pod is created, the pod will have an IP address assigned 
  * IP addresses are temporary for pods 

## Services 

Service types: 
* **ClusterIp** - default, randomly forward traffic to any podset with target port
    * used for internal traffic.  External traffic will not reach the service
![ClusterIp](https://github.com/twoXes/twoXes/blob/main/img/clusterIp.png)
* **Headless** - sends traffic to a very specific pod, (example stateful pods such as DBs) 
* **NodePort** - external service, allows you to use worker node IP address - a way of opening a port on the node
* **LoadBalancer** - similar to NodePort except leverages CSP load balancer 
* **ExternalName** - does not have selectors, uses DNS names instead - use case when you have a managed service DB

- A pod without a service will have a dynamic IP address. 
- allows you to set traffic policies to determine how ingress traffic is routed. Two types of traffic policies:
  * **External Traffic Policy** - how traffic from external sources is routed. Has two possibilities: 
    * Cluster - route external traffic to all ready endpoints 
    * Local - route external traffic only to ready local-node endpoints  
  * **Internal Traffic Policy** - how traffic from internal sources is routed 
    * Cluster - route internal traffic to all ready endpoints 
    * Local - route internal traffic only to ready local-node endpoints 

```yaml

# manifest for a service creation 
# selecting all pods with the selector MyApp

apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376
```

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

# Links

- [KubeCTL commands docs](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands)
- [Kind](https://kind.sigs.k8s.io/) - for testing K8s 
- [MiniKube](https://minikube.sigs.k8s.io/docs/)
- [Micro K8s](https://microk8s.io/)

# Commands 

* `kubectl get namespace`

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