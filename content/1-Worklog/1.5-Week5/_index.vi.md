---
title: "Worklog Tuần 5"
date: 2025-10-06T10:00:00+07:00
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Họp nhóm và chọn dự án để làm
* Tiếp tục tìm hiểu các dịch vụ AWS

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Họp nhóm <br> - Thảo luận và chốt ý tưởng dự án <br> - Phân công công việc sơ bộ                                                                                                          | 06/10/2025   | 06/10/2025      |
| 3   | - Tìm hiểu CloudFormation <br>&emsp; + Khái niệm Infrastructure as Code <br>&emsp; + Template và Stack <br>&emsp; + Xem ví dụ đơn giản                                                     | 07/10/2025   | 07/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=CloudFormation> |
| 4   | - Tìm hiểu CloudWatch <br>&emsp; + Monitoring và logs <br>&emsp; + Metrics và Alarms <br>&emsp; + Xem dashboard                                                                            | 08/10/2025   | 08/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=CloudWatch> |
| 5   | - Tìm hiểu SNS (Simple Notification Service) <br>&emsp; + Publish/Subscribe model <br>&emsp; + Topic và Subscription <br>&emsp; + Tạo topic đơn giản                                       | 09/10/2025   | 09/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=SNS> |
| 6   | - Tìm hiểu Route 53 <br>&emsp; + DNS là gì <br>&emsp; + Hosted Zone <br>&emsp; + Các loại record cơ bản                                                                                    | 10/10/2025   | 10/10/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=Route53> |


### Kết quả đạt được tuần 5:

* Đã họp nhóm và chốt ý tưởng dự án
  * Thảo luận các ý tưởng khác nhau
  * Chọn được dự án phù hợp với mức độ hiện tại
  * Phân công công việc từng người
  * Tạo timeline sơ bộ

* Hiểu về CloudFormation
  * Infrastructure as Code giúp quản lý tài nguyên bằng code
  * Template định nghĩa các tài nguyên cần tạo
  * Stack là tập hợp các tài nguyên được tạo từ template
  * Có thể tạo lại infrastructure dễ dàng

* Hiểu về CloudWatch
  * Dịch vụ monitoring cho AWS resources
  * Metrics: các chỉ số về tài nguyên (CPU, RAM, ...)
  * Logs: xem logs từ các dịch vụ
  * Alarms: cảnh báo khi vượt ngưỡng

* Hiểu về SNS
  * Dịch vụ gửi thông báo
  * Topic: nơi publish message
  * Subscription: đăng ký nhận message (email, SMS, ...)
  * Phù hợp cho việc gửi notification

* Hiểu về Route 53
  * Dịch vụ DNS của AWS
  * Hosted Zone: nơi quản lý domain
  * Record types: A, CNAME, MX, TXT, ...
  * Chưa thực hành vì chưa có domain

* Cần tìm hiểu thêm:
  * Chi tiết CloudFormation template syntax
  * Cách tích hợp CloudWatch với dự án
  * Routing policy của Route 53


