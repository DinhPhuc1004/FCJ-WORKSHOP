---
title: "Blog 3"
date: 2025-09-08T10:00:00+07:00
weight: 3
chapter: false
pre: "<b> 3.3 </b>"
---

# Perform per-project cost allocation in Amazon SageMaker Unified Studio

Amazon SageMaker Unified Studio provides a unified environment for data and AI development, allowing teams to build, deploy, and monitor analytics, ML, and Generative AI workflows in one workspace. However, since it uses multiple AWS services with different pricing models, **tracking and allocating costs by project** is a major challenge.

This article focuses on **FinOps cost management** by leveraging **automatic resource tagging** combined with **AWS Billing and Cost Management** tools, helping organizations monitor, analyze, and back-charge costs transparently.

---

## Architecture Guidelines

The solution is based on these principles:

* Separation of concerns by function
* Use of automatic tagging to link costs to domains and projects
* Data-driven cost governance
* Leverage managed services, no infrastructure management

The solution revolves around **SageMaker Unified Studio domains and projects**, integrated with AWS Billing & Analytics ecosystem.

---

## Key Microservices Features

* Each microservice handles a specific role in the cost management lifecycle
* Communicate via metadata (tags) instead of tight coupling
* Can scale independently as usage grows
* Suitable for FinOps and internal back-charging models

When defining microservice boundaries, consider:

* **Technical:** scalability, cost query performance
* **Operations:** cost traceability, audit
* **Organization:** responsibilities between AI, Data, and Finance teams

---

## Main Microservices

### Domain & Project Management Microservice

Organizes the workspace:

* SageMaker Unified Studio domain
* Project and project profile
* Environment blueprints (CloudFormation-based)

This microservice defines **logical cost boundaries**, ensuring all resources incurring costs are linked to specific domains and projects.

---

### Tagging and Cost Allocation Microservice

Implements automatic tagging and cost allocation:

* Tags resources based on project and domain metadata
* Integrates with AWS Cost Explorer and Billing reports
* Provides cost visibility and allocation reports

---

### Monitoring and Alerting Microservice

Ensures observability and control:

* Monitors resource usage and costs in real-time
* Alerts on anomalous spending patterns
* Integrates with AWS Budgets and CloudWatch

---

### Data Lake Formation Microservice

Governs data access and security:

* Centralized data lake for storing project data
* Fine-grained access control using AWS Lake Formation
* Integrates with SageMaker for seamless data access

---

## Conclusion

The proposed microservices architecture in this article, combined with the foundational elements from my previous blog post, offers a comprehensive solution for managing project-based costs in Amazon SageMaker Unified Studio. By leveraging automatic resource tagging and AWS's robust billing and cost management tools, organizations can achieve greater financial accountability and optimize their AI and data analytics investments.

In the next installment of this series, I will delve into the specifics of implementing the **Tagging and Cost Allocation Microservice**, including detailed design decisions, challenges faced, and code snippets to help you get started. Stay tuned!

---

## Call to Action

To learn more about the power of Amazon SageMaker Unified Studio and how it can transform your organization's data and AI initiatives, visit the [Amazon SageMaker Unified Studio page](https://aws.amazon.com/sagemaker/unified-studio/). For a deep dive into the technical details of the microservices architecture, access the [GitHub repository](https://github.com/your-repo) containing the code samples and documentation. Let's embark on this data-driven journey together!
