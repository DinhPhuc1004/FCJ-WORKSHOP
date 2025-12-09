---
title: "Worklog Tuần 4"
date: 2025-09-29T10:00:00+07:00
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Tìm hiểu về IAM (Identity and Access Management)
* Làm quen với Lambda và serverless

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Tìm hiểu về IAM <br>&emsp; + IAM là gì và tại sao quan trọng <br>&emsp; + User, Group, Role, Policy <br>&emsp; + Best practices cho IAM                                                 | 29/09/2025   | 29/09/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=IAM> |
| 3   | - **Thực hành IAM:** <br>&emsp; + Tạo IAM user <br>&emsp; + Tạo group và gán policy <br>&emsp; + Thử phân quyền                                                                           | 30/09/2025   | 30/09/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=IAM> |
| 4   | - Tìm hiểu về Lambda <br>&emsp; + Lambda là gì <br>&emsp; + Serverless là gì <br>&emsp; + Use case của Lambda                                                                              | 01/10/2025   | 01/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=Lambda> |
| 5   | - **Thực hành Lambda đơn giản:** <br>&emsp; + Tạo Lambda function đầu tiên <br>&emsp; + Test function <br>&emsp; + Xem CloudWatch logs                                                    | 02/10/2025   | 02/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=Lambda> |


### Kết quả đạt được tuần 4:

* Hiểu về IAM và tầm quan trọng của nó
  * IAM quản lý quyền truy cập vào AWS resources
  * User: tài khoản cá nhân
  * Group: nhóm user có quyền giống nhau
  * Role: quyền tạm thời cho service/user
  * Policy: định nghĩa quyền cụ thể

* Tạo được IAM user và phân quyền
  * Tạo user mới không dùng root account
  * Gán user vào group
  * Attach policy để cấp quyền
  * Test login với user mới

* Hiểu khái niệm Lambda và serverless
  * Lambda chạy code mà không cần quản lý server
  * Chỉ trả tiền khi code chạy
  * Phù hợp cho task ngắn, event-driven
  * Tự động scale

* Tạo được Lambda function đơn giản
  * Viết function Python đơn giản
  * Test function trong console
  * Xem logs trong CloudWatch
  * Hiểu về execution role

* Ôn tập được kiến thức 4 tuần
  * Compute: EC2, Lambda
  * Storage: S3, EBS
  * Networking: VPC, Load Balancer
  * Database: RDS
  * Security: IAM

* Cần học thêm:
  * Lambda trigger và integration
  * IAM policy syntax chi tiết
  * Best practices cho security


