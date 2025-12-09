---
title: "Week 6 Worklog"
date: 2025-10-13T10:00:00+07:00
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Work on group project and continue learning AWS
* Learn about new services

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Work on group project <br>&emsp; + Setup basic environment <br>&emsp; + Create VPC and subnets <br> - Learn about Elastic IP <br>&emsp; + Static IP for EC2                                        | 10/13/2025 | 10/13/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=Elastic+IP> |
| 3   | - Work on project <br>&emsp; + Deploy EC2 instances <br>&emsp; + Configure Security Groups <br> - Learn about Auto Scaling <br>&emsp; + Auto scale EC2                                                | 10/14/2025 | 10/14/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=Auto+Scaling> |
| 4   | - Work on project <br>&emsp; + Setup database <br>&emsp; + Test connection <br> - Learn about Systems Manager <br>&emsp; + Parameter Store <br>&emsp; + Store credentials                             | 10/15/2025 | 10/15/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=Systems+Manager> |
| 5   | - Work on project <br>&emsp; + Upload static files to S3 <br>&emsp; + Configure bucket policy <br> - Learn about S3 Lifecycle <br>&emsp; + Auto transition storage classes                            | 10/16/2025 | 10/16/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=S3+Lifecycle> |
| 6   | - Work on project <br>&emsp; + Test features <br>&emsp; + Fix bugs <br> - Learn about CloudFront <br>&emsp; + What is CDN <br>&emsp; + Caching and distribution                                       | 10/17/2025 | 10/17/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=CloudFront> |


### Week 6 Achievements:

* Project progress
  * Setup basic environment on AWS
  * Deploy EC2 and database
  * Upload static files to S3
  * Test basic features
  * Still have many tasks to complete

* Understood Elastic IP
  * Static IP for EC2 instance
  * Doesn't change when restarting instance
  * Can be reassigned to another instance
  * Charged if not in use

* Understood Auto Scaling
  * Automatically increase/decrease EC2 instances
  * Scaling policy based on metrics
  * Launch template defines configuration
  * Helps save costs

* Understood Systems Manager
  * Manage and configure AWS resources
  * Parameter Store: store config and secrets
  * No need to hardcode credentials in code
  * Easy access from EC2, Lambda

* Understood S3 Lifecycle
  * Automatically transition objects between storage classes
  * Standard → Standard-IA → Glacier
  * Save costs for infrequently accessed data
  * Can auto-delete after X days

* Understood CloudFront
  * CDN (Content Delivery Network)
  * Cache content at edge locations
  * Reduce latency for users
  * Integrates with S3

* Need to learn more:
  * Configure Auto Scaling in detail
  * Parameter Store best practices
  * S3 Lifecycle policies for project
