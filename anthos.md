### Anthos
- Application management platform
- Anthos addresses challenges of managing applications and services across infrastructures on premises and in multiple clouds
- Anthos Clusters extend GKE for hybrid and multi-cloud environments
- Instrumentation of code using Anthos Service Mesh
- Service protection with Anthos Service Mesh authorization and routing

### Deployment Options  
- Google Cloud
- On-premises VMware
- On-premises bare metal
- AWS
- Attached Clusters


### Google Cloud Deployment  
- GKE Components
  - Node auto provisioning
  - Vertical Pod auto scaling
  - Shielded GKE Nodes
  - Workload Identity Federation
  - GKE Sandbox
- Anthos Service Mesh
  - Anthos ServiceOps dashboard
  - Anthos Service Security
- Anthos Config Managment
- Cloud Run
- Multi cluster ingress
- Binary authorization  
- Fleet - a domain that groups clusters and infrastructure and applies consistent policies    

### Services Mesh  
- A service mesh controls how parts of an application communicate and share data
- Dedicated infrastructure layer
- Requests to services are routed through proxies also known as sidecars
- Proxies implements policies to support a service such as secturity or logging
- Microservices do not need to implement these features wihthin the service
- A service mesh is an architecture that enables managed, observable, and secure communication among your services, making it easier for you to create robust enterprise applications made up of many microservices on your chosen infrastructure


![image](https://github.com/user-attachments/assets/e6e258e4-7f9b-43fe-b47c-2eae93971dc2)

### Anthos Service Mesh  
- Based on Istio
- Provides for
    - Traffic Management
    - Observability
    - Security
  
