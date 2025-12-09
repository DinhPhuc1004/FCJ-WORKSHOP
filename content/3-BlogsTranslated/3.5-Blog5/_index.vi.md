---
title: "Blog 5"
date: 2025-09-08T10:00:00+07:00
weight: 5
chapter: false
pre: "<b> 3.5 </b>"
---

# Tăng cường khả năng quan sát giới hạn API với Amazon QuickSight

Khi các doanh nghiệp mở rộng khối lượng công việc trên **Amazon Web Services (AWS)**, việc quản lý **giới hạn tốc độ API (API rate limits)** trở thành một thách thức quan trọng. Các giới hạn này khác nhau giữa từng dịch vụ AWS và từng API, xác định số lượng yêu cầu tối đa được phép trong một khoảng thời gian nhất định. Khi vượt quá ngưỡng, API sẽ bị **throttling**, dẫn đến lỗi, gia tăng retry, ảnh hưởng đến độ ổn định hệ thống và làm tăng chi phí vận hành.

Trong bài viết *“Quản lý và giám sát việc điều chỉnh API trong khối lượng công việc của bạn”*, chúng tôi đã trình bày các chiến lược thu thập số liệu API bằng **Amazon CloudWatch** và truy vết sự kiện throttling thông qua **AWS CloudTrail**. Tuy nhiên, việc **tổng hợp, phân tích và trực quan hóa** dữ liệu throttling trên **nhiều tài khoản AWS và nhiều vùng (regions)** lại là một bài toán phức tạp.

Trong bài viết này, tôi sẽ trình bày cách xây dựng một **bảng điều khiển tập trung (centralized dashboard)** bằng **Amazon QuickSight**, giúp bạn có cái nhìn toàn diện về tình trạng **API throttling trên toàn tổ chức**.

---

## Tổng quan giải pháp

Giải pháp tập trung vào việc **thu thập – tổng hợp – phân tích – trực quan hóa** các sự kiện API bị throttling từ nhiều tài khoản AWS khác nhau.

### Luồng dữ liệu tổng quát

1. **AWS CloudTrail** ghi nhận các cuộc gọi API bị throttling dưới dạng **management events**, với trường `errorCode`.
2. CloudTrail gửi các sự kiện này đến **Amazon EventBridge default event bus**.
3. Một **EventBridge rule (filter rule)** lọc các sự kiện liên quan đến throttling.
4. Sự kiện được chuyển tiếp đến **custom EventBridge event bus** trong **tài khoản thu thập dữ liệu (collector account)**.
5. Một **collection rule** chuyển dữ liệu sang **Amazon Kinesis Data Firehose**.
6. Firehose lưu trữ dữ liệu vào **Amazon S3**.
7. **AWS Glue** tạo database và tables phục vụ phân tích.
8. **Amazon Athena** truy vấn dữ liệu.
9. **Amazon QuickSight** trực quan hóa thông tin qua dashboard.

> Lưu ý: Giải pháp này hiện **chỉ hỗ trợ CloudTrail management events**, do CloudTrail chưa gửi data events tới EventBridge tại thời điểm viết bài.

---

## Kiến trúc giải pháp

> *Kiến trúc minh họa cách tổng hợp dữ liệu throttling API trên nhiều tài khoản và vùng AWS.*

Các thành phần chính:

* **AWS CloudTrail** – thu thập sự kiện API
* **Amazon EventBridge** – lọc và định tuyến sự kiện
* **Amazon Kinesis Data Firehose** – gom nhóm và vận chuyển dữ liệu
* **Amazon S3** – lưu trữ dữ liệu thô
* **AWS Glue Data Catalog** – tổ chức metadata
* **Amazon Athena** – truy vấn dữ liệu
* **Amazon QuickSight** – trực quan hóa và phân tích

---

## Yêu cầu tiên quyết

Trước khi triển khai giải pháp, bạn cần chuẩn bị:

* **Amazon QuickSight Enterprise Edition**
* Dung lượng **SPICE** đủ trong QuickSight
* Quyền **Administrator** để triển khai:

  * CloudFormation Stack
  * CloudFormation StackSets
* Một **S3 bucket** trong tài khoản thu thập dữ liệu
* Một **tài khoản thu thập dữ liệu (collector account)**

---

## Triển khai tài nguyên trong tài khoản thu thập dữ liệu

### Bước 1: Triển khai CloudFormation stack

1. Đăng nhập vào **AWS Management Console** của tài khoản thu thập dữ liệu
2. Mở **AWS CloudFormation**
3. Tạo stack mới và cấu hình các tham số sau:

| Tham số                  | Mô tả                                                |
| ------------------------ | ---------------------------------------------------- |
| Stack name               | Định danh duy nhất cho stack                         |
| AWSOrganizationID        | Danh sách AWS Organizations ID được phép gửi sự kiện |
| ApiRateDataCollectionDB  | Tên Glue database                                    |
| AthenaResultBucket       | Bucket lưu kết quả Athena                            |
| DataCollectionBucket     | Bucket lưu dữ liệu throttling                        |
| ErrorCodeFilter          | Danh sách `errorCode` cần lọc                        |
| GlueSourcePartition      | Các partition dịch vụ AWS                            |
| QuickSightAnalysisAuthor | Người dùng QuickSight có quyền author                |
| QuickSightServiceRole    | IAM role cho QuickSight                              |
| ResourcePrefix           | Tiền tố tên tài nguyên                               |

4. Xác nhận quyền IAM
5. Triển khai stack (khoảng **5 phút**)

Sau khi hoàn tất, một **QuickSight Analysis** sẽ được tạo nhưng **chưa có dữ liệu**.

---

## Triển khai tài nguyên trong các tài khoản liên kết

Để thu thập dữ liệu từ nhiều tài khoản và vùng:

1. Đăng nhập tài khoản có quyền **CloudFormation StackSets**
2. Tạo **StackSet** bằng template `LinkedAccountSetup.yaml`
3. Nhập:

   * Account ID của collector account
   * Region triển khai
   * Giá trị `ErrorCodeFilter`
4. Chọn phạm vi triển khai:

   * Toàn bộ Organization
   * Hoặc từng Organizational Unit (OU)
5. Triển khai StackSet

---

## Xác minh giải pháp

### Gửi sự kiện mẫu

1. Đảm bảo `apirate.test` có trong `GlueSourcePartition`
2. Trong EventBridge console của một tài khoản liên kết:

   * Event source: `apirate.test`
   * Detail type: `AWS API Call via CloudTrail`
   * Event detail: JSON mẫu
3. Gửi sự kiện

### Kiểm tra trong QuickSight

1. Mở **QuickSight → Datasets**
2. Chọn dataset `ApiRateLimit-<AccountID>-<Region>`
3. Nhấn **REFRESH NOW**
4. Mở **QuickSight Analysis**
5. Xác nhận sự kiện throttling xuất hiện trên dashboard

---

## Dọn dẹp tài nguyên

Để tránh phát sinh chi phí:

* Xóa **CloudFormation stacks**
* Xóa **CloudFormation StackSets**
* Xóa các tài nguyên liên quan (S3, Glue, Firehose nếu cần)

---

## Kết luận

Bằng cách triển khai bảng điều khiển **API throttling tập trung** với Amazon QuickSight, bạn có thể:

* Quan sát throttling API trên **nhiều tài khoản và nhiều vùng**
* Xác định **API, dịch vụ và tài khoản** bị ảnh hưởng
* Đưa ra **chiến lược retry, throttling handling** hiệu quả hơn
* Tối ưu **hiệu suất ứng dụng và chi phí AWS**

Giải pháp này giúp các đội ngũ vận hành AWS **nâng cao khả năng quan sát (observability)** và chủ động hơn trong việc quản lý giới hạn API ở quy mô doanh nghiệp.

---
