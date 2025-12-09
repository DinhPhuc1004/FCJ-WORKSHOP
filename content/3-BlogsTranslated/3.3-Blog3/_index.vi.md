---
title: "Blog 3"
date: 2025-09-08T10:00:00+07:00
weight: 3
chapter: false
pre: "<b> 3.3 </b>"
---

# Thực hiện phân bổ chi phí theo từng dự án trong Amazon SageMaker Unified Studio

Amazon SageMaker Unified Studio cung cấp một môi trường hợp nhất để phát triển dữ liệu và AI, cho phép các nhóm xây dựng, triển khai và giám sát workflow phân tích, ML và Generative AI trong cùng một không gian làm việc. Tuy nhiên, do nền tảng này sử dụng nhiều dịch vụ AWS với mô hình tính phí khác nhau, việc **theo dõi và phân bổ chi phí theo từng dự án (project)** là một thách thức lớn.

Giải pháp trong bài viết này tập trung vào việc **vận hành quản lý chi phí (FinOps)** bằng cách tận dụng **resource tagging tự động**, kết hợp với các công cụ **AWS Billing and Cost Management**, giúp doanh nghiệp giám sát, phân tách và back-charge chi phí một cách minh bạch.

---

## Hướng dẫn kiến trúc

Kiến trúc giải pháp dựa trên các nguyên tắc sau:

* Tách biệt trách nhiệm theo từng chức năng (separation of concerns)
* Sử dụng tagging tự động để liên kết chi phí với domain và project
* Phân tích chi phí dựa trên dữ liệu (data-driven cost governance)
* Tận dụng các dịch vụ managed, không cần quản lý hạ tầng

Giải pháp được xây dựng xoay quanh **SageMaker Unified Studio domains và projects**, kết hợp với hệ sinh thái Billing & Analytics của AWS.

---

## Đặc điểm chung của các microservices trong giải pháp

* Mỗi microservice đảm nhiệm một vai trò riêng trong vòng đời quản lý chi phí
* Giao tiếp thông qua metadata (tags) thay vì phụ thuộc chặt chẽ vào nhau
* Có thể mở rộng độc lập theo quy mô sử dụng
* Phù hợp với mô hình FinOps và back charging nội bộ

Khi phân chia ranh giới microservices, cần cân nhắc:

* **Kỹ thuật**: khả năng mở rộng, độ trễ truy vấn chi phí
* **Vận hành**: truy vết chi phí, audit
* **Tổ chức**: trách nhiệm giữa nhóm AI, Data và Finance

---

## Các microservices chính

### Domain & Project management microservice

Chịu trách nhiệm tổ chức không gian làm việc:

* SageMaker Unified Studio domain
* Project và project profile
* Environment blueprints (CloudFormation-based)

Microservice này định nghĩa **ranh giới chi phí logic**, nơi mọi tài nguyên phát sinh chi phí đều được gắn với domain và project cụ thể.

---

### Resource provisioning & tagging microservice

Phụ trách cấp phát tài nguyên và gắn thẻ:

* CloudFormation stack từ environment blueprints
* Tự động gắn các tag:

  * AmazonDataZoneDomain
  * AmazonDataZoneProject
  * AmazonDataZoneEnvironment
  * AmazonDataZoneBlueprint

Đây là **nền tảng cốt lõi** cho toàn bộ cơ chế phân bổ chi phí.

---

### Cost allocation configuration microservice

Quản lý cấu hình chi phí ở cấp tổ chức:

* AWS Billing and Cost Management
* Kích hoạt cost allocation tags
* (Tùy chọn) Thực hiện backfill cho dữ liệu lịch sử

Microservice này đảm bảo các tag được **AWS Billing hiểu và sử dụng** trong báo cáo chi phí.

---

### Cost ingestion & storage microservice

Thu thập và lưu trữ dữ liệu chi phí:

* AWS Cost and Usage Report (CUR) hoặc Data Exports
* Amazon S3 lưu trữ dữ liệu chi phí
* Amazon Athena để truy vấn bằng SQL

Cho phép phân tích chi phí chi tiết theo:

* Project
* Domain
* Service
* Product family

---

### Cost analysis microservice

Phân tích và tổng hợp chi phí:

* AWS Cost Explorer cho phân tích nhanh
* Athena cho truy vấn tùy chỉnh
* Lọc và nhóm chi phí theo tag AmazonDataZoneProject

Microservice này phục vụ nhu cầu của **FinOps, Finance và Business Analysts**.

---

### Cost visualization & reporting microservice

Trực quan hóa và báo cáo chi phí:

* Amazon QuickSight
* Dashboard theo:

  * Chi phí theo project
  * Chi phí theo service
  * Biến động chi phí theo thời gian (MoM)
* Báo cáo tự động gửi email cho stakeholders

Giúp chuyển đổi dữ liệu chi phí thành **insight dễ hiểu ở quy mô doanh nghiệp**.

---

## Giao tiếp giữa các microservices

| Phạm vi             | Công nghệ              |
| ------------------- | ---------------------- |
| Cấp phát tài nguyên | AWS CloudFormation     |
| Gắn metadata        | Resource tags          |
| Thu thập chi phí    | CUR / Data Exports     |
| Phân tích           | Athena / Cost Explorer |
| Trực quan hóa       | Amazon QuickSight      |

Kiến trúc này **giảm tối đa coupling**, vì các microservices kết nối với nhau thông qua dữ liệu chi phí và metadata.

---

## Kết luận

Giải pháp phân bổ chi phí trong Amazon SageMaker Unified Studio cho phép doanh nghiệp:

* Theo dõi chi phí AI và phân tích dữ liệu theo từng project
* Áp dụng best practices FinOps
* Thực hiện back charging nội bộ minh bạch
* Mở rộng quản lý chi phí mà không làm phức tạp kiến trúc

Cách tiếp cận theo microservices giúp kiểm soát chi phí hiệu quả trong các tổ chức sử dụng SageMaker ở **quy mô lớn và đa nhóm**.

---
