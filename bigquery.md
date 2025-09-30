## BigQuery  
- serverless data warehouse
- petabyte scale
- uses SQL but is not a relational database
- analytical database

### Tables  
- support scalar and nested structures
- stored in columnar format
- partitioning

### Datasets  
- collection of tables and views
- associated with one project
- all tables and views are in a dataset

### Fedarated Data Access   
- Bigtable
- Cloud SQL
- Cloud Storage (Parquet, ORC)
- Google Drive 

### Data Access Controls  
- access control at organization/project/dataset/ table or view

### Predefined IAM Roles  
- BigQuery Admin
- BigQuery Data Owner/Editor/Viewer
- BigQuery Resource Admin/Editor/Viewer
- BigQuery User
- BigQuery Job User

### Column Level Security  
- Restrict acces to sensitive information in table

### Bacis Roles  
- Project: Viewer/Editor/Owner
- Datasets: Reader/Writer/Owner
- Not recommended in production

### Partitioned Tables  
- Table is divieded into segments called partitions
- Improved query performance
- Lower cost
- Partition by Ingestion Time (automatically creates new partitions)
- Date/Timestamp partitioning (partition based on date or timestamp column)
- Integer Range paritioning (use seperate column with integer value)

### Sharding  
- Use separate tables for each day
- `[TABLE_NAME]_YYMMDD`
- Partitioning is preffered over sharding

### Clustered Tables  
- Data sorted based on values in one or more columns
- Automatic reclustering
- For partitioned tables that use clustering, clustering is maintained within each partition

### IAM Roles and Permissions  
- Identities
  - Users
  - Service accounts
- Roles have set of permissions
- Permissions assigned to identities via roles
- Types of roles
   - Predefined
   - Custom
   - Basic
 
### Granting Access  
- Grant access at multiple levels
   - Organization
   - Projects
   - Datasets
   - Tables and views
   - Rows and Columns
  
### BigQuery Permissions  
- Apply to resources
   - Datasets
   - Jobs
   - ML Models
   - Tables
- Operations allowed
   - get, list, delete
  
 ![image](https://github.com/user-attachments/assets/c0c66926-3ec7-4c3b-bb79-d6e082997c5a)

### Column Level Access Control  
- Control access to columns with sensitive
- Check at query wheter uses has proper access
- Define policy and taxonomy tags
- Assign policy tags to BigQuery columns
- Enforce access control on taxonomy
- Manage access on policy tags

![image](https://github.com/user-attachments/assets/0a87a4aa-f6e1-4c08-9c89-b8647e6c6f41)


### Row Acces Policy   
```sql
CREATE ROW ACCESS POLICY
  apac_filter
ON
  dataset1.table1 GRANT TO ("group: sales-apac@example.com")
FILTER USING
  (region="APAC" );
```
![image](https://github.com/user-attachments/assets/e6cf4bf3-8ddb-47ad-a984-61ee9a133a7c)


### BigQuery ML  
- Create machine learning model in SQL
- Several kinds of models
   - linear regression
   - logistics regression
   - clustering
   - time series forecast
