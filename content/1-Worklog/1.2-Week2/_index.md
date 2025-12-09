---
title: "Week 2 Worklog"
date: 2025-09-15T10:00:00+07:00
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Learn about VPC and networking on AWS
* Practice working with S3 storage

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 2   | - Learn about VPC <br>&emsp; + What is VPC <br>&emsp; + Subnet, Route Table <br>&emsp; + Internet Gateway                                                                             | 09/15/2025 | 09/15/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=VPC> |
| 3   | - **VPC Practice:** <br>&emsp; + Create first VPC <br>&emsp; + Create public and private subnets <br>&emsp; + Attach Internet Gateway                                                 | 09/16/2025 | 09/16/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=VPC> |
| 4   | - Learn about S3 <br>&emsp; + What is S3 and use cases <br>&emsp; + Bucket and object <br>&emsp; + S3 storage classes                                                                 | 09/17/2025 | 09/17/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=S3> |
| 5   | - **S3 Practice:** <br>&emsp; + Create S3 bucket <br>&emsp; + Upload/download files <br>&emsp; + Configure bucket policy                                                              | 09/18/2025 | 09/18/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=S3> |
| 6   | - Try combining EC2 with VPC <br>&emsp; + Launch EC2 in custom VPC <br>&emsp; + Test connection from EC2 to Internet <br>&emsp; + Access S3 from EC2                                  | 09/19/2025 | 09/19/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=VPC+EC2> |


### Week 2 Achievements:

* Understood VPC and basic networking
  * VPC helps create private network on AWS
  * Public subnet: can access Internet
  * Private subnet: internal communication only
  * Internet Gateway: gateway to connect to Internet

* Created first VPC
  * Created VPC with CIDR block 10.0.0.0/16
  * Divided subnets: public (10.0.1.0/24) and private (10.0.2.0/24)
  * Configured route table
  * Attached Internet Gateway

* Able to work with S3
  * Created bucket and uploaded files
  * Understood S3 storage classes (Standard, IA, Glacier)
  * Configured bucket policy for public/private
  * Used AWS CLI to work with S3

* Launched EC2 in custom VPC
  * Selected correct subnet when creating EC2
  * EC2 in public subnet can be SSH'd into
  * Accessed S3 from EC2 using AWS CLI

* Need to learn more:
  * NAT Gateway for private subnet Internet access
  * Difference between Security Group and NACL
  * S3 versioning and lifecycle policy
