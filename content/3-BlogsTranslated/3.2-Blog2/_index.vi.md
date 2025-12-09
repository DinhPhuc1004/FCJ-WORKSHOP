---
title: "Blog 2"
date: 2025-09-08T10:00:00+07:00
weight: 2
chapter: false
pre: "<b> 3.2 </b>"
---

# Xây dựng trợ lý tài chính được hỗ trợ bởi Gen AI với khả năng cộng tác đa tác nhân trên Amazon Bedrock

Các ứng dụng Generative AI (GenAI) ngày càng được sử dụng rộng rãi trong ngành game để tạo hội thoại động cho NPC và nâng cao trải nghiệm người chơi. Tuy nhiên, thách thức lớn nằm ở việc **vận hành mô hình (LLMOps)** sao cho có thể mở rộng, kiểm soát phiên bản, tự động triển khai và tối ưu chi phí.
Bài viết này trình bày một kiến trúc tham khảo để **vận hành hóa GenAI trên AWS**, sử dụng các dịch vụ gốc (native services) và tiếp cận theo **microservices + serverless**.

---

## Hướng dẫn kiến trúc

Kiến trúc được xây dựng dựa trên nguyên tắc:

* Serverless, không quản lý hạ tầng
* Event-driven, các thành phần kết nối lỏng lẻo
* Mỗi dịch vụ giải quyết một trách nhiệm rõ ràng
* Tự động hóa CI/CD, fine-tuning và RAG

Mặc dù ví dụ áp dụng cho **NPC trong game**, kiến trúc này có thể mở rộng cho mọi ứng dụng Generative AI.

---

## Đặc điểm chung của các microservices trong giải pháp

* Nhỏ, tự chủ và dễ bảo trì
* Giao tiếp qua API hoặc sự kiện
* Tập trung vào một chức năng cụ thể
* Có thể triển khai và mở rộng độc lập

Khi phân tách microservices, cần cân nhắc:

* **Nội tại**: hiệu năng, độ trễ, khả năng mở rộng
* **Bên ngoài**: mức độ phụ thuộc, tần suất thay đổi
* **Con người**: quyền sở hữu nhóm, CI/CD, vận hành

---

## Các microservices chính

### Inference & API microservice

Chịu trách nhiệm xử lý yêu cầu suy luận (inference):

* Amazon API Gateway cung cấp REST API
* AWS Lambda xử lý request và prompt template
* Amazon Bedrock dùng để gọi:

  * Base LLM
  * Fine-tuned LLM
  * Embedding models (cho RAG)

Microservice này cho phép linh hoạt chuyển đổi giữa **base model, custom model hoặc RAG pipeline**.

---

### CI/CD pipeline microservice

Tự động hóa build và triển khai ứng dụng:

* AWS CodeCommit lưu trữ mã nguồn
* AWS CodePipeline build, test và deploy
* Triển khai theo luồng QA → Production
* Pipeline có khả năng **self-mutating** khi thay đổi hạ tầng

Giúp phát hiện sớm lỗi và đảm bảo triển khai an toàn.

---

### Continuous fine-tuning microservice

Phụ trách vòng đời huấn luyện lại mô hình:

* Amazon S3 lưu dữ liệu huấn luyện
* SageMaker Pipelines:

  * Data preprocessing
  * Model fine-tuning
  * Model evaluation
  * Model registration
* AWS Step Functions + Lambda điều phối fine-tuning Bedrock
* SageMaker Model Registry quản lý version mô hình

Cho phép tự động cập nhật mô hình mà không ảnh hưởng hệ thống đang chạy.

---

### RAG & Vector database microservice

Bổ sung ngữ cảnh cho mô hình mà không cần fine-tuning:

* SageMaker Processing Jobs để:

  * Chunk dữ liệu
  * Tạo embeddings
* Amazon Bedrock embedding model
* Amazon OpenSearch Service làm vector database
* AWS Lambda điều phối truy vấn similarity search

Microservice này giúp LLM trả lời dựa trên **tri thức chuyên biệt của game**.

---

## Giao tiếp giữa các microservices

| Phạm vi giao tiếp  | Công nghệ sử dụng          |
| ------------------ | -------------------------- |
| Trong microservice | AWS Lambda, Step Functions |
| Giữa microservices | Amazon EventBridge         |
| Truy cập bên ngoài | Amazon API Gateway         |

Kiến trúc event-driven giúp giảm coupling và hạn chế synchronous calls.

---

## Kết luận

Kiến trúc LLMOps theo microservices này cho phép doanh nghiệp **vận hành ứng dụng Generative AI ở quy mô production**, hỗ trợ CI/CD, fine-tuning và RAG một cách tự động. Cách tiếp cận serverless giúp giảm chi phí vận hành, tăng khả năng mở rộng và dễ áp dụng cho các lĩnh vực ngoài game.

---