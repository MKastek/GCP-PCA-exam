## Compute Engine  

### Machine families    
- General-purpose (E2 Series)
- Compute-optimized (C2 Series)
- Memory-optimized (M1 Series)

![image](https://github.com/user-attachments/assets/d4813f5f-1b3d-4a87-b8b3-c7b30c913ae9)
![image](https://github.com/user-attachments/assets/a0e5f9a0-e20c-4bf8-ac9b-689d890c55e0)

### Encryption  
- enable the confidential computing service on VM

### Container in Compute Engine  
- We can deploy a container image to the VM instance, we don't have to start with operating system
- We can add custom commands, argumnets, environment variables and volume mounts

### Boot disk  
#### Standard Persistent Disks (pd-standard):
- These are backed by traditional hard disk drives (HDDs).
- They offer a cost-effective solution for workloads that don't demand high performance.
- Suitable for general-purpose applications where consistent performance isn't critical.
#### SSD Persistent Disks (pd-ssd):
- These utilize solid-state drives (SSDs), providing significantly higher performance compared to standard persistent disks.
- They deliver increased IOPS (input/output operations per second) and throughput, making them ideal for applications that require fast data access, such as databases and high-performance applications.
- SSD persists disks in GCP deliver performance proportional to size, especially for throughput and IOPS. Increasing disk size is dynamically possible wihtout VM restart, and this ia cost-effective way to boos performance quickly.  
#### Balanced Persistent Disks (pd-balanced):
- These disks offer a balance between performance and cost.
- They provide better performance than standard persistent disks, but are less expensive than SSD persistent disks.
#### Local SSDs:
- These are physically attached to the host server where your VM instance resides.
- They offer extremely high performance and very low latency.
- However, they are ephemeral, meaning data is lost when the VM instance is stopped or deleted.
- Suitable for workloads that require maximum performance and can tolerate data loss, such as caches and temporary storage.
#### Hyperdisk:
- This is the next generation of block storage.
- It allows the user to dynamically adjust IOPS and throughput independently of storage capacity.
- It is designed for the highest performance needs.
- There are different Hyperdisk types, like Hyperdisk Balanced, and Hyperdisk Throughput.

### GPU   
- Only some regions have GPU
- A specialized accelerator-optimized machine family is available, with pre-attached GPUs and networking capabilities that are ideal for maximizing performance. These are available in the A3, A2, and G2 machine series

### Management - advanced settings   
- Description  
- Deletion protection  
- Startup script
- Preemptibility, a preemptible VM costs much less, but lasts only 24 hours. It can be terminates sooner due to system demands.
- Host Maintenance options: migrate VM instance, terminate VM instance
- Automatic restart

### Security - advanced settings     
- Shielded VM (extra security: secure boot, vTPM - integrity checks, integrity monitoring)
- Shielded VMs include secure boot, which only runs digitally verified boot components  
- Block project-wide SSH Keys (specific SSH keys)
- Shielded VMs protect against rootkit and boot-level malware attacks, ensuring workload security


### Disks - advanced settings     
- Deletion rule: delete boot disk when instance is deleted
- Encryption: Google-managed key, Customer-managed key, Customer-supplied key
- Additional disks

### Networking - advanced settings  
- Networks tags (for firewall rules)
- Sole tenancy (the hardware is exclusively reserved for your project)
- CPU overcommit is a feature that allows you to schedule more virtual CPUs (vCPUs) on a sole-tenant node than are physically available

### Images in Compute Engine  
- Google provies some specific images for deep learning
- We can create an image from our virtual machine and store it regional or multi-regional

### Tensor Processing Units - TPUs  
- TPU node is accelerator for deep learning with lower floating point precision
- TPUs train your models more efficiently using hardware designed for performing large matrix operations often found in machine learning algorithms
- Models dominated by matrix computations
- TPU have preemptibility opiton
- GPUs aare a better general case high performance computing accelerator


### Instance Templates     
- Instance template is a description of VM
- We create instance templates in the same way like VM
- We can use intance template to specify identical copies of VMs  

### Custom Machine Types        
- custom machine type can have different CPU and Memory
- there is extended memory option with extra costs  

### Instance Groups  

#### Managed Instance Groups  
- Managed instance groups allow for managing group of VMs as a unit
- Identical VMs defined by instances templates
- Autoscaling  
- Load balancing  
- Auto-healing  
- Auto-updating   
- Managed Instance Groups can be stateless or stateful

![image](https://github.com/user-attachments/assets/81435b71-1cd9-4f1e-8d1c-eef0310f3cb2)
#### Unmanaged Instance Groups  
- different group of VMs
- does not use instance group templates
- No support for autoscaling, load balancing, auto-healing, auto-updating

#### Automatic restart when fail   
- A managed instance group (MIG) is a collection of homogeneous VM instances that are created from a common instance template. By using a MIG, you can configure automatic restart for failed instances. The MIG will automatically recreate any instance that has failed due to a software or hardware failure. You can also specify a health check for the instances in the MIG, so that the MIG can determine when an instance is unhealthy and replace it with a new instance.  
