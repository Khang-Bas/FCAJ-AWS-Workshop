---
title: "Worklog Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Ôn tập cơ sở dữ liệu quan hệ quản lý với Amazon RDS, lưu trữ dùng chung EFS và FSx, cùng dịch vụ Amazon Lightsail.
- Thực hành kết nối EC2 với RDS, quản lý máy chủ và container trên Lightsail, và mở rộng ứng dụng bằng Auto Scaling Group.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Cơ sở dữ liệu quan hệ quản lý với Amazon RDS** <br> - Tìm hiểu Amazon RDS cho các hệ thống giao dịch OLTP hỗ trợ MySQL, PostgreSQL, MariaDB, Oracle, SQL Server và Aurora. Ghi nhớ các loại ổ đĩa như General Purpose SSD và Provisioned IOPS, Multi-AZ để dự phòng lỗi, Read Replicas để tăng tốc đọc, cùng lớp bảo mật VPC và KMS. <br> - Nắm quy trình chuẩn bị gồm tạo VPC, security group và database subnet group trước khi khởi tạo RDS. Ôn lại cơ chế sao lưu tự động, manual snapshot và bước dọn dẹp tài nguyên. | 21/09/2026 | 21/09/2026 | - [Module 2 - 1: Bắt đầu với Amazon RDS](https://000005.awsfcaj.com/) |
| 2 | **Tạo RDS, khởi chạy EC2 và triển khai ứng dụng** <br> - Tạo MySQL RDS Multi-AZ theo cấu hình đầy đủ với ổ gp3 và kết nối nội bộ trong VPC. Kiểm tra endpoint, logs, events và lịch bảo trì, sau đó khởi chạy EC2 Amazon Linux 2023 trong public subnet rồi kết nối qua SSH. <br> - Cài Git và MariaDB client trên EC2 để vào RDS endpoint, tạo bảng user và thêm dữ liệu mẫu. Tải code Node.js về, điền thông tin kết nối vào file env, chạy ứng dụng bằng PM2 và kiểm tra trên cổng 5000. | 22/09/2026 | 22/09/2026 | - [Module 2 - 2: Tạo RDS database instance](https://000005.awsfcaj.com/3-create-rds/) <br> - [Module 2 - 3: Khởi tạo EC2 instance](https://000005.awsfcaj.com/4-create-ec2/) <br> - [Module 2 - 4: Triển khai ứng dụng](https://000005.awsfcaj.com/5-deploy-app/) |
| 3 | **EC2 Auto Scaling, lưu trữ dùng chung, MGN và Lightsail** <br> - Tìm hiểu cách EC2 Auto Scaling hoạt động cùng Application Load Balancer khi kết hợp gói Savings Plans, On-Demand và Spot. So sánh lưu trữ mạng Amazon EFS cho Linux với Amazon FSx có chống trùng lặp dữ liệu cho Windows và Linux, cùng AWS MGN để chuyển đổi máy chủ. <br> - Tìm hiểu cách Amazon Lightsail gộp sẵn máy chủ, lưu trữ và băng thông theo giá tháng cố định kèm VPC peering sang EC2. Tạo cơ sở dữ liệu MySQL quản lý trên Lightsail có sao lưu hằng ngày và giới hạn truy cập nội bộ cho WordPress. | 23/09/2026 | 23/09/2026 | - [Module 2 - 5: Workshop Amazon Lightsail](https://000045.awsfcaj.com/) <br> - [Module 2 - 6: Tạo Lightsail Database](https://000045.awsfcaj.com/1-create-database/) <br> - [Video: EC2 Auto Scaling, EFS/FSx, Lightsail & MGN](https://www.youtube.com/watch?v=hFVYG8WqfU0) |
| 4 | **Bảo mật, nâng cấp, giám sát và dọn dẹp Lightsail** <br> - Chỉnh tường lửa trên Lightsail để chỉ cho phép SSH qua trình duyệt thay vì mở cho mọi địa chỉ IP. Thực hành nâng cấp lên gói lớn hơn bằng cách tạo máy mới từ snapshot, chuyển static IP sang máy mới, kiểm tra lại tường lửa rồi xóa máy cũ. <br> - Tạo cảnh báo mức dùng CPU để nhận thông báo sớm trước khi cạn giới hạn hiệu năng. Dọn dẹp toàn bộ instance, database, snapshot và static IP chưa gắn qua Console hoặc CloudShell CLI. | 24/09/2026 | 24/09/2026 | - [Module 2 - 7: Bảo mật ứng dụng](https://000045.awsfcaj.com/4-secure-the-applications/) <br> - [Module 2 - 8: Nâng cấp lên instance lớn hơn](https://000045.awsfcaj.com/6-migrate-to-larger-instance/) <br> - [Module 2 - 9: Tạo cảnh báo](https://000045.awsfcaj.com/7-create-alarms/) <br> - [Module 2 - 10: Dọn dẹp tài nguyên Lightsail](https://000045.awsfcaj.com/8-clean-up/) |
| 5 | **Amazon Lightsail Containers và triển khai public image** <br> - Tìm hiểu Amazon Lightsail Containers để chạy Docker container sau bộ cân bằng tải và tên miền HTTPS với mức giá cố định hằng tháng. Tạo container service bằng cách chọn cấu hình power và số node scale phù hợp giữa chi phí và độ sẵn sàng. <br> - Thiết lập bản triển khai đầu tiên dùng image nginx từ Docker Hub, mở cổng HTTP 80 và cấu hình public endpoint kèm kiểm tra sức khỏe tại đường dẫn gốc. Kiểm tra đường dẫn HTTPS trực tiếp trên trình duyệt và qua CloudShell. | 25/09/2026 | 25/09/2026 | - [Module 2 - 11: Tổng quan Amazon Lightsail Containers](https://000046.awsfcaj.com/) <br> - [Module 2 - 12: Tạo Container Service](https://000046.awsfcaj.com/1-create-container-service/) <br> - [Module 2 - 13: Triển khai Public Image](https://000046.awsfcaj.com/2-deploy-public-image/) |
| 6 | **Triển khai ứng dụng với EC2 Auto Scaling Group** <br> - Chuẩn bị hạ tầng mạng, máy chủ web EC2 và cơ sở dữ liệu RDS, sau đó tạo Launch Template cùng Elastic Load Balancer và Target Group để chia tải đều tới các máy chủ. <br> - Tạo Auto Scaling Group để tự động thay thế máy chủ lỗi và điều chỉnh số lượng máy theo lưu lượng truy cập. Kiểm thử các kiểu mở rộng thủ công, theo lịch, tự động theo tải và dự đoán, sau đó dọn dẹp toàn bộ tài nguyên. | 26/09/2026 | 26/09/2026 | - [Module 2 - 14: Triển khai FCAJ Management với Auto Scaling Group](https://000006.awsfcaj.com/) |

### Kết quả đạt được tuần 2:

- **Cơ sở dữ liệu Amazon RDS và triển khai ứng dụng trên EC2:**
  - Khởi tạo RDS MySQL chạy Multi-AZ trong VPC riêng, đồng thời nắm rõ cơ chế Read Replicas, sao lưu và bảo mật KMS.
  - Kết nối EC2 tới RDS, tạo bảng dữ liệu mẫu và chạy ứng dụng Node.js bằng PM2.
- **Lưu trữ dùng chung, di chuyển hạ tầng và quản trị Lightsail:**
  - Nắm rõ các giải pháp EFS, FSx cùng AWS MGN, đồng thời tạo database MySQL được quản lý trên Amazon Lightsail.
  - Siết chặt tường lửa SSH, nâng cấp máy chủ Lightsail qua snapshot và chuyển static IP, tạo cảnh báo CPU rồi dọn dẹp tài nguyên.
- **Triển khai container với Lightsail Containers:**
  - Khởi tạo Lightsail container service với cấu hình node phù hợp kèm endpoint HTTPS tích hợp sẵn.
  - Triển khai image nginx từ Docker Hub qua cổng 80 có health check và kiểm tra trực tiếp trên trình duyệt cùng CloudShell.
- **Mở rộng và chịu lỗi với Auto Scaling Group:**
  - Cấu hình Launch Template, Elastic Load Balancer, Target Group và Auto Scaling Group cho ứng dụng web kết nối RDS.
  - Thử nghiệm cơ chế tự thay thế máy chủ lỗi cùng các chính sách scaling (thủ công, theo lịch, động, dự đoán) rồi dọn sạch môi trường lab.