## Cloud Firestore  
- Managed NoSQL database
- Uses the document model
  - Key-value pairs
  - Hierarchical
- Two modes
  - Native mode
  - Datastore mode

Cloud Firestore is a NoSQL database that supports semi-structured data, such as JSON structures, it has a query language and it is a managed service.  


### When to use document database?  
- Semi-structured data
- Query on multipled attributes
- Bounded ingestion volume

### Datastore Mode  
- Backend for server applications


### Native Mode  
- Used with mobile and web applications
- Supports large number of connections
- Mobile and web clients

### Entities  
- Entitites describe or represent a thing
- A single entity is analogous to a row in a relational table
- A set of entitites with similar attributes is somewhat analogous to a table in a relational database
- Entities have properties
- Related entities knowns as Kinds

### Example 
- Three atributes: user, name, billing_info
```bash
{
'user': 12345
'name': 'Laura Johnson'
'billing_info': { 'account_no': 98, 'day': 15}
}
```

### Graph Query Language (GQL)  
- Similar to SQL  

### Index  
- Indexes required for all queries
- No scanning
- Two types of indexes 
  - Single field
  - Composite
- Some indexes are automatically created

### Composite Index  
- Index multiple fields
- Not automatically created
- Manually create
- Used when querying and filtering using multiple attributes

### Limitations  
- Queries with range filtes aon different fields are not supported
- `!=` operator is not supported, use combinantion of `<` and `>` instead
- Some limits on OR queries

### Transactions  
- Set of one or more operations on one or more entities
- Guaranteed to be atomic
  - Never partially applied
  - All operations succeed or fail
- Maximum duration of 270 seconds
- Modify up to 500 entities in a signle transactions

### Cloud Firestore vs Cloud Firebase   
- Firebase is a comprehensive platform for mobile and web app development, while Cloud Firestore is a specific NoSQL database within that platform   
- Firebase offers a suite of tools, including authentication, storage, hosting, and more, while Cloud Firestore is primarily focused on data storage and synchronization  
