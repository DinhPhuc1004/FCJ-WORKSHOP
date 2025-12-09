---
title: "Blog 1"
date: 2025-09-08T10:00:00+07:00
weight: 1
chapter: false
pre: "<b> 3.1 </b>"
---

# Operationalize generative AI applications on AWS: Part II – Architecture Deep Dive

This solution demonstrates how to **operationalize Generative AI applications** on AWS, using the example of **creating conversations for NPCs in games**, but it can be applied to any GenAI use case. The architecture is designed to be **serverless, auto-scaling, and pay-as-you-go**.

---

## Architecture Overview

The architecture is divided into **independent functional blocks**, each responsible for a specific task in the LLMOps lifecycle:

* Model inference
* CI/CD & deployment
* Continuous fine-tuning
* RAG (Retrieval-Augmented Generation)

All components communicate via an **event-driven architecture**, making the system flexible and easy to scale.

---

## Main Microservices

### API & Inference Microservice

* Amazon API Gateway as the entry point
* AWS Lambda for request handling and prompt templating
* Amazon Bedrock for inference with:

  * Base LLM
  * Fine-tuned LLM
  * Embedding models (for RAG)

Provides a unified API for GenAI model invocation.

---

### CI/CD Pipeline Microservice

* AWS CodeCommit: source code repository
* AWS CodePipeline: build, test, deploy
* Deployment flow: QA → Production
* The pipeline is **self-mutating** when infrastructure changes

Ensures that code and infrastructure changes are automatically tested and safely released.

---

### Continuous Fine-Tuning Microservice

* Amazon S3: stores training data
* SageMaker Pipelines:

  * Data preprocessing
  * Fine-tuning
  * Model evaluation
  * Model registration
* AWS Step Functions + Lambda: orchestrate Bedrock fine-tuning
* SageMaker Model Registry: manage model versions

Automates the entire fine-tuning lifecycle.

---

### RAG & Vector Database Microservice

* SageMaker Processing Job: chunk data & create embeddings
* Amazon Bedrock embedding model
* Amazon OpenSearch Service: vector database
* AWS Lambda: orchestrates the RAG pipeline

Adds dynamic context to LLMs without the need for fine-tuning.

---

## Conclusion

This architecture enables **packaging GenAI as clear microservices**, supporting CI/CD, fine-tuning, and RAG at production scale. While the example focuses on game NPCs, this LLMOps model **can be reused for any Generative AI application on AWS**.

---
