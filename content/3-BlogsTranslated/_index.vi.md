---
title: "Các bài blogs đã dịch"
date: 2025-09-08T10:00:00+07:00
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Tại đây sẽ là phần liệt kê, giới thiệu các blogs mà các bạn đã dịch. Ví dụ:

###  [Blog 1 - Vận hành hóa các ứng dụng Generative AI trên AWS: Phần II – Kiến trúc chuyên sâu](3.1-Blog1/)
Bài viết trình bày kiến trúc **LLMOps trên AWS** để vận hành ứng dụng **Generative AI** theo mô hình **serverless**, minh họa qua use case tạo hội thoại cho **NPC trong game**. Giải pháp cho phép tạo phản hồi từ **mô hình nền tảng**, **mô hình fine-tune**, hoặc **RAG (Retrieval-Augmented Generation)** có ngữ cảnh riêng cho trò chơi. Kiến trúc sử dụng **Amazon Bedrock** cho suy luận và embedding, **API Gateway + Lambda** để gọi model, **CodePipeline/CodeCommit** cho CI/CD, **SageMaker Pipelines + Step Functions** để tự động fine-tuning, và **Amazon OpenSearch** làm vector database cho RAG. Toàn bộ quy trình từ build, test, fine-tune, đánh giá, đăng ký model đến triển khai production đều được tự động hóa. Mục tiêu chính là giúp doanh nghiệp **dễ dàng triển khai, mở rộng và vận hành Generative AI** một cách an toàn, linh hoạt và tiết kiệm chi phí trên AWS.

###  [Blog 2 - Xây dựng trợ lý tài chính được hỗ trợ bởi Gen AI với khả năng cộng tác đa tác nhân trên Amazon Bedrock](3.2-Blog2/)
Bài viết nói về việc xây dựng trợ lý tài chính dùng Generative AI trên Amazon Bedrock, trong đó nhiều AI agent phối hợp với nhau thay vì chỉ dùng một mô hình AI duy nhất. Mỗi agent phụ trách một việc như tạo danh mục đầu tư, nghiên cứu dữ liệu tài chính hoặc tổng hợp báo cáo, giúp tăng độ chính xác và dễ kiểm soát hơn. Hệ thống tận dụng RAG (Knowledge Base) để AI trả lời dựa trên dữ liệu thật (báo cáo tài chính, FOMC) và dùng Lambda, SES để tự động gửi báo cáo. Cách tiếp cận này phù hợp cho lĩnh vực tài chính vì hạn chế hallucination và dễ audit.
###  [Blog 3 - Thực hiện phân bổ chi phí theo từng dự án trong Amazon SageMaker Unified Studio](3.3-Blog3/)
Bài viết hướng dẫn cách **theo dõi và phân bổ chi phí theo từng project trong Amazon SageMaker Unified Studio** bằng cách **tự động gắn thẻ (tags) tài nguyên**. Các thẻ này được dùng trong **Cost Explorer, Data Exports, Athena và QuickSight** để xem chi phí theo project, domain hoặc environment. Cách làm giúp đội FinOps và doanh nghiệp **kiểm soát chi phí AI/ML tốt hơn**, so sánh chi phí giữa các dự án và hỗ trợ **back-charge nội bộ** một cách minh bạch.

###  [Blog 4 - Cách mạng hóa game với AI Companion sử dụng Small Language Models (SLM)](3.4-Blog4/)
Bài viết đề xuất **AI Companion cho game chạy trên smartphone** bằng **Small Language Models (SLM)** để giảm latency, tiết kiệm tài nguyên và chi phí, thay vì nhúng AI trực tiếp vào game. Companion đóng vai trò **AI coach cá nhân hóa**, giải thích cơ chế game, gợi ý chiến thuật theo ngữ cảnh và hỗ trợ chủ động khi người chơi gặp khó. Nhờ chạy **on-device** (1–3B tham số) và kết hợp **edge + cloud (Amazon Bedrock)**, giải pháp giữ hiệu năng game, dễ cập nhật, tăng gắn kết người chơi và hạ rào cản learning curve—đặc biệt hiệu quả cho game mô phỏng và multiplayer.

###  [Blog 5 -Tăng cường khả năng quan sát giới hạn API với Amazon QuickSight](3.5-Blog5/)
Bài viết hướng dẫn cách **theo dõi tình trạng API bị throttling trên toàn tổ chức AWS** bằng cách **thu thập sự kiện từ CloudTrail qua EventBridge**, lưu vào **S3**, xử lý bằng **Glue + Athena** và **trực quan hóa tập trung bằng Amazon QuickSight**. Giải pháp giúp doanh nghiệp **nhìn rõ API nào, dịch vụ nào, tài khoản nào bị vượt giới hạn**, từ đó tối ưu tốc độ gọi API, chiến lược retry và giảm rủi ro sự cố cũng như chi phí khi mở rộng hệ thống trên AWS.