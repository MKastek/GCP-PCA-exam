### Networking Services in GCP   
### Speed of connection  
- Partner Interconnect `50Mbps - 10Gbps`
- Cloud VPN  `3 Gbps`
- Direct Interconnect  `10 - 100 Gbps `
### Cloud NAT - Network Address Translation  
- Network Address Translation
- Provides outbount access to the internet to devices without external IP addresses
- Works with
   - Compute Engine
   - Private GKE Clusters
   - Cloud Run, Cloud Functions, App Engine
- Reduces need for external IP addresses
- Can scale the number of addresses
- Does not reduce network bandwidth
-  Cloud NAT provides network address translation for devices with private IP addresses allowing for traffic to the internet, but blocking unsolicited connections to those devices.

![image](https://github.com/user-attachments/assets/65b884ee-1adf-4e07-b41b-b289361a9352)  

### Cloud Armor  
- Distributed Denial of Service (DDoS) protection
- Web Application Firewall
- Detect attakcs of Load Balancing
- ML-driven adaptive protection
- Cloud Armor enables fine-grained policies to block spoofed or unauthorized IP addresses  

![image](https://github.com/user-attachments/assets/aa2945a7-99aa-4d2a-aa52-11553e3334e8)

### Cloud Armor Security Policies  
- Layer 7 filtering
- Policies filter based on conditions
  - Request IP address
  - IP range
  - Request headers
- Only available for services behind an external HTTP(S) load balancer
- Policies enforced at the edge

### ALTS  
- Google's Application Layer Transport Security (ALTS) is a mutual authentication and transport encryption system
- ALTS performs authentication primarily by identity rather than host

### Private Service Connect  
- With Private Service Connect
  - Access Google APIs
  - Connect to a service in another VPC network
  - Make service available outside its VPC network

### Cloud VPNs  
- Cloud VPN enables secure, reliable communication between on-premises data centers and GCP resources using encrypted tunnels  
- Cloud VPN does not offer ultra-high throughput, it is a cost-effective and SLA-backed solution suitable for company's hybrid workload  
- Connect bussiness network to a VPC network
- Uses IPSec VPN
- Traffic encrypted over internet
- Two Types
   - Classic VPN
   - HA VPN

### Classic VPN  
- 99.9 % availability
- Single external IP addresses
- Support static or dynamic (BGP) routing

### HA VPN  
- 99.99% availability
- Uses two external IP addresses
- Only supports dynamic routing


### Cloud Interconnect  
- Extends on premises network to Google Cloud
- High availability, lot latency connection
- Two types:
   - Dedicated
   - Partner

### Dedicated Interconnect  
- Direct physical connection between on premisses network and Google's network
- Enables transfer of large volumes of data
- Typically less expensive tan purchsing more bandwidth

![image](https://github.com/user-attachments/assets/08d6ab06-a6e6-4e94-b5bb-f2a3cf3ce4f4)

### Partner Interconnect    
- Telecom service providers have physical connections to Google's network
- These connections made available to customers

![image](https://github.com/user-attachments/assets/45204761-289c-4c72-9403-6be7caf8896c)


### Direct Peering  
- Peering connection between your network and Google's network
- Exists outside Google Cloud
- Use to when need access to Google Workspace applications

### VPC Network Peering  
VPC Network Peering which provides for internal address connectivity across organizations with lower latency than available with external addressing  

### Recomendation  
- Recommended way to connect to Google Cloud is with Dedicated Interconnect or Partner Interconnect

### Load Balancer  
- Global vs regional
- External vs internal
- Traffic types
- Network service tier (Premium vs Standard)

### Global Load Balancer  
- Used when workload is distributed globally or across multiple regions
- All global load balancers are external
- Premium Tier Networking
- 3 types of global load balancers
   - External HTTP(S) for HTTP and HTTPS traffic
   - TCP Proxy for other TCP traffic
   - SSL Proxy for non-HTTPS SSL/TLS Traffic
  
### Regional Load Balancers  
- Used when workload distributed within a region
- 3 regional load balancers
  - Internal TCP/UDP
  - Internal HTTPS
  - External TCP/UDP Network

### Network Tiers  
- Premium Tier
  - High peformance networking
  - Load balancing is global
  - All global load balancers require the Premium Tier network, which routes all data over the Google Global Network
  - High reliability
- Standard Tier
  - Lower cost, lower performance
  - Regional load balancing
  - Public internet
![image](https://github.com/user-attachments/assets/cfc82f04-76a2-4cb0-a623-777035982fef)


### Service Directory  
- Managed service to publish, discover and connect to services

### Cloud CDN    
**Cloud CDN** (**Content Delivery Network**) is a service provided by Google Cloud (and other cloud providers) that speeds up the delivery of web content to users by caching content at edge locations—data centers around the world that are closer to users.        
**Cloud CDN**, when used with a global HTTP(S) load balancer can cache static assets (like images, JS and CSS) closer to end-users, significantly reducing latency for global customers without modifying backend infrasctructure. This is a low-risk, cost effective solution.     
**Cloud CDN** is also good solution for caching and delivering video content wit low latency.  
- Content Delivery Network (CDN)
- Global distribution of content
- Optimized for last mile performance
- Server content closes to users
- Uses External HTTP(S) Load Balancing
- Distributed cache 

###  Virtual Private Network Service Control    
Virtual Private Network Service Control (VPN Service Control) refers to the mechanisms, systems, or policies that manage, configure, and oversee the operation of a Virtual Private Network (VPN) service. It plays a key role in ensuring secure, reliable, and optimized VPN usage for users or devices within a network.  

### Key Components of VPN Service Control   
- **Access Control**
- **Session Management**
- **Policy Enforcement**
- **Traffic Routing and Split Tunneling**
- **Logging and Monitoring**
- **Quality of Service (QoS)**
- **Security Controls**  


### Private Service Connect  
- Private Service Connect for Google APIs allows fro access to Google Cloud APIs without requiring an external IP address.


### Virtual Private Cloud Service Controls   
VPC Service Controls allow you to define a secure perimeter around resources in Google Cloud, preventing data from leaving the specified geographic area.     

### Identity-Aware Proxy   
Identity Aware Proxy (IAP) connector allows you to manage access to HTTP-based apps outside of Google Cloud 
