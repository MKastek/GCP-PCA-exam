## Identity and Access Management   
### Identity  
- Represents a user or entity that has privileges to perform actions in GCP
- Types of Members
   - Google account
   - Service account
   - Google group
   - Google Workspace domain
   - Google Identity domain
   - All Authenticated users
   - All users

### Google Account  
- Represents developer

### Service Accounts  
- Account associated with an application or instance rather than a user
- Can create as many as needed

### Google Group  
- Collection of identitites
- Useful for assigning roles to multiple users
- Identitites in group acquire roles assignes to the group
- Identities lose roels when removed from group

### Access Control Concepts  
- Resources
- Permissions
- Roles
   - Predefined
   - Custom
   - Primitive

### Policies  
- Collection of logical descriptions of who has what type of accesss
- IAM policies are attached to resources
- Defined with bindings, list of members and role granted  

### Primitive Roles  
- Existed prior to IAM
- 3 Roles
   - Viewer
   - Editor
   - Owner

 ### IAM Conditions  
 - Define and enforcce contitional attribute-based access controls
 - Conditions specified in role bindings on a resource's IAM policy
 - Conditions are expressed as logic statement
 - Used by Bigtable, CKMS, Compute Engine, Identity-Aware Proxy, Resource Manager, Secret Manager

### Identity Aware Proxy  
- IAP provides an application authorization layer for applications accessed by HTTPS
- Grant access based on application model instead of network model
- Works with signed headers

### Workload Identity Federation  
- Grant external identities IAM roles, including impersonating a service account
- Use short-lived access token instead of long-lived service account key

### IAM Best Practices  
- Use Predefined Roles
- Use Groups and Service Accounts
- Use Workload Identity Federation
- Define a Resource Heirarchy
- Auditing
- 
