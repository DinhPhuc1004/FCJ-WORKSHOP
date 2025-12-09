---
title: "Worklog Tuần 6"
date: 2025-10-13T10:00:00+07:00
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Làm dự án và tiếp tục học về AWS
* Tìm hiểu thêm các dịch vụ mới

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Làm dự án nhóm <br>&emsp; + Setup môi trường cơ bản <br>&emsp; + Tạo VPC và subnet <br> - Tìm hiểu Elastic IP <br>&emsp; + IP tĩnh cho EC2                                             | 13/10/2025   | 13/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=Elastic+IP> |
| 3   | - Làm dự án <br>&emsp; + Deploy EC2 instances <br>&emsp; + Cấu hình Security Groups <br> - Tìm hiểu về Auto Scaling <br>&emsp; + Scale EC2 tự động                                        | 14/10/2025   | 14/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=Auto+Scaling> |
| 4   | - Làm dự án <br>&emsp; + Setup database <br>&emsp; + Test kết nối <br> - Tìm hiểu Systems Manager <br>&emsp; + Parameter Store <br>&emsp; + Lưu credentials                               | 15/10/2025   | 15/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=Systems+Manager> |
| 5   | - Làm dự án <br>&emsp; + Upload static files lên S3 <br>&emsp; + Config bucket policy <br> - Tìm hiểu S3 Lifecycle <br>&emsp; + Tự động chuyển storage class                               | 16/10/2025   | 16/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=S3+Lifecycle> |
| 6   | - Làm dự án <br>&emsp; + Test các chức năng <br>&emsp; + Fix bugs <br> - Tìm hiểu CloudFront <br>&emsp; + CDN là gì <br>&emsp; + Caching và distribution                                  | 17/10/2025   | 17/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=CloudFront> |


### Kết quả đạt được tuần 6:

* Tiến độ dự án
  * Setup được môi trường cơ bản trên AWS
  * Deploy EC2 và database
  * Upload static files lên S3
  * Test các chức năng cơ bản
  * Còn nhiều việc phải làm

* Hiểu về Elastic IP
  * IP tĩnh cho EC2 instance
  * Không đổi khi restart instance
  * Có thể gán cho instance khác
  * Tính phí nếu không sử dụng

* Hiểu về Auto Scaling
  * Tự động tăng giảm số EC2 instances
  * Scaling policy dựa trên metrics
  * Launch template định nghĩa cấu hình
  * Giúp tiết kiệm chi phí

* Hiểu về Systems Manager
  * Quản lý và cấu hình AWS resources
  * Parameter Store: lưu trữ config và secrets
  * Không cần hardcode credentials trong code
  * Truy cập dễ dàng từ EC2, Lambda

* Hiểu về S3 Lifecycle
  * Tự động chuyển objects giữa storage classes
  * Standard → Standard-IA → Glacier
  * Tiết kiệm chi phí cho data ít truy cập
  * Có thể tự động xóa sau X ngày

* Hiểu về CloudFront
  * CDN (Content Delivery Network)
  * Cache content ở edge locations
  * Giảm latency cho users
  * Tích hợp với S3

* Cần học thêm:
  * Cấu hình Auto Scaling chi tiết
  * Parameter Store best practices
  * S3 Lifecycle policies cho dự án


