---
title: "Worklog Tuần 11"
date: 2025-11-17T10:00:00+07:00
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Hoàn thiện dự án Coffee Shop
* Học thêm về AWS services
* Chuẩn bị demo và tài liệu

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Làm dự án Coffee Shop <br>&emsp; + Hoàn thiện payment integration <br>&emsp; + Test thanh toán <br> - Học AWS WAF <br>&emsp; + Web Application Firewall                                 | 17/11/2025   | 17/11/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 3   | - Làm dự án Coffee Shop <br>&emsp; + Migrate credentials vào Secrets Manager <br>&emsp; + Update security config <br> - Học AWS Backup <br>&emsp; + Backup và restore                     | 18/11/2025   | 18/11/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Làm dự án Coffee Shop <br>&emsp; + Thêm features cho admin <br>&emsp; + Dashboard và reports <br> - Học AWS Cost Explorer <br>&emsp; + Theo dõi chi phí                                 | 19/11/2025   | 19/11/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Làm dự án Coffee Shop <br>&emsp; + Final testing <br>&emsp; + Fix remaining bugs <br> - Học AWS Organizations <br>&emsp; + Multi-account management                                     | 20/11/2025   | 20/11/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Làm dự án Coffee Shop <br>&emsp; + Viết documentation <br>&emsp; + Chuẩn bị demo <br> - Học AWS Well-Architected Framework <br>&emsp; + Best practices                                  | 21/11/2025   | 21/11/2025      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được tuần 11:

* Tiến độ dự án Coffee Shop (sắp hoàn thành)
  * Tính năng chính của dự án:
    * **Frontend:**
      * Trang chủ với danh sách sản phẩm coffee
      * Chi tiết sản phẩm với hình ảnh
      * Giỏ hàng và checkout
      * User authentication (đăng ký, đăng nhập, forgot password)
      * Responsive design cho mobile
      * Search và filter sản phẩm
    * **Backend API:**
      * RESTful API với Express.js
      * Authentication với JWT tokens và AWS Cognito
      * CRUD operations cho products, orders, users
      * Payment processing
      * Order confirmation email với AWS SES
    * **Admin Panel:**
      * Quản lý sản phẩm (thêm, sửa, xóa)
      * Quản lý orders
      * Dashboard với statistics
      * Reports và analytics
      * Role-based access control
    * **Database:**
      * PostgreSQL RDS cho data chính
      * ElastiCache Redis cho caching
      * Optimized queries
    * **Infrastructure:**
      * EC2 instances cho backend
      * S3 cho static files và images
      * CloudFront CDN
      * Application Load Balancer
      * Auto Scaling
      * X-Ray tracing
      * CloudWatch monitoring
  * Hoàn thành trong tuần:
    * Payment integration working
    * Credentials migrated to Secrets Manager
    * Admin dashboard complete với charts
    * All major bugs fixed
    * Documentation started

* Học về AWS WAF (Web Application Firewall)
  * Bảo vệ web application khỏi attacks
  * Rules và rule groups
  * Bot control
  * Rate limiting
  * Chưa apply vào dự án

* Học về AWS Backup
  * Centralized backup service
  * Backup plans và schedules
  * Restore từ backup
  * Cross-region backup
  * Chưa setup cho dự án

* Học về AWS Cost Explorer
  * Phân tích chi phí AWS
  * Cost forecasting
  * Usage reports
  * Budgets và alerts
  * Đã xem chi phí dự án

* Học về AWS Organizations
  * Quản lý nhiều AWS accounts
  * Service Control Policies (SCPs)
  * Consolidated billing
  * Account structure
  * Chưa thực hành

* Học về AWS Well-Architected Framework
  * 6 pillars: Operational Excellence, Security, Reliability, Performance, Cost Optimization, Sustainability
  * Best practices cho architecture
  * Review checklist
  * Đang áp dụng vào dự án

* Cần làm tiếp
  * Viết documentation chi tiết
  * Chuẩn bị slide demo
  * Final security review
  * Performance testing
  * Deploy lên production environment


