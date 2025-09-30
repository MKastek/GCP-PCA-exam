### App Engine  
- Platform as a Service
- Serverless managed service
- App Engine is well suited to run microservices
- Orginally limited to language specific runtimes, but now we can run containers

### App Engine Standard  
- Run application in preconfigured containers
- Applications run in secure sandbox
- Autoscales - instances start in seconds
- Pricing based on instance hours
- Standard Runtimes:
    - Python
    - Java
    - Node.js
    - PHP
    - Ruby
    - Go

### App Engine Flexible  
- Runs customized Docket containers
- Not as restricted as sandbox used in App Engine Standard
- Access resources in Compute Engine
- Instance start in minutes
- Minimum of 1 instance
- Pricing based on vCPU, memory and perisistent disks
- You should use Private Service Access for connecting App Engine Flexible environment and a VM containing a database    

### App Engine Scaling  
- Applications execute on App Enginge mamanged instances
- Type of scaling
  - Automatic - ctreate instance based on request rate, response latencies and other metrics
  - Basic - create instance when receive requests, shutdown when idle
  - Manual - run specified number of instances regardless of load

### Configuring Autoscaling  
- Configured in app.yaml
- Configuration options include:
  - Target_cpu_utilization
  - Target_throughput_utilization
  - Max_concurrent_requests
  - Max_pending_latency
  - Min_pending_latency

### App Engine Traffic Splitting  
- If more than one version of an app running, you can split traffic between versions
- Split traffic based on:
    - **IP address**
    - **HTTP cookie (`GOOGAPPUID` value 0-999)**
    - **Random**
