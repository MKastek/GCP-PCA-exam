## Cloud Dataflow  
- Stream and batch processing
- Cloud Dataflow is Apache Beam Runner
- Horizontally scalable, managed service
- Often used for ETL
- Supports windowing operations
- Python, Java, SQL
- Predefined Templates
- Custom Templates

### Dataflow resiliency  
- When a Dataflow pipeline experiences a sudden increase in workload (e.g., a `"success disaster"`), it might struggle to handle all incoming data, leading to increased latency and potential resource exhaustion.
- Load shedding helps by prioritizing critical requests and dropping less important ones to prevent a complete system breakdown.

### Sensitive data encryption  
- Cloud Dataflow supports batch processing and integrates with CMEK to ensure sensitive data is encrypted using user-managed keys
