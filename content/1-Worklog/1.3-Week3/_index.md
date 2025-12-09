---
title: "Week 3 Worklog"
date: 2025-09-22T10:00:00+07:00
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Learn about Load Balancer and Auto Scaling
* Get familiar with RDS (Relational Database Service)

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------- | ----------------------------------------- |
| 2   | - Learn about Elastic Load Balancer <br>&emsp; + What is ELB <br>&emsp; + Application Load Balancer vs Network Load Balancer <br>&emsp; + Target Group                               | 09/22/2025 | 09/22/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=load+balancer> |
| 3   | - **Practice following AWS Study Group module:** <br>&emsp; + Create Application Load Balancer <br>&emsp; + Configure Target Group <br>&emsp; + Test load balancing                  | 09/23/2025 | 09/23/2025      | <https://000004.awsstudygroup.com/> <br> <https://www.youtube.com/watch?v=4FpbZw7x8X8> |
| 4   | - Learn about RDS <br>&emsp; + What is RDS <br>&emsp; + RDS vs self-managed database <br>&emsp; + Multi-AZ deployment                                                                | 09/24/2025 | 09/24/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=RDS> |
| 5   | - **Practice following AWS Study Group module:** <br>&emsp; + Create RDS MySQL instance <br>&emsp; + Connect from EC2 to RDS <br>&emsp; + Test database queries                      | 09/25/2025 | 09/25/2025      | <https://000006.awsstudygroup.com/> <br> <https://www.youtube.com/watch?v=VCkVhvD82-o> |
| 6   | - Learn about Auto Scaling <br>&emsp; + What is Auto Scaling Group <br>&emsp; + Launch Template <br>&emsp; + Scaling policies <br> - Try combining ALB + Auto Scaling                | 09/26/2025 | 09/26/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=auto+scaling> |


### Week 3 Achievements:

* Understood Load Balancer
  * Load Balancer distributes traffic to multiple servers
  * ALB: for HTTP/HTTPS, can route by path
  * NLB: for TCP/UDP, high performance
  * Target Group: group of servers receiving traffic

* Created Application Load Balancer
  * Followed AWS Study Group module
  * Created ALB with 2 AZs
  * Configured Target Group with 2 EC2 instances
  * Tested traffic distribution

* Got familiar with RDS
  * RDS helps manage database automatically
  * No need to worry about backup, patching
  * Multi-AZ for high availability
  * Supports multiple DB engines: MySQL, PostgreSQL, etc

* Created RDS instance
  * Followed AWS Study Group module
  * Created RDS MySQL
  * Connected from EC2 successfully
  * Ran basic queries successfully

* Understood Auto Scaling basics
  * Automatically increase/decrease number of EC2s
  * Launch Template: template to create EC2
  * Scaling policy: conditions to scale

* Need to learn more:
  * RDS backup and restore
  * Detailed Auto Scaling policies
  * CloudWatch metrics for monitoring
