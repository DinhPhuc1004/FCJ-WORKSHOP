---
title: "Week 10 Worklog"
date: 2025-11-10T10:00:00+07:00
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Continue developing Coffee Shop project
* Learn more about AWS services

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Work on Coffee Shop project <br>&emsp; + Integrate AWS Cognito <br>&emsp; + User sign up/sign in <br> - Learn AWS API Gateway <br>&emsp; + REST API <br>&emsp; + API endpoints                     | 11/10/2025 | 11/10/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 3   | - Work on Coffee Shop project <br>&emsp; + Setup X-Ray tracing <br>&emsp; + Monitor performance <br> - Learn AWS EventBridge <br>&emsp; + Event-driven architecture                                  | 11/11/2025 | 11/11/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Work on Coffee Shop project <br>&emsp; + Add payment gateway <br>&emsp; + Order confirmation email <br> - Learn AWS SES <br>&emsp; + Send email service                                             | 11/12/2025 | 11/12/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Work on Coffee Shop project <br>&emsp; + Testing entire system <br>&emsp; + Fix bugs <br> - Learn AWS Secrets Manager <br>&emsp; + Manage credentials                                               | 11/13/2025 | 11/13/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Work on Coffee Shop project <br>&emsp; + Review entire codebase <br>&emsp; + Optimize performance <br> - Learn AWS CloudTrail <br>&emsp; + Audit logs                                               | 11/14/2025 | 11/14/2025      | <https://cloudjourney.awsstudygroup.com/> |


### Week 10 Achievements:

* Coffee Shop project progress (2/3 complete)
  * Successfully integrated Cognito
    * Users can register and login
    * Forgot password working
    * JWT tokens for authentication
  * Setup X-Ray monitoring
    * Trace API calls
    * Identified bottlenecks in database queries
  * Added basic payment gateway
    * Not yet connected to real payment provider
    * Mock payment flow working
  * Order confirmation email with SES
    * Send email when order successful
    * Simple email template
  * Mobile responsive complete
  * Testing and fixed many bugs

* Learned about AWS API Gateway
  * Create REST API endpoints
  * Integration with Lambda
  * Request/response mapping
  * API throttling and rate limiting
  * Haven't applied to project yet

* Learned about AWS EventBridge
  * Event-driven architecture
  * Event rules and targets
  * Schedule expressions
  * Cross-account events
  * Haven't practiced yet

* Learned about AWS SES (Simple Email Service)
  * Send email from application
  * Email templates
  * Verify email addresses
  * Sandbox and production mode
  * Already applied to project for sending emails

* Learned about AWS Secrets Manager
  * Store credentials securely
  * Automatic secrets rotation
  * Integration with RDS
  * Access control with IAM
  * Haven't migrated credentials here yet

* Need to continue
  * Connect real payment provider
  * Improve email templates
  * Add more features to admin panel
  * Performance optimization
  * Security audit
