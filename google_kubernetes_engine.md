## Google Kubernetes Engine    

### What is GKE  
- Managed service
- Provides Kubernetes Clusters
- Kubernetes runs containers on cluster of vritual of physical machinges (VMs in GCP)
- Kubernetes is known as container orchestration

### GKE Features  
- Load balancing of workloads
- Node pools
- Automatic scaling and updating
- Autohealing

### Standard Mode  
- Pay per resources provisioned  
- User configured resources  
- User configured autoscaling  
- Regional or zonal  

### Autopilot Mode  
- Google manages nodes and pools  
- Provision based on pod specification  
- Pay per pod, only resources used  
- Built-in security best practices  
- Regional

### Kubernetes Architecture    
![image](https://github.com/user-attachments/assets/a300e35c-18f9-441a-b1bc-c6f760090a33)

![image](https://github.com/user-attachments/assets/dacabfe0-8c1c-4d67-9745-d7e9e22ef975)  

![image](https://github.com/user-attachments/assets/b8418fdf-1069-47cf-8168-d072520f07ba)


### Node  
- Compute Engine VMs
- Node components:
  - kubelet
  - kube-proxy
  - container runtime

### Node Pools  
- Collection of nodes with same configuration
- Pod can be depoloyed to specific node pools:
  - specify nodeSelector in Pod manifest
  - specify resource request for containers

### Pods  
- Smallest deployable unit in Kubernetes  
- Single instance of a ruuning process  
- Assigned unique IP address  
- Can specify shared storage volumes  
- Ephemeral, do not heal themselves  

### Labels  
- Key-value pairs atteched to objects  
- Specify identifying attributes  
- Used to organized and select subsets of objects
- Types of selector
  - (`-, =, ==, !=`)
  - in, notin, exists  

### Affinity  
- More expressive constraints  
- Indicate soft/preferance

### Deployments  
- Set of identical pods running replicas of an application   
- Deployments replace failed pods  
- Managed by Kubernetes Deployment Manager  
- Useful for stateless applications  

### ReplicaSets  
- Maintain stable set of replica pods
- Specified with
  - selector to identify what pods to acquire
  - number of replicas
  - pod template
- Creates and deletes pod as needed to maintan desired state
- Deployment is high level concept that manages ReplicaSets

### StetefulSet  
- Used to manage stateful applications
- Manage pods based on identical container specification
- Maintain sticky identity fo each pod
- Pods are not interchangeable - maintain persistent id
- Stable persistent storage
- Ordered depolymnet and scaling
- Ordered automated rolling updates

### DaemonSet  
- Ensures all nodes run a copy of a Pod
- Monitoring agent, collecting logs

### Pod Storage Options  
- Managed storage service
  - Cloud Storage
  - Cloud SQL
  - Cloud Filestore
- On-disk files in container
  - Simple
  - Lost when container stops
- Volume
  - Directory accessible to all containers in a pod
  - Configured in Pod specification
  - Ephemeral volume types have same life span as the Pod

### Volumes    
- Storage units accessible to containers in a pod
- PerisistentVolume used for durable storage
- PerisistentVolumesClaim dynamically provision a PersistentVolume backed by Compute Engine persistent disk

### ConfigMaps  
- Bind configuration artifacts to containers and sytem components
- Separate configuration from pod and component specifications
- Avoid hard coding configuraion - not for confidentail data

### Secrets  
- Secure objects for storing confidnetail data
- Can be mounted as data volumes or exposed as environment variable

### Networking in Kubernetes  

#### IP Adresses  
- ClusterIP - an IP address assigned to a Service, fixed for the life of the service, IP assigned by VPC
- Pod IP - an ephemeral IP address assigned to a Pod, IP assigned from pool of addresses assigned to a node
- Node IP - an IP address assigned to a node in a cluster, IP assigned from cluster's VPC network

![image](https://github.com/user-attachments/assets/75bb73e5-a849-4c20-83eb-f59f1b913c96)


#### Type of Services  
- ClusterIP - internal clients send requests to stable internal address
- NodePort - clients send requests to IP address of node and NodePort value specified by Service
- LoadBalancer - clients send requests to IP address of load balancer
- ExternalName - internal clients use DNS names of Serice
- Headless - pod group that does not need a table IP address


### Load Balancers 
- Load balancers control access and distribute traffic across cluster
- Services can use:
  - External Load Balancers
  - Internal Load Balancers
  - HTTP(S) Load Balancers

#### External Load Balancers  
- External load balancers are used when service needs to be reachable from outside the cluster and outside the VPC    
- Load balancer configure firewall rules to allow connections to Service from outside the cluster

#### Internal Load Balancers 
- Internal load balancers are used when service needs to be reachable from within the cluster with TCP/UDP load balancer
- Load balancer uses an IP address from from VPC subner instead of an external address

#### HTTP(S) Load Balancers and Ingress  
- To allow HTTP(S) traffic from outside the VPC, use a Kubernetes Ingress resource
- Ingress maps URLs and hostnames to Services in cluster
- Service in configured to use both ClusterIP and NodePort
- Using an external HTTP(S) load balancer ensures global load balancing anc compliance with encryption in transit  

### Kubernetes Health Checks  

#### Readiness Probe
- Readiness Probe inform Kubernetes when an application is available to serve traffic  
![image](https://github.com/user-attachments/assets/c19bcab1-6240-4862-b7f0-22a7bc9d399f)

#### Liveliness Probe
- Liveliness Probe indicate if the app is alive or dead

![image](https://github.com/user-attachments/assets/4727c3ed-c4d1-46b6-90a6-2724234d7268)

#### Kuberenetes Logging  
- Kubernetes automatically collect application logs written to `STDOUT` and `STDERR` but can choose to collect only system logs
- Logging agent is deployed to each node
  
