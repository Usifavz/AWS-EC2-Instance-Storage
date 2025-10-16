# AWS-EC2-Instance-Storage Project
This repository contains my work on the EC2 Instance Storage assignment. In this project, I explored the various storage options available for EC2 instances on AWS, including EBS volumes, snapshots, AMIs, and EFS. I also reflected on the shared responsibility model for EC2 storage.

## Repository Contents
/screenshots/ → Contains screenshots of tasks
/scripts/ → Contains scripts for mounting EFS and attaching EBS volumes
README.md → Summary of the project and steps taken

## Tasks Completed
- Launched EC2 instance
- Created and attached EBS volume
- Created EBS snapshot
- Created custom AMI
- Created and mounted EFS
- Verified file creation on EFS
- Collected screenshots

### Steps Taken

# EC2 Instance Storage Project

## Steps Taken
1. **EC2 Instance Setup**
   - Launched an Amazon Linux EC2 instance in **eu-north-1b**.
   - Connected using:
     ```bash
     ssh -i student-key.pem ec2-user@13.60.12.203
     ```

2. **EBS Volume and Snapshot**
   - Created **5 GB EBS volume**, attached to EC2, formatted, and mounted to `/mnt/data`.
   - Created snapshot `MyDatabaseBackup`.

3. **Custom AMI**
   - Created a custom AMI from the EC2 instance.
   - **AMI contents:** Ubuntu 22.04, Nginx, and app configurations.

4. **EFS File System**
   - Created EFS with a mount target in the same VPC & AZ.
   - Configured **security group** to allow inbound NFS (TCP 2049).
   - Mounted on EC2:
     ```bash
     sudo mkdir -p /mnt/efs
     sudo mount -t efs -o tls fs-0dbf19c073012fc2c:/ /mnt/efs
     echo "Hello from EC2!" | sudo tee /mnt/efs/testfile.txt
     ```
   - Verified:
     ```bash
     df -h | grep efs
     ls -l /mnt/efs
     ```

---

## Challenges Faced and Solutions

1. **SSH Connection Issues**
   - Initially attempted to connect as `ubuntu@` on an Amazon Linux instance, resulting in permission denied errors.
   - Resolved by switching to the correct user `ec2-user` for Amazon Linux.

2. **EFS Mount Issues**
   - The `mount` command failed with “unknown filesystem type 'efs'” because `amazon-efs-utils` was not installed.
   - Resolved by installing `amazon-efs-utils` on the EC2 instance:
     ```bash
     sudo yum install -y amazon-efs-utils
     ```
   - Ensured the mount point `/mnt/efs` existed before mounting.

3. **NFS Connection Timeout**
   - The EC2 instance could not connect to EFS over NFS initially.
   - Verified that the EC2 instance and EFS mount target were in the **same VPC and Availability Zone**.
   - Corrected the **security group settings** to allow inbound TCP traffic on port 2049 from the EC2 instance.

---

## Shared Responsibility Model for EC2 Storage

**AWS Responsibilities:**
- Provides reliable, scalable storage services (EBS, EFS, snapshots).  
- Ensures infrastructure availability, replication (EFS), and network connectivity.  
- Maintains the hypervisor, hardware, and regional redundancy.

## Conclusion
- Completing this project helped me gain confidence in managing AWS EC2 storage. I learned how to create and attach EBS volumes, take snapshots, and mount EFS for shared storage. I also understood the importance of configuring security groups, verifying connections, and applying the shared responsibility model. Overall, this project strengthened my practical understanding of AWS storage management and cloud infrastructure operations.

**Customer Responsibilities:**
- Configuring, mounting, and managing volumes on EC2 instances.  
- Setting up appropriate **security groups** and **network access rules**.  
- Backing up data using snapshots and AMIs, and ensuring proper permissions on files and directories.  
- Monitoring disk usage, handling failover at the instance level, and maintaining the applications using the storage.

