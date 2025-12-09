---
title: "Worklog Tuần 2"
date: 2025-09-15T10:00:00+07:00
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Tìm hiểu về VPC và networking trên AWS
* Thực hành làm việc với S3 storage

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Tìm hiểu về VPC <br>&emsp; + VPC là gì <br>&emsp; + Subnet, Route Table <br>&emsp; + Internet Gateway                                                                                    | 15/09/2025   | 15/09/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=VPC> |
| 3   | - **Thực hành VPC:** <br>&emsp; + Tạo VPC đầu tiên <br>&emsp; + Tạo public và private subnet <br>&emsp; + Gắn Internet Gateway                                                             | 16/09/2025   | 16/09/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=VPC> |
| 4   | - Tìm hiểu về S3 <br>&emsp; + S3 là gì và use case <br>&emsp; + Bucket và object <br>&emsp; + S3 storage classes                                                                           | 17/09/2025   | 17/09/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=S3> |
| 5   | - **Thực hành S3:** <br>&emsp; + Tạo S3 bucket <br>&emsp; + Upload/download files <br>&emsp; + Cấu hình bucket policy                                                                      | 18/09/2025   | 18/09/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=S3> |
| 6   | - Thử kết hợp EC2 với VPC <br>&emsp; + Launch EC2 trong VPC tự tạo <br>&emsp; + Test kết nối từ EC2 ra Internet <br>&emsp; + Truy cập S3 từ EC2                                            | 19/09/2025   | 19/09/2025      | <https://cloudjourney.awsstudygroup.com/> <br> <https://www.youtube.com/@AWSStudyGroup/search?query=VPC+EC2> |


### Kết quả đạt được tuần 2:

* Hiểu được VPC và networking cơ bản
  * VPC giúp tạo mạng riêng trên AWS
  * Public subnet: có thể truy cập Internet
  * Private subnet: chỉ giao tiếp nội bộ
  * Internet Gateway: cổng kết nối Internet

* Tạo được VPC đầu tiên
  * Tạo VPC với CIDR block 10.0.0.0/16
  * Chia subnet: public (10.0.1.0/24) và private (10.0.2.0/24)
  * Cấu hình route table
  * Gắn Internet Gateway

* Làm việc được với S3
  * Tạo bucket và upload file
  * Hiểu về S3 storage classes (Standard, IA, Glacier)
  * Cấu hình bucket policy để public/private
  * Sử dụng AWS CLI để làm việc với S3

* Launch EC2 trong VPC tự tạo
  * Chọn đúng subnet khi tạo EC2
  * EC2 trong public subnet có thể SSH được
  * Truy cập S3 từ EC2 bằng AWS CLI

* Cần học thêm:
  * NAT Gateway để private subnet ra Internet
  * Security Group vs NACL khác nhau thế nào
  * S3 versioning và lifecycle policy


