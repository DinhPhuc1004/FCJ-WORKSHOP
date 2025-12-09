---
title: "Blog 1"
date: 2025-09-08T10:00:00+07:00
weight: 1
chapter: false
pre: "<b> 3.1 </b>"
---

# Vận hành hóa các ứng dụng Generative AI trên AWS: Phần II – Kiến trúc chuyên sâu

Giải pháp này minh họa cách **vận hành (operationalize) ứng dụng Generative AI** trên AWS, trong bối cảnh **tạo hội thoại cho NPC trong game**, nhưng có thể áp dụng cho mọi ứng dụng GenAI. Kiến trúc được thiết kế **serverless, mở rộng tự động và trả phí theo mức sử dụng**.

---

## Hướng dẫn kiến trúc

Kiến trúc được chia thành các **khối chức năng độc lập**, mỗi khối giải quyết một nhiệm vụ riêng trong vòng đời LLMOps:

* Gọi mô hình (Inference)
* CI/CD & triển khai
* Tinh chỉnh mô hình liên tục
* RAG (Retrieval-Augmented Generation)

Các thành phần giao tiếp với nhau theo **event-driven architecture**, giúp hệ thống linh hoạt và dễ mở rộng.

---

## Các microservices chính

### API & Inference microservice

* Amazon API Gateway làm cổng giao tiếp
* AWS Lambda xử lý request và prompt template
* Amazon Bedrock để suy luận với:

  * Base LLM
  * Fine-tuned LLM
  * Embedding models (cho RAG)

Cung cấp API thống nhất để gọi mô hình GenAI.

---

### CI/CD pipeline microservice

* AWS CodeCommit: lưu trữ mã nguồn
* AWS CodePipeline: build, test, deploy
* Triển khai theo thứ tự QA → Production
* Pipeline có khả năng **self-mutating** khi hạ tầng thay đổi

Đảm bảo thay đổi mã và hạ tầng được tự động kiểm thử và phát hành an toàn.

---

### Continuous fine-tuning microservice

* Amazon S3: lưu dữ liệu huấn luyện
* SageMaker Pipelines:

  * Data preprocessing
  * Fine-tuning
  * Model evaluation
  * Model registration
* AWS Step Functions + Lambda: điều phối fine-tuning Bedrock
* SageMaker Model Registry: quản lý version mô hình

Tự động hóa toàn bộ vòng đời tinh chỉnh mô hình.

---

### RAG & vector database microservice

* SageMaker Processing Job: chunk dữ liệu & tạo embeddings
* Amazon Bedrock embedding model
* Amazon OpenSearch Service: vector database
* AWS Lambda: orchestration RAG pipeline

Bổ sung ngữ cảnh động cho LLM mà không cần fine-tuning.

---

## Kết luận

Kiến trúc này cho phép **đóng gói GenAI thành các microservices rõ ràng**, hỗ trợ CI/CD, fine-tuning và RAG ở quy mô production. Dù ví dụ tập trung vào game NPC, mô hình LLMOps này **có thể tái sử dụng cho mọi ứng dụng Generative AI trên AWS**.

---
