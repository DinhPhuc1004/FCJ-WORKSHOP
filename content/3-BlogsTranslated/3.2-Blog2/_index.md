---
title: "Blog 2"
date: 2025-09-08T10:00:00+07:00
weight: 2
chapter: false
pre: "<b> 3.2 </b>"
---

# Build a gen AI–powered financial assistant with Amazon Bedrock multi-agent collaboration

Generative AI (GenAI) applications are increasingly used in gaming to create dynamic NPC conversations and enhance player experience. However, the main challenge is **operationalizing LLMs (LLMOps)** for scalability, version control, automated deployment, and cost optimization.  
This article presents a reference architecture for **operationalizing GenAI on AWS** using native services and a **microservices + serverless** approach.

---

## Architecture Guidelines

The solution is built on these principles:

* Serverless, no infrastructure management
* Event-driven, loosely coupled components
* Each service solves a clear responsibility
* Automated CI/CD, fine-tuning, and RAG

While the example is for **game NPCs**, this architecture can be extended to any Generative AI application.

---

## Key Microservices Features

* Small, autonomous, and easy to maintain
* Communicate via API or events
* Focused on a single function
* Can be deployed and scaled independently

When designing microservices, consider:

* **Internal:** performance, reliability, scalability
* **External:** dependencies, change frequency
* **People:** team ownership, CI/CD, operations

---

## Main Microservices

### Inference & API Microservice

Handles inference requests:

* Amazon API Gateway provides REST API
* AWS Lambda processes requests and prompt templates
* Amazon Bedrock for:
  * Base LLM
  * Fine-tuned LLM
  * Embedding models (for RAG)

This microservice flexibly switches between **base models, custom models, or RAG pipelines**.

---
