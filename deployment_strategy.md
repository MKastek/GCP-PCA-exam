## Deployment Strategy

### Canary Deployment Strategy    
Canary deployments allow for the new version of the application to be rolled out gradually to a small percentage of users. 
This allows you to monitor the new version in production, reducing the potential impact of any issues.  

### Blue/Green Deployment Strategy   
While Blue/Green deployment strategy allows for quick rollback, it doesn't allow for gradual rollout of features, meaning if an issue arises, it could impact a large number of users immediately.
The entire environment runs the same version of code.  

### Red/Black Deployment Strategy    
Red/Black deployment strategy is essentially the same as Blue/Green deployment strategy - it allows for easy rollback but doesn't provide a gradual rollout of the new feature.  

### Rolling Deployment Strategy    
The Rolling update strategy gradually replaces instances in the group with instances based on the new template, which ensures minimal disruption. The Proactive update mode starts the update as soon as the group is stable, and Automatic scaling adjusts the number of instances based on the load, which is ideal for a web application that requires horizontal scaling based on traffic.
