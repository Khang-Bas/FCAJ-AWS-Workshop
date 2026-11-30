---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

- Ôn tập giám sát hệ thống với Amazon CloudWatch, phân giải tên miền lai với Route 53 Resolver, thao tác AWS CLI và cơ sở dữ liệu NoSQL Amazon DynamoDB.
- Thực hành quản lý IAM, VPC, EC2, S3 và SNS bằng dòng lệnh cũng như viết mã Python tương tác với AWS SDK Boto3.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Giám sát và ghi log với Amazon CloudWatch** <br> - Tìm hiểu cách Amazon CloudWatch thu thập metric và log từ các tài nguyên và ứng dụng AWS. Triển khai ba máy chủ EC2 Amazon Linux 2023 cài sẵn CloudWatch agent cùng IAM role tối thiểu quyền bằng CloudFormation, sau đó xem metric qua search expression, math expression và dynamic label. <br> - Khám phá log group và log stream, chạy truy vấn bằng CloudWatch Logs Insights và chuyển các dòng lỗi thành metric riêng qua metric filter. Tạo cảnh báo kết hợp Amazon SNS gửi email khi lỗi tăng đột biến, gom biểu đồ lên dashboard và dọn dẹp tài nguyên. | 28/09/2026 | 28/09/2026 | - [Module 3 - 1: Workshop Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 2 | **Hệ thống DNS lai với Amazon Route 53 Resolver** <br> - Ôn tập các tính năng của Amazon Route 53 gồm đăng ký tên miền công khai, private DNS zone và truy vấn đệ quy. Nắm cách kết nối hệ thống DNS tại chỗ sẵn có với AWS để xây dựng mô hình DNS lai. <br> - Tìm hiểu ba thành phần chính của Route 53 Resolver gồm Inbound Endpoint nhận truy vấn từ hệ thống tại chỗ vào AWS, Outbound Endpoint gửi truy vấn từ AWS ra hệ thống tại chỗ và Resolver Rule chuyển tiếp truy vấn cho các tên miền chỉ định. | 29/09/2026 | 29/09/2026 | - [Module 3 - 2: Thiết lập Hybrid DNS với Route 53 Resolver](https://000010.awsfcaj.com/) |
| 3 | **Cấu hình Endpoint và Rule cho Route 53 Resolver** <br> - Tạo Route 53 Outbound Endpoint trên hai private subnet ở hai AZ khác nhau để AWS cấp ENI chuyển tiếp truy vấn DNS ra ngoài VPC. Thêm Forward Resolver Rule cho tên miền nội bộ giả lập và trỏ IP đích tới máy chủ DNS của AWS Managed Microsoft AD. <br> - Thiết lập Route 53 Inbound Endpoint trong hai private subnet để tiếp nhận truy vấn DNS từ hệ thống tại chỗ tới các AWS Private Hosted Zone. Nắm cách máy chủ EC2 dùng địa chỉ resolver mặc định VPC+2 để định tuyến truy vấn giữa hai môi trường. | 30/09/2026 | 30/09/2026 | - [Module 3 - 3: Cấu hình Hybrid DNS với Route 53 Resolver](https://000010.awsfcaj.com/5-setuphyriddns/) <br> - [Video: Tạo Route 53 Outbound Endpoint](https://www.youtube.com/watch?v=YRNb7bJFtQU) <br> - [Video: Tạo Route 53 Resolver Rules](https://www.youtube.com/watch?v=3KwnJsVivOs) <br> - [Video: Tạo Route 53 Inbound Endpoints](https://www.youtube.com/watch?v=tUi1AYFsdbo) |
| 4 | **Quản lý AWS S3 và SNS bằng AWS CLI** <br> - Ôn tập cách cấu hình AWS CLI qua lệnh aws configure để quản lý thông tin xác thực, region mặc định, named profile và định dạng đầu ra như json, text và table. Thực hành quản lý bucket và object trên S3 qua các lệnh như mb, ls, cp, rm và rb. <br> - Dùng AWS CLI quản lý thông báo với Amazon SNS bằng cách tạo topic, đăng ký nhận thông báo qua email, xác nhận đăng ký và gửi tin nhắn thử nghiệm để kiểm tra kết quả. | 01/10/2026 | 01/10/2026 | - [Module 3 - 4: Bắt đầu với AWS CLI](https://000011.awsfcaj.com/) <br> - [Module 3 - 5: AWS CLI với Amazon S3](https://000011.awsfcaj.com/5-s3/) <br> - [Module 3 - 6: AWS CLI với Amazon SNS](https://000011.awsfcaj.com/6-sns/) |
| 5 | **Quản lý IAM, mạng VPC và EC2 bằng AWS CLI** <br> - Thực hành quản lý IAM và hạ tầng mạng VPC từ dòng lệnh bằng cách tạo IAM group và user, thêm user vào group, tạo và xóa access key, đồng thời dựng VPC cùng subnet, Internet Gateway và route table. <br> - Khởi chạy và quản lý máy chủ EC2 qua AWS CLI gồm tạo key pair, phân quyền file khóa, cấu hình security group mở cổng SSH, chạy máy chủ Amazon Linux 2023, kết nối qua SSH và xóa máy chủ sau khi hoàn tất. | 02/10/2026 | 02/10/2026 | - [Module 3 - 7: AWS CLI với IAM](https://000011.awsfcaj.com/7-iam/) <br> - [Module 3 - 8: AWS CLI với Networking](https://000011.awsfcaj.com/8-network/) <br> - [Module 3 - 9: Tạo EC2 bằng AWS CLI](https://000011.awsfcaj.com/9-ec2/) |
| 6 | **Làm việc với Amazon DynamoDB và AWS SDK cho Python** <br> - Ôn tập các khái niệm cốt lõi của Amazon DynamoDB như table, item, attribute, primary key, secondary index, độ nhất quán khi đọc và chế độ dung lượng. Thực hành tạo bảng, thao tác thêm sửa xóa và truy vấn Global Secondary Index qua Console và CloudShell. <br> - Cài đặt Python cùng Boto3 và Botocore để tương tác với dịch vụ AWS bằng mã nguồn. So sánh Boto3 Client mức thấp với Resource hướng đối tượng mức cao, thực hành tạo, truy vấn, quét, cập nhật và xóa dữ liệu DynamoDB bằng Python trước khi dọn dẹp tài nguyên. | 03/10/2026 | 03/10/2026 | - [Module 3 - 10: Làm việc với Amazon DynamoDB](https://000060.awsfcaj.com/) <br> - [Module 3 - 11: Bắt đầu với AWS SDK](https://000060.awsfcaj.com/3-gettingstartedwithawssdk/) |

### Kết quả đạt được tuần 3:

- **Giám sát và ghi log với CloudWatch:**
  - Thu thập metrics và logs từ EC2 qua CloudWatch Agent, truy vấn bằng Logs Insights và tạo dashboard.
  - Tạo custom metrics từ log lỗi bằng metric filters và cài cảnh báo email qua SNS.
- **Triển khai Hybrid DNS bằng Route 53 Resolver:**
  - Cấu hình Inbound và Outbound Endpoints trên các private subnet để phân giải DNS hai chiều.
  - Tạo Forward Resolver Rules trỏ về máy chủ DNS của AWS Managed Microsoft AD.
- **Quản lý tài nguyên qua AWS CLI:**
  - Thiết lập profile CLI để thao tác với S3 bucket và gửi thông báo email qua SNS.
  - Tạo IAM, hạ tầng mạng VPC và khởi chạy EC2 bằng dòng lệnh rồi dọn dẹp tài nguyên.
- **DynamoDB và Python SDK (Boto3):**
  - Tạo bảng DynamoDB cùng Global Secondary Indexes và thực hành CRUD trên Console, CloudShell.
  - Dùng Boto3 (Client và Resource) trong Python để truy vấn, cập nhật và xóa dữ liệu DynamoDB.