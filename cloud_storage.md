## Cloud Storage  

- Unstructured data
  - images
  - videos
  - text
- Archived data
- Temporary storage between services
- Global access, internet accessible

### Logical Organization  
- Global namespace
- Buckets
- Folders
- Objects

### Storage Classes  
- Standard Storage
  - Frequent access
  - Optimized for performance
  - Standard storage class is ideal for high availability, data redundancy across multiple regions, and seamless scaling.
  - Configuring Object Versioning adds an additional layer of data protection, allowing for recovery from accidental deletions or overwrites, making this the best solution for long-term data growth and resilience.
- Backup and Archival
  - Nearline - stored at least 30 days
  - Coldline - stored at least 90 days
  - Archive - stored at leat 365 days
- Read or modify on average once in those time periods (Recomendation)

### Redundancy  
- Regional
    - Data stored in single region
    - Replicated across zones
- Dual-region
    - Data replicated across specific pair of regions
    - Auto-failover
- Multi-region
    - Data duplicated across US, EU or Asia
    - Auto-failover

### Object Lifecycle Management 
- Automatically transisition to lower cost storage class
   - Specified by lifecycle policy
   - Useful for archiving
- Retention policies specifies minimum retention period
- Object holds prevent deletion

### Security  
- Automatic encryption data at rest
   - Google managed
   - Customer managed - using Cloud Key Management Service
   - Customer supplied - using key created and managed by customer
- Bucket level access using object access control lists (ACLs) or IAM privieleges
- Activity logs and data access logs

### Loading Data  
- Small amounts of data
   - Console
   - Command Line
   - API
- Bulk data loads
   - Cloud Storage Transfer
   - Transfer Appliance

 ### Command Line
- `gsutil`
    - `cp`
    - `ls`
    - `mb`
    - `mv`
- Example:  `gsuitl cp foo.rxr gs://pca-exam1/`

### Data Transfer Considerations
![image](https://github.com/user-attachments/assets/0ec7c739-f402-4116-8b7e-8a463eeb49cf)


### Cloud Storage Transfer Service  
- Move data from on premises or other cloud providers
- Well suited to billions of files and 100s TB in a signle transfer 

### Transfer Appliance  
- Process of Transfer Appliancee
  - Shipped to your data center
  - Physically attach to your network to copy data
  - Ship back to Google Cloud
  - Data copied to Cloud Storage
- Capacity
  - 40 TB
  - 300 TB
- Used when at least 10 TB od data or would take more than 1 week to load data

### Access Controls for Cloud Storage  
#### Primary Options  
- Uniform bucket level access
  - Recommended
  - Uses Cloud Identity and Access Managemet (IAM)
  - Applies permissions to objects in bucket or group of objects with common prefix
- Fine-grainded
  - Legacy acces control method
  - Uses access control lists
  - Apply permissions at both bucket and object level

### Signed URLs  
- Time-limited read or write access to an object
- Generated URL
- Allow access to those without IAM authorizations

### Signed Policy Documents  
- Specify what can be uploaded to a bucket
- Control:
  - Size
  - Type
  - Other upload characteristics

### Lifecycle Policy Management   
- Rules applied to buckets and contents
- Actions executed when condition applies:
    - Change storage class based on age
    - Delete object based on date
    - Purge number of versions of an object
  
### Lifecycle Actions
- Delete
  - Delete object
  - If versioned, deleting live version creates non-current version
  - If versioned, deleting non-current version deletes object permanently
- Change storage class
    - Multi-regional → Nearline, Coldline, Archive
    - Standard → Nearline, Coldline, Archive
    - Nearline → Coldline, Archive
    - Coldline → Archive

### Lifecycle Conditions
- Age
- Created Before
- Is Live
- Matches Storage Class
- Number of Newer Versions

### Data Encryption   
- Data chunks are encrypted with their own data encryption key using AES256 encryption.
- The data encryption key is encrypted with a key encryption key.
