## Virtual Private Cloud  
- Virtual Private Clouds (VPC)
  - Private cloud
  - Global resource
  - VPC network
- Cloud Router
  - Dynamic Border Gateway Protocol (BGP)
  - GCP <-> on-premise networks
- Virtual Private Network (VPN)
  - Securely connect networks
- VPC Peering
  - Private communication links between VPCs
- Shared VPC
  - Share VPC across projects
  - Centrally managed
- Cloud Interconnect
  - Dedicated
  - Partner
- Firewalls
  - Control flow of traffic
- Private Service Connect
- Cloud Armor
- Cloud NAT

### IP Addressing  
- IPv4 (32-bit) and IPv6 (128-bit)
- Address of device on and IP network
- 4 octet notation: 192.168.2.1
- Two parts of adress:
  - Routing prefix
  - Device identifier
- Routing prefix specified in CIDR notation
  - 10.0.0.0/24
  - 24 bits used for routing prefix/subnet
  - 8 bits used for device address

### CIDR Notation
- Classless Inter-Domain Routing
- Represents block of addresses
- Number after slash in IP address determines number of available addresses in block
- Examples
  - 192.168.1.0/20 has 4096 addresses
  - 192.168.1.0/16 has 65536 addresses

### Virtual Private Clouds  
- VPC Network
- VPN
- VPC Peering
- Shared VPC
- Routes
- VPC Flow Logs
- Private Access
- Bring Your IP Addresses

### Cloud Router  
- GCP service thath uses the Border Gateway Protocol (BGP)
- Advertises IP address ranges of subnets
- Custom routes can omit ranges
- Creates cutom dynamic routes
- Implemented in software

### Dynamic Routing Mode  
- Regional dynamic routing mode only advertises subnets in same region as Cloud Router
- Global dynamic routing mode advertises all subnets routes in a VPC network

### Shared VPC  
- Connect resources from multiple project to a common VPC Network
- Communicate using internal network
- Have to be in stame organization  
- Host project and service projects
- Auto or custom mode
- Defined in host project, centrally shared
- Two sharing options
   - All subnets in host project, including new
   - Individual subnets

### VPC Network Peering  
- Allows for internal address connectivity between VPCs
- Do not have to be in same organization
- Works with Compute Engine, GKE, App Engine Flexible
- Peered networks are administratively separate
- Each side set up independently


### Service Perimeter  
In Google Cloud, a **service perimeter** is part of **VPC Service Controls**, which help secure services like `BigQuery`, `Cloud Storage`, and `Pub/Sub` by:    
- Blocking access from outside IP ranges  
- Restricting service usage to only within specific projects or organizations   
- Enforcing access only from trusted networks or managed devices  


