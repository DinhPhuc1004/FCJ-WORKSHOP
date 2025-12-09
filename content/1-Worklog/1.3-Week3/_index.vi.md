---
title: "Worklog Tuần 3"
date: 2025-09-22T10:00:00+07:00
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tìm hiểu về Load Balancer và Auto Scaling
* Làm quen với RDS (Relational Database Service)

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Tìm hiểu về Elastic Load Balancer <br>&emsp; + ELB là gì <br>&emsp; + Application Load Balancer vs Network Load Balancer <br>&emsp; + Target Group                                      | 22/09/2025   | 22/09/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=load+balancer> |
| 3   | - **Thực hành theo module AWS Study Group:** <br>&emsp; + Tạo Application Load Balancer <br>&emsp; + Cấu hình Target Group <br>&emsp; + Test load balancing                               | 23/09/2025   | 23/09/2025      | <https://000004.awsstudygroup.com/> <br> <https://www.youtube.com/watch?v=4FpbZw7x8X8> |
| 4   | - Tìm hiểu về RDS <br>&emsp; + RDS là gì <br>&emsp; + RDS vs tự cài database <br>&emsp; + Multi-AZ deployment                                                                              | 24/09/2025   | 24/09/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=RDS> |
| 5   | - **Thực hành theo module AWS Study Group:** <br>&emsp; + Tạo RDS MySQL instance <br>&emsp; + Kết nối từ EC2 đến RDS <br>&emsp; + Test query database                                     | 25/09/2025   | 25/09/2025      | <https://000006.awsstudygroup.com/> <br> <https://www.youtube.com/watch?v=VCkVhvD82-o> |
| 6   | - Tìm hiểu Auto Scaling <br>&emsp; + Auto Scaling Group là gì <br>&emsp; + Launch Template <br>&emsp; + Scaling policies <br> - Thử kết hợp ALB + Auto Scaling                            | 26/09/2025   | 26/09/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=auto+scaling> |


### Kết quả đạt được tuần 3:

* Hiểu về Load Balancer
  * Load Balancer phân phối traffic đến nhiều server
  * ALB: cho HTTP/HTTPS, có thể routing theo path
  * NLB: cho TCP/UDP, performance cao
  * Target Group: nhóm các server nhận traffic

* Tạo được Application Load Balancer
  * Làm theo module của AWS Study Group
  * Tạo ALB với 2 AZ
  * Cấu hình Target Group với 2 EC2
  * Test traffic được phân phối đều

* Làm quen với RDS
  * RDS giúp quản lý database tự động
  * Không cần lo backup, patching
  * Multi-AZ cho high availability
  * Hỗ trợ nhiều DB engine: MySQL, PostgreSQL, etc

* Tạo được RDS instance
  * Làm theo module của AWS Study Group
  * Tạo RDS MySQL
  * Kết nối từ EC2 được
  * Chạy query cơ bản thành công

* Hiểu sơ về Auto Scaling
  * Tự động tăng/giảm số lượng EC2
  * Launch Template: template để tạo EC2
  * Scaling policy: điều kiện để scale

* Cần học thêm:
  * RDS backup và restore
  * Auto Scaling policies chi tiết
  * CloudWatch metrics để monitor


