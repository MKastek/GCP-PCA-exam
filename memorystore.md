## Memorystore  
- Managed Redis and Memcached
- Used for caching data
  - Databases
  - Games
  - Stream processing
- High availability

### Redis  
- scale as needed
- **up to 300 GB storage**
- up to 12 GPS network throughput
- Basic Tier
   - Cache with no replication
   - No cross zone replication
   - No automatic failover
- Standard Tier
  - Cache with replication
  - Cross zone  replication
  - Automatic failover
 
### Memcached  
- Distributed in-memory key-value store
- Used for
   - Reference data
   - Database query caching
   - Session caching
- Instance is one cluster
- Configure
   - Number of nodes
   - Number of vCPUs
   - Memory
- Maxixmum 20 nodes
- All nodes have same configuration
- 1 to 32 vCPUs
- 1 GB to 256 GB per node
- **Maximum 5TB in an instance**  


### Memcached Data Types  
- Memcached is key-value store

### Redis  
- Strings
- Lists
- Sets
- Sorted Sets
- Hashes
- Bitmaps
- HyperLogLogs

