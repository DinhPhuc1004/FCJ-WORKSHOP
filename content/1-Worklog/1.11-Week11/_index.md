---
title: "Week 11 Worklog"
date: 2025-11-17T10:00:00+07:00
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Complete Coffee Shop project
* Learn more about AWS services
* Prepare demo and documentation

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Work on Coffee Shop project <br>&emsp; + Complete payment integration <br>&emsp; + Test payment <br> - Learn AWS WAF <br>&emsp; + Web Application Firewall                                         | 11/17/2025 | 11/17/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 3   | - Work on Coffee Shop project <br>&emsp; + Migrate credentials to Secrets Manager <br>&emsp; + Update security config <br> - Learn AWS Backup <br>&emsp; + Backup and restore                        | 11/18/2025 | 11/18/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Work on Coffee Shop project <br>&emsp; + Add features to admin <br>&emsp; + Dashboard and reports <br> - Learn AWS Cost Explorer <br>&emsp; + Track costs                                           | 11/19/2025 | 11/19/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Work on Coffee Shop project <br>&emsp; + Final testing <br>&emsp; + Fix remaining bugs <br> - Learn AWS Organizations <br>&emsp; + Multi-account management                                         | 11/20/2025 | 11/20/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Work on Coffee Shop project <br>&emsp; + Write documentation <br>&emsp; + Prepare demo <br> - Learn AWS Well-Architected Framework <br>&emsp; + Best practices                                      | 11/21/2025 | 11/21/2025      | <https://cloudjourney.awsstudygroup.com/> |


### Week 11 Achievements:

* Coffee Shop project progress (near completion)
  * Main project features:
    * **Frontend:**
      * Homepage with coffee product list
      * Product details with images
      * Shopping cart and checkout
      * User authentication (register, login, forgot password)
      * Responsive design for mobile
      * Product search and filter
    * **Backend API:**
      * RESTful API with Express.js
      * Authentication with JWT tokens and AWS Cognito
      * CRUD operations for products, orders, users
      * Payment processing
      * Order confirmation email with AWS SES
    * **Admin Panel:**
      * Product management (add, edit, delete)
      * Order management
      * Dashboard with statistics
      * Reports and analytics
      * Role-based access control
    * **Database:**
      * PostgreSQL RDS for main data
      * ElastiCache Redis for caching
      * Optimized queries
    * **Infrastructure:**
      * EC2 instances for backend
      * S3 for static files and images
      * CloudFront CDN
      * Application Load Balancer
      * Auto Scaling
      * X-Ray tracing
      * CloudWatch monitoring
  * Completed this week:
    * Payment integration working
    * Credentials migrated to Secrets Manager
    * Admin dashboard complete with charts
    * All major bugs fixed
    * Documentation started

* Learned about AWS WAF (Web Application Firewall)
  * Protect web application from attacks
  * Rules and rule groups
  * Bot control
  * Rate limiting
  * Haven't applied to project yet

* Learned about AWS Backup
  * Centralized backup service
  * Backup plans and schedules
  * Restore from backup
  * Cross-region backup
  * Haven't setup for project yet

* Learned about AWS Cost Explorer
  * Analyze AWS costs
  * Cost forecasting
  * Usage reports
  * Budgets and alerts
  * Already checked project costs

* Learned about AWS Organizations
  * Manage multiple AWS accounts
  * Service Control Policies (SCPs)
  * Consolidated billing
  * Account structure
  * Haven't practiced yet

* Learned about AWS Well-Architected Framework
  * 6 pillars: Operational Excellence, Security, Reliability, Performance, Cost Optimization, Sustainability
  * Best practices for architecture
  * Review checklist
  * Applying to project

* Need to continue
  * Write detailed documentation
  * Prepare demo slides
  * Final security review
  * Performance testing
  * Deploy to production environment
