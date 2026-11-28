---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

- Tìm hiểu cách phát hiện dữ liệu nhạy cảm bằng Amazon Macie, xoay vòng mật khẩu với AWS Secrets Manager và kiểm toán security group qua AWS Firewall Manager.
- Triển khai vá lỗi hệ điều hành tự động với EC2 Image Builder, sao lưu tập trung bằng AWS Backup và kết nối riêng tư giữa các VPC qua VPC Peering.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Phát hiện dữ liệu nhạy cảm trong Amazon S3 bằng Amazon Macie** <br> - Tìm hiểu dịch vụ Amazon Macie sử dụng đối chiếu mẫu và học máy để nhận diện thông tin định danh cá nhân cùng dữ liệu sức khỏe trong S3 bucket, đồng thời đánh giá liên tục trạng thái mã hóa, quyền truy cập công khai và chia sẻ ngoài tổ chức. <br> - Thực hành tạo S3 bucket, kích hoạt Macie, thiết lập custom data identifier, tạo và chạy tác vụ quét dữ liệu, kiểm tra các phát hiện bảo mật và dọn dẹp tài nguyên. | 02/11/2026 | 02/11/2026 | - [Module 8 - 1: Phát hiện dữ liệu nhạy cảm trong S3 bằng Amazon Macie](https://000090.awsfcaj.com/) |
| 2 | **Quản lý thông tin xác thực cơ sở dữ liệu với AWS Secrets Manager, RDS và Fargate** <br> - Chuẩn bị VPC gồm hai subnet, máy chủ bastion Amazon Linux 2 và một private Amazon RDS instance lưu thông tin đăng nhập trên AWS Secrets Manager, sau đó cấu hình xoay vòng mật khẩu tự động và kiểm thử bằng shell script. <br> - Triển khai ứng dụng container trên AWS Fargate kết hợp Amazon ECS và ECR để lấy secret an toàn và kết nối tới cơ sở dữ liệu RDS nội bộ trước khi dọn dẹp tài nguyên. | 03/11/2026 | 03/11/2026 | - [Module 8 - 2: Sử dụng AWS Secrets Manager với Amazon RDS và AWS Fargate](https://000096.awsfcaj.com/) |
| 3 | **Kiểm toán liên tục và giới hạn Security Group với AWS Firewall Manager** <br> - Tìm hiểu cơ chế kiểm soát truy cập từ xa cho giao thức SSH và RDP bằng Amazon EC2 Security Group kết hợp với AWS Config, AWS Organizations, AWS Resource Access Manager và AWS Firewall Manager. <br> - Cấu hình các chính sách quản lý security group trên AWS Firewall Manager để rà soát liên tục và hạn chế các quy tắc mở quyền quá rộng trên toàn bộ tài khoản trong tổ chức. | 04/11/2026 | 04/11/2026 | - [Module 8 - 3: Kiểm toán liên tục và giới hạn Security Group với AWS Firewall Manager](https://000097.awsfcaj.com/) |
| 4 | **Vá lỗi hệ điều hành chủ động với EC2 Image Builder và Systems Manager** <br> - Triển khai hạ tầng cơ sở và hạ tầng ứng dụng qua CloudFormation gồm VPC, NAT Gateway, Application Load Balancer, Launch Template và Auto Scaling Group, sau đó cấu hình pipeline EC2 Image Builder để tạo bản mẫu AMI Amazon Linux 2023 đã cập nhật bản vá. <br> - Điều phối quy trình vá lỗi theo mô hình blue-green bằng AWS Systems Manager Automation Document để cập nhật AMI mới cho Auto Scaling Group mà không gây gián đoạn dịch vụ trước khi dọn dẹp tài nguyên. | 05/11/2026 | 05/11/2026 | - [Module 8 - 4: Vá lỗi chủ động với EC2 Image Builder và Systems Manager](https://000099.awsfcaj.com/) |
| 5 | **Tự động hóa sao lưu và kiểm thử khôi phục với AWS Backup** <br> - Tìm hiểu AWS Backup giúp quản lý tập trung việc bảo vệ dữ liệu cho ổ đĩa EBS, cơ sở dữ liệu RDS, bảng DynamoDB và hệ thống tệp EFS, cùng luồng tự động kiểm thử khôi phục kết hợp AWS Backup, Amazon SNS và AWS Lambda. <br> - Thực hành chuẩn bị S3 bucket và hạ tầng, thiết lập backup plan, cấu hình thông báo trạng thái qua SNS, kiểm thử khôi phục dữ liệu và dọn dẹp tài nguyên. | 06/11/2026 | 06/11/2026 | - [Module 8 - 5: Triển khai AWS Backup cho hệ thống](https://000013.awsfcaj.com/) <br> - [Video: Deploy AWS Backup to the System](http://www.youtube.com/watch?v=7r_-MnOO64s) |
| 6 | **Thiết lập kết nối mạng riêng tư giữa các VPC với VPC Peering** <br> - Triển khai hạ tầng mạng cơ bản qua CloudFormation, tạo security group và máy chủ EC2, cấu hình quy tắc Network ACL phi trạng thái và thiết lập kết nối VPC Peering không bắc cầu trên mạng trục của AWS. <br> - Cập nhật bảng định tuyến cho lưu lượng IP nội bộ, bật phân giải tên miền Cross-Peer DNS giữa hai VPC, kiểm tra kết nối và dọn dẹp tài nguyên. | 07/11/2026 | 07/11/2026 | - [Module 8 - 6: Thiết lập VPC Peering](https://000019.awsfcaj.com/) |

### Kết quả đạt được tuần 8:

- So sánh được Network ACL phi trạng thái với Security Group có trạng thái, tính chất không bắc cầu của VPC Peering và cơ chế xoay vòng mật khẩu tự động.
- Tự động hóa được quy trình tạo AMI cập nhật bản vá, lập lịch sao lưu kèm cảnh báo SNS và thiết lập phân giải DNS chéo giữa hai VPC.