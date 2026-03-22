#  Set Up AWS Backup Plan for EC2 and RDS

This project demonstrates how to implement a **centralized backup and recovery strategy** for AWS resources using **AWS Backup**.

The goal of this project was to protect critical infrastructure — an **EC2 instance** and an **RDS MySQL database** — by configuring an automated backup plan and validating recovery points.



##  Architecture

```
User  
 ↓  
AWS Console / CLI  
 ↓  
AWS Backup Service  
 ↓  
Backup Plan (Rules: Frequency, Retention, Lifecycle)  
 ↓  
Backup Vault (Stores Recovery Points)  
 ↓  
-----------------------------------------------------------------  
|                                                 |  
EC2 Instance                               RDS Instance  
(Web Server + Sample Data)                 (Database + Tables)  
-----------------------------------------------------------------

```
![architecture_dia](images/architecture_dia.jpeg)


##  AWS Services Used

| Service       | Purpose                                          |
|---------------|--------------------------------------------------|
| Amazon EC2    | Web server hosting sample application data       |
| Amazon RDS    | Managed MySQL database with sample records       |
| AWS Backup    | Centralized automated backup management          |
| AWS IAM       | Role-based access control for backup operations  |



##  Project Implementation

### 1️. Infrastructure Setup

#### EC2 Instance

An EC2 instance (`backup-ec2`) was launched to serve as the resource to be backed up.

- **Instance type:** `t2.micro`
- **Region / AZ:** `us-east-1b`
- **Status:** Running  | 2/2 checks passed

![EC2 Instance Running](images/p_2_ec2_instance.png)

#### RDS Database

An RDS MySQL instance (`backup-db`) was created and verified as available.

- **Engine:** MySQL Community
- **Role:** Instance
- **Status:** Available 

![RDS Instance Available](images/p_2_rds_instance.png)

---

### 2️. AWS Backup Configuration

#### Backup Plan

A backup plan was created with the following configuration:

| Setting            | Value                      |
|--------------------|----------------------------|
| Backup Plan Name   | `project-backup-plan`      |
| Backup Rule        | `daily-backup-rule`        |
| Backup Vault       | `project-backup-vault`     |
| Frequency          | Daily                      |
| Retention Period   | 7 Days                     |

![AWS Backup Plan Configuration](images/p_2_backup_plan.png)



### 3️. Resource Assignment

Both the EC2 instance and the RDS database were assigned to the backup plan under the resource assignment named `project-resources`.

| Resource Type | ARN                                                             |
|---------------|-----------------------------------------------------------------|
| EC2 Instance  | `arn:aws:ec2:us-east-1:024268545940:instance/i-0c6b09472a52e5e43` |
| RDS Database  | `arn:aws:rds:us-east-1:024268545940:db:backup-db`              |

**IAM Role:** `AWSBackupDefaultServiceRole`

![Resource Assignment](images/p_2_resource_assignment.png)



### 4️. Backup Validation

An on-demand backup was triggered to validate the plan. Both jobs completed successfully.

| Backup Job ID                              | Resource    | Status      | Message  |
|--------------------------------------------|-------------|-------------|----------|
| `0fa3de52-4d8a-4cc6-ba0c-9d4d61291ffa`     | backup-db   |  Completed | Success  |
| `a6ef9bad-bf04-4913-8735-fccba0ce4af4`     | backup-ec2  |  Completed | Success  |

![Backup Jobs Completed](images/p_2_backup_job.png)



### 5️. Recovery Points

Both recovery points were stored in the `project-backup-vault` and verified as complete.

| Recovery Point                                        | Resource    | Status      |
|-------------------------------------------------------|-------------|-------------|
| `awsbackup:job-0fa3de52-4d8a-4cc6-ba0c-9d4d61291ffa` | backup-db   |  Completed |
| `image/ami-07369d89d2fc2ac6e`                         | backup-ec2  |  Completed |

![Recovery Points in Vault](images/p_2_recovery_points.png)



##  Challenges & Fixes

| Challenge                                | Fix Applied                                              |
|------------------------------------------|----------------------------------------------------------|
| IAM role permissions for backup service  | Used `AWSBackupDefaultServiceRole` with correct policies |
| RDS backup not triggering initially      | Verified RDS ARN format in resource assignment           |
| Backup vault not appearing               | Re-navigated to correct AWS region in console            |



##  Conclusion

This project successfully demonstrated how to implement a **centralized backup strategy on AWS** using **AWS Backup**.

- By configuring an automated backup plan with a daily schedule, assigning both an **EC2 instance** and an **RDS MySQL database** as protected resources, and validating recovery points inside a secure backup vault — the project proves that critical cloud infrastructure can be **reliably protected against data loss** with minimal manual effort.

- This hands-on setup builds a strong foundation for designing **disaster-recovery-ready AWS architectures** in real-world environments.



##  Author

**Prerana Lambhate**  
Cloud & DevOps Learner

📧 Email: preranalambhate@gmail.com  
🔗 LinkedIn: https://in.linkedin.com/in/prerana-lambhate-    
🌐 Portfolio: https://www.techprerana.cloud  
✍️ Medium: https://medium.com/@preranalambhate
