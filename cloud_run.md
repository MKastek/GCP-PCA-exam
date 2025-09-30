### Cloud Run  

On Cloud Run, your code can either run continuously as a service or as a job. Both services and jobs run in the same environment and can use the same integrations with other services on Google Cloud.
- **Cloud Run services** Used to run code that responds to web requests, events, or functions.
- **Cloud Run jobs** Used to run code that performs work (a job) and quits when the work is done  

### Traffic splitting   
- Cloud Run supports traffic splitting using revisions

### Cloud Run architecture  
- Compute service for stateless containers
   - Managed service
   - Anthos

### Managed Service  
- Pay-per use
- Up to 1000 container instances by default
- Manage identities that can access service or allow unauthorized access

### Cloud Run Resources  
- Service is the main abstraction of computing in Cloud Run.
    - Located in a region
    - Replicated across multiple zones
- Revision is a deyployment of service, consists of a specific image and a configuration
- Container instances run revissions. Autoscale based on load.

### Concurrency  
- Container instance can receive up to 80 requets at the same time (1000 max). Different from Cloud Functions which can have only 1.
- Possible to reduce concurrency to 1.




