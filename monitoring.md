## Observability, Monitoring and Logging 

### Four Golden Signals  
- Latency
- Traffic
- Errors
- Saturation

### Latency  
- Time to complete a request
- Distinguish successful and failed requests

### Traffic  
- HTTP requests / second
- Transactions / second

### Errors   
- Rate of requests that fail
- Error codes (failed or wrong)

### Saturation  
- Measure of capacity in use
- Resources that are most constrained
- Latency often a leading indicator of saturation

### Cloud Logging  
- Log Viewer
- Create log-based metrics and set up alerts
- Log sinks: manage retention and set up policies

### Cloud Monitoring  
- Charts and dashboards
- Alerts and notifications
- SLO monitoring and uptime checks

### Cloud Monitoring  
- Collect metrics form GCP, AWS and hybrid cloud resources
- Monitoring agent
- Predefined and custom metrics

### Cloud Logging  
- Centralized repository for ingesting logs
- System and application logs
- Managed service
- Uses Google-customized FluentD agent
- Retains logs 30 days

![image](https://github.com/user-attachments/assets/fd7fdef4-74c6-4034-bd40-06a1dc790b43)  

### Shead Load  
- Shed load is a sacrifice some requests to protect the system  
- This keeps the core service operational even during spikes or misbehaving clients  
