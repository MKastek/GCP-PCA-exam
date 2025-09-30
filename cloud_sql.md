## Cloud SQL  
### Relational Databases  
- Structured data
- Predefined schema
- Data structures
  - Tables
  - Indexes
  - Views
  - Constraints
  - Partitions
- ACID transactions
- Strong consistency

### Defining Databases  
- Structured Query Language (SQL)
- Data Definition language (DDL)
  - CREATE TABLE
  - ALTER INDEX
  - DROP VIEW
- Table store data
- Indexes can improve access time
- Partitions shard data

### Normalization  
- Rules for structuring data in tables
- Unique identifiers for each row
- Only attributes associated with the key
- Balancing between performance and data anomaly risk

### When to use relational databases?  
- Structured data
- Transaction processing applications
- Consistency
- ACID transactions
- SQL query language

### Cloud SQL Limits  
- Up to 30 TB per database
- Using of PostgreSQL, MySQL, SQL Server
- Geography limits: regional data store, multiple zones for high availability and multi-region for backups only

 ### Connecting to Cloud SQL Database  
 - Public IP
 - Private IP
 - Cloud SQL Auth Proxy

### Cloud SQL Auth Proxy  
- Public and private endpoints
- Validates connections using credentials for service account or user
- Implements SSL/TLS layers for connections

![image](https://github.com/user-attachments/assets/fafed5c8-4f34-4be2-b58d-4e9dc93a8cc7)  


### Cloud SQL Read Replica   
- You create read replicas from a primary instance
- Replication is asynchronous, meaning there might be a slight lag
- Replicas are read-only
- Supports automatic failover with high availability configurations
- Primary: `my-db-instance`
- Read replica: `my-db-instance-replica`
- Your app routes `SELECTs` to the replica, `INSERTs/UPDATEs` to the primary.
