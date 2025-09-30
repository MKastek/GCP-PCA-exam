## Cloud Composer
- Managed Apache Ariflow Service
- Pipeline orchestration for comples dependencies
- Executes workflows defined in directed acyclic graphs (DAGs)
- DAGs are stored in Cloud Storage
- Task - unit of work
- Operator - define gow task will be run
   - Action operators
   - Transfer operators
   - Sensor operators
- Hooks - interfaces to 3rd party services
- Plugins - combination of a hook and operator
### Logs  
- Airflow GUI
- Logs folder in associated Cloud Storage bucket
- Steaming logs
### Cloud Composer Architecture    
- Cloud SQL - stores Airflow metadata
- Cloud Storage - storage buckets 
![image](https://github.com/user-attachments/assets/f73e8b02-face-4bda-990a-827fd5d49f4e)
