---
title: "Worklog Tuần 10"
date: 2025-11-10T10:00:00+07:00
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Tiếp tục phát triển dự án Coffee Shop
* Học thêm về AWS services

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Làm dự án Coffee Shop <br>&emsp; + Tích hợp AWS Cognito <br>&emsp; + User sign up/sign in <br> - Học AWS API Gateway <br>&emsp; + REST API <br>&emsp; + API endpoints                   | 10/11/2025   | 10/11/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 3   | - Làm dự án Coffee Shop <br>&emsp; + Setup X-Ray tracing <br>&emsp; + Monitor performance <br> - Học AWS EventBridge <br>&emsp; + Event-driven architecture                               | 11/11/2025   | 11/11/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Làm dự án Coffee Shop <br>&emsp; + Thêm payment gateway <br>&emsp; + Order confirmation email <br> - Học AWS SES <br>&emsp; + Send email service                                         | 12/11/2025   | 12/11/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Làm dự án Coffee Shop <br>&emsp; + Testing toàn bộ hệ thống <br>&emsp; + Fix bugs <br> - Học AWS Secrets Manager <br>&emsp; + Quản lý credentials                                       | 13/11/2025   | 13/11/2025      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Làm dự án Coffee Shop <br>&emsp; + Review code toàn bộ <br>&emsp; + Optimize performance <br> - Học AWS CloudTrail <br>&emsp; + Audit logs                                              | 14/11/2025   | 14/11/2025      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được tuần 10:

* Tiến độ dự án Coffee Shop (hoàn thành 2/3)
  * Tích hợp Cognito thành công
    * User có thể đăng ký, đăng nhập
    * Forgot password working
    * JWT tokens cho authentication
  * Setup X-Ray monitoring
    * Trace các API calls
    * Nhìn thấy bottlenecks ở database queries
  * Thêm payment gateway cơ bản
    * Chưa connect real payment provider
    * Mock payment flow hoạt động
  * Order confirmation email với SES
    * Gửi email khi order thành công
    * Template email đơn giản
  * Responsive mobile hoàn thiện
  * Testing và fix nhiều bugs

* Học về AWS API Gateway
  * Tạo REST API endpoints
  * Integration với Lambda
  * Request/response mapping
  * API throttling và rate limiting
  * Chưa áp dụng vào dự án

* Học về AWS EventBridge
  * Event-driven architecture
  * Event rules và targets
  * Schedule expressions
  * Cross-account events
  * Chưa thực hành

* Học về AWS SES (Simple Email Service)
  * Send email từ application
  * Email templates
  * Verify email addresses
  * Sandbox và production mode
  * Đã apply vào dự án để gửi email

* Học về AWS Secrets Manager
  * Lưu trữ credentials an toàn
  * Rotation secrets tự động
  * Integration với RDS
  * Access control với IAM
  * Chưa migrate credentials vào đây

* Cần làm tiếp
  * Connect real payment provider
  * Improve email templates
  * Add more features cho admin panel
  * Performance optimization
  * Security audit


