## Bigtable  
- Bigtable is the best option for streaming IoT data, since it supports low-latency wrties  and is designed to scale to supports petabytes of data       
- Bigtable provides low latency writes, is horizontally scalable, provides atomic row level transactions, and can be deployed in a multi-cluster high availability configuration  
### Wide Column Database  
- Document database build on hierarchical key-value pairs
- Wide column databases build on the sparse multidimensional array
- Petabyte scale data
- Low latency writes
- Key-based reads
- Analytics
- Cloud Bigtable is optimized for time-series data. It is cost-efficient, highly available and low latency.
- Time series applications
   - IoT
   - Finance
   - Monitoring
- Open source wide column databases
   - Hbase (Hadoop)
   - Cassandra

![image](https://github.com/user-attachments/assets/0c1321a7-e692-4db8-9ec2-7f094b9a7014)

### Bigtable  
- Managed service
- Specify cluster configuration
   - Number of nodes
   - SSD or HDD
   - Region / zone
- Scales linearly
- Multi-region high availability with cluster replication
- Reads and writes atomic at row level
- Hbase API

### Replication and Consistency  
- Use replication for high availability and read performance
- By default, eventually consistent
- Read-your-writes consistency
    - Requires single-cluster routing
- Strong consistency
    - All applications see same data
    - Signle-cluster routing, other cluster only for failover
  
### Row Key  
- Unique idenfitier fow a row of data stored in Bigtable
- Analogous to a primary key in relational databases
- Bigtable does not support joins - no concept of foreign keys

### Data Location  
- Bigtable writes data to multiple servers (nodes)
- Each node handles a subset of workload
- Within nodes there are mutliple sorted-string table (SSTables)
- Data is sharded into blocks of contiguous rows, called tablets
- Tablets are stored in Colossus file system
- Data is never sotred on a node
- Only metada stored on node
- Data are stored in Colossus

![image](https://github.com/user-attachments/assets/d15fc8f6-9c2d-4296-8c61-045ecc73bb28)

### Example Row Keys  
- Rows with close values in terms of range will also be stored in the same physical space   
- Poor designed row keys (auto-incremented value 1,2,3...)  
- Better desgined options (concatenate multiple attributes `12323|12|23|232`)


### Designing Wide-column tables  
- Each table has one index based on row key
- Rows are sorted by rok-key
- Columns are grouped into families
- All operations are atomic at the row level
- Releate entitites should be stored in adjacent row to improve read efficiency


### Column Families  
- Set of related columns in a table
- Frequently access together
   - Street address, city, state/province, country
   - Product name, type, size
- Supports up to 100 column families efficiently

### Tables  
- Limit of 1000 tables per instance
- Better to store data in one table than many (denomarlization)
- Small tables are problematic (latency)

### Time Series Data  
- Data that includes a time and measurements

![image](https://github.com/user-attachments/assets/8dbca022-cc60-4c37-aa4f-7d48392146ca)

### Basic Desgin Pattern  
- Row and time buckets
   - New columns for new events
   - New row for new events
- Rows represent signle events

### Adding new columns for new events  
- You write a new column to a row for each event, storing the data in the column qualifier rather than as a cell value

![image](https://github.com/user-attachments/assets/7f171797-7765-4d72-b111-3c11b2b633f6)

### Adding new cells for new events  
- You add new cells to existing columns when you write a new event


![image](https://github.com/user-attachments/assets/8a6ecc4c-4f36-45f8-96a8-18eab357c342)


### Single-timestamp rows  
- Row for each new event or measurement instead of adding cells to columns in existing rows. The row key suffix is the timestamp value. Tables that follow this pattern tend to be tall and narrow, and each column in a row contains only one cell.

### Single-timestamp serialized  
- You store all the data for a row in a single column in a serialized format such as a protocol buffer (protobuf)
![image](https://github.com/user-attachments/assets/0b79267d-e096-4f14-b9df-6985b9b551e6)

### Single-timestamp unserialized  
- You store each event in its own row, even if you are recording only one measurement. The data in the columns is not serialized.

![image](https://github.com/user-attachments/assets/bdd7dff6-06be-47ae-9e59-4fbed873abb9)

