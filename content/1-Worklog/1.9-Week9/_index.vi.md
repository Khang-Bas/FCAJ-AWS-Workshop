---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

- Nghiên cứu kiến trúc hướng sự kiện với Amazon SNS và SQS, triển khai container qua Docker và Amazon ECS cùng lưu trữ lai với AWS Storage Gateway.
- Xây dựng quy trình CI/CD tự động cho ECS và EC2 thông qua GitLab CI, GitHub Actions, CodeBuild và CodePipeline.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Xây dựng kiến trúc hướng sự kiện với Amazon SNS và SQS** <br> - Triển khai hệ thống đặt hàng serverless kết hợp Amazon S3, AWS Lambda Function URL, Amazon SNS topic và các hàng đợi Amazon SQS để tách biệt thành phần gửi và nhận theo mô hình fan-out. <br> - Cấu hình các bộ lọc tin nhắn SNS filter policy từ cơ bản đến nâng cao để định tuyến đơn hàng VIP vào hàng đợi riêng, cô lập tin nhắn lỗi bằng Dead-Letter Queue và dọn dẹp tài nguyên. | 09/11/2026 | 09/11/2026 | - [Module 9 - 1: Xây dựng kiến trúc hướng sự kiện với SNS và SQS](https://000077.awsfcaj.com/) |
| 2 | **Triển khai ứng dụng container với Docker trên AWS** <br> - Kiểm thử ứng dụng trên môi trường cục bộ, sau đó chuẩn bị VPC, security group, IAM role cấp quyền truy cập ECR và khởi tạo cơ sở dữ liệu Amazon RDS. <br> - Cấu hình máy chủ Amazon EC2, triển khai ứng dụng bằng cả Docker image đơn lẻ lẫn Docker Compose, đẩy image lên Amazon ECR và Docker Hub rồi dọn dẹp tài nguyên. | 10/11/2026 | 10/11/2026 | - [Module 9 - 2: Triển khai ứng dụng trên Docker](https://000015.awsfcaj.com/) |
| 3 | **Triển khai ứng dụng container trên Amazon Elastic Container Service** <br> - Cấu hình hạ tầng mạng gồm NAT Gateway và bảng định tuyến, đẩy container image lên Amazon ECR và Docker Hub, đăng ký namespace trên AWS Cloud Map và khởi tạo cụm Amazon ECS cluster. <br> - Thiết lập task definition cho backend và frontend, cấu hình Application Load Balancer cùng target group, triển khai ECS service với cơ chế rolling update và tự động mở rộng, kiểm thử ứng dụng và dọn dẹp tài nguyên. | 11/11/2026 | 11/11/2026 | - [Module 9 - 3: Triển khai ứng dụng trên Amazon Elastic Container Service](https://000016.awsfcaj.com/) |
| 4 | **Triển khai quy trình CI/CD và giám sát cho Amazon ECS** <br> - Thiết lập các luồng triển khai tự động cho container trên Amazon ECS thông qua GitLab CI cùng GitLab Runner, GitHub Actions và AWS CodeBuild cho cả dịch vụ frontend lẫn backend. <br> - Giám sát hiệu năng container bằng CloudWatch Container Insights, điều hướng nhật ký ứng dụng về Amazon S3 qua FireLens và dọn dẹp toàn bộ tài nguyên ECS, ECR, RDS, ALB cùng VPC. | 12/11/2026 | 12/11/2026 | - [Module 9 - 4: Triển khai CI/CD với ECS Container](https://000017.awsfcaj.com/) |
| 5 | **Tự động hóa triển khai ứng dụng lên EC2 với AWS CodePipeline** <br> - Chuẩn bị hạ tầng cơ sở, S3 bucket lưu trữ artifact có mã hóa AWS KMS, kết nối Git, IAM service role, EC2 instance profile và máy chủ Linux EC2 cài đặt sẵn CodeDeploy Agent. <br> - Thiết lập luồng CI/CD khép kín kết hợp AWS CodeCommit, AWS CodeBuild, AWS CodeDeploy và CloudWatch Events để biên dịch, kiểm thử và triển khai ứng dụng Node.js trước khi xử lý sự cố và dọn dẹp tài nguyên. | 13/11/2026 | 13/11/2026 | - [Module 9 - 5: Triển khai ứng dụng lên EC2 với AWS CodePipeline](https://000023.awsfcaj.com/) |
| 6 | **Tích hợp lưu trữ đám mây lai với AWS Storage Gateway** <br> - Tạo S3 bucket và khởi chạy máy chủ Amazon EC2 đóng vai trò gateway với các cổng security group cần thiết cùng ổ đĩa cache EBS 150 GB để kích hoạt S3 File Gateway. <br> - Cấu hình quyền truy cập khách SMB, khởi tạo file share liên kết với S3, gắn kết ổ đĩa chia sẻ lên máy chủ tại chỗ và dọn dẹp tài nguyên. | 14/11/2026 | 14/11/2026 | - [Module 9 - 6: Sử dụng AWS Storage Gateway](https://000024.awsfcaj.com/) <br> - [Video: Create EC2 for Storage Gateway](http://www.youtube.com/watch?v=xVrhpe8OpVU) <br> - [Video: Create Storage Gateway](http://www.youtube.com/watch?v=Je2jPk7HhLQ) |

### Kết quả đạt được tuần 9:

- Phân biệt được cơ chế lọc fan-out của SNS kèm dead-letter queue, triển khai Docker đơn lẻ với tự động co giãn trên ECS và các luồng CI/CD đa công cụ.
- Hoàn thiện được hệ thống container trên ECS, quy trình triển khai tự động lên EC2 qua CodePipeline và chia sẻ tệp S3 thông qua Storage Gateway.