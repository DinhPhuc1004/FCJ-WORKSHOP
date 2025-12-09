---
title: "Translated Blogs"
date: 2025-09-08T10:00:00+07:00
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section lists and introduces the blogs that have been translated. For example:

### [Blog 1 – Operationalize generative AI applications on AWS: Part II – Architecture Deep Dive](3.1-Blog1/)
This article presents the **LLMOps architecture on AWS** for running **Generative AI** applications in a **serverless** model, illustrated by a use case for creating conversations for **NPCs in games**. The solution enables responses from **foundation models**, **fine-tuned models**, or **RAG (Retrieval-Augmented Generation)** with game-specific context. The architecture uses **Amazon Bedrock** for inference and embedding, **API Gateway + Lambda** to call models, **CodePipeline/CodeCommit** for CI/CD, **SageMaker Pipelines + Step Functions** for automated fine-tuning, and **Amazon OpenSearch** as a vector database for RAG. The entire process—from build, test, fine-tune, evaluation, model registration to production deployment—is automated. The main goal is to help businesses **easily deploy, scale, and operate Generative AI** safely, flexibly, and cost-effectively on AWS.

### [Blog 2 – Build a gen AI–powered financial assistant with Amazon Bedrock multi-agent collaboration](3.2-Blog2/)
This article discusses building a financial assistant using Generative AI on Amazon Bedrock, where multiple AI agents collaborate instead of relying on a single model. Each agent is responsible for tasks such as portfolio creation, financial data research, or report synthesis, improving accuracy and control. The system leverages RAG (Knowledge Base) so AI answers are based on real data (financial reports, FOMC) and uses Lambda, SES for automated report delivery. This approach is well-suited for finance, as it reduces hallucination and makes auditing easier.

### [Blog 3 – Perform per-project cost allocation in Amazon SageMaker Unified Studio](3.3-Blog3/)
This article guides you on **tracking and allocating costs by project in Amazon SageMaker Unified Studio** using **automatic resource tagging**. These tags are used in **Cost Explorer, Data Exports, Athena, and QuickSight** to view costs by project, domain, or environment. This method helps FinOps teams and businesses **better control AI/ML costs**, compare costs across projects, and support **transparent internal back-charging**.

### [Blog 4 – Revolutionizing games with small language model AI companions)](3.4-Blog4/)
This article proposes an **AI Companion for mobile games** powered by **Small Language Models (SLM)** to reduce latency, save resources and costs, instead of embedding AI directly into the game. The companion acts as a **personalized AI coach**, explaining game mechanics, suggesting strategies based on context, and proactively assisting players when they encounter difficulties. By running **on-device** (1–3B parameters) and combining **edge + cloud (Amazon Bedrock)**, the solution maintains game performance, is easy to update, increases player engagement, and lowers the learning curve—especially effective for simulation and multiplayer games.

### [Blog 5 – Enhance API throttling visibility with Amazon QuickSight](3.5-Blog5/)
This article shows how to **monitor API throttling across an entire AWS organization** by **collecting events from CloudTrail via EventBridge**, storing them in **S3**, processing with **Glue + Athena**, and visualizing centrally with Amazon QuickSight. The solution helps businesses **see which APIs, services, and accounts are hitting limits**, optimize API call rates, retry strategies, and reduce risks and costs when scaling systems on AWS.