## Designing for Scalability and Reliability  

### Geographic Regions and Zones  
- Regions are independent areas made up of multiple zone
- Zones are a single failure domain within a region
- Fault tolerance requires use of multiple zones

### Resources  
- Zonal, such as virtual machines and persistent disks
- Regional, such as App Engine and regional Cloud Storage buckets
- Multi regional resources are distributed within and across regions
- Global resources are not linked to a region, such as Cloud Pub/Sub and load balancers

### Geographics Recommendations  
- Use regions in close proximity to users
- Use regions to satisfy geographics requirements
- Use Cloud Interconnect for high speed access to Google Cloud
- Use load balancers to provide single IP to global user base

### IAM  
- Use appropriate types of members or identities
- Follow principle of Least Privilege

### Compute  
- Understand latency requirements
- Do not use service accounts with full access to all GCP APIs
- Do not use public IP address if not needed
- Do not enable IP forwarding unless needed

### Networking  
- Use separate VPCs for each organizational unit
- Use common VPC for shared services
- Isolate sensitice applications and data to their own VPC
- Use private DNS zones when possible
- Limit SSH access

### Storage  
- Use appropriate service
- Store data close to applications that use it
- Do not include sensitive information in Cloud Storage bucket names
- Use CDN to minimize egress costs when hosting public content
- Consider compliance and regulations when choosing storage locations

### Databases  
- Understand consistency requirements
- Choose keys to avoid hot spotting
- Shard data
- Use connection pooling and exponential back off
- Use Cloud SQL Proxy

### Realiability Engineering  
- Create redudndancy
- Use mutliple regions for disaster revocery
- Prevent traffic spikes
- Decouple system components


### Service failure with cascading effects   
- Implement circuit breakers and retries with exponential backoff and jitter for inter-service communications  
- Circuit breakers can prevent a single service failure from bringing down the whole system by stopping the flow of traffic to the failed service  
-  Retries with exponential backoff and jitter can give the service time to recover, reducing the chances of cascading failure


## Data protection  
### Google Cloud Healthcare API   
- The Google Cloud Healthcare API is specifically designed to manage and process healthcare data, including PHI (Protected Health Information), in a compliant manner.
-  It provides built-in support for HIPAA (Health Insurance Portability and Accountability Act) compliance, which includes encryption of data at rest and in transit, and it integrates with Cloud Audit Logs to provide the necessary observability and auditability required by HIPAA.

## Connection without public Internet  
-  Cloud VPN provides secure, encrypted connectivity over the public Internet, allowing you to limit access to the on-premises database while ensuring data privacy and security.  
