---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

- Tìm hiểu quản lý định danh tập trung với IAM Identity Center, giới hạn quyền qua IAM Permission Boundary, IAM role có điều kiện và AWS Security Hub.
- Thực hành kết nối riêng tư tới S3 qua VPC Endpoint và lọc lưu lượng truy cập web bằng AWS Web Application Firewall.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Quản lý định danh tập trung với AWS IAM Identity Center** <br> - Tìm hiểu AWS IAM Identity Center giúp quản lý quyền truy cập tập trung cho nhân sự trên nhiều tài khoản AWS thông qua AWS Organizations, Organizational Unit, nguyên tắc đặc quyền tối thiểu và Zero Trust. <br> - Khám phá cách cấu hình truy cập AWS CLI với làm mới thông tin xác thực thủ công, kiểm soát truy cập theo thời gian, áp dụng customer managed policy, thao tác Identity Store API và dọn dẹp tài nguyên. | 26/10/2026 | 26/10/2026 | - [Module 7 - 1: Quản lý định danh với AWS IAM Identity Center](https://000012.awsfcaj.com/) |
| 2 | **Giới hạn quyền người dùng với IAM Permission Boundary** <br> - Tìm hiểu cách IAM Permission Boundary thiết lập mức quyền tối đa mà identity-based policy có thể cấp cho IAM user hoặc group, đảm bảo quyền hiệu lực chỉ bao gồm các thao tác được cả hai cho phép nhằm ngăn chặn leo thang đặc quyền. <br> - Thực hành tạo policy giới hạn, gán làm permission boundary cho một IAM user bị hạn chế quyền, kiểm thử giới hạn truy cập dịch vụ và dọn dẹp tài nguyên. | 27/10/2026 | 27/10/2026 | - [Module 7 - 2: Giới hạn quyền người dùng với IAM Permission Boundary](https://000030.awsfcaj.com/) |
| 3 | **Cấu hình IAM Role kèm điều kiện IP và thời gian** <br> - Ôn tập cơ chế xác thực yêu cầu trong IAM, quy trình assume role và nguyên tắc đặc quyền tối thiểu, sau đó tạo IAM group và user phân quyền quản trị riêng cho dịch vụ EC2 và RDS. <br> - Khởi tạo IAM role quản trị, thiết lập chuyển đổi vai trò switch role và bổ sung điều kiện policy giới hạn quyền truy cập theo địa chỉ IP cùng khung thời gian trước khi dọn dẹp tài nguyên. | 28/10/2026 | 28/10/2026 | - [Module 7 - 3: IAM Role & Condition](https://000044.awsfcaj.com/) |
| 4 | **Quản lý trạng thái bảo mật tập trung với AWS Security Hub** <br> - Tìm hiểu AWS Security Hub giúp tổng hợp và phân loại mức độ ưu tiên các cảnh báo bảo mật từ các dịch vụ như Amazon GuardDuty, Amazon Inspector, Amazon Macie và giải pháp đối tác lên một dashboard tập trung. <br> - Khám phá các tiêu chuẩn bảo mật, kích hoạt Security Hub, đánh giá điểm số tuân thủ tự động theo từng tiêu chuẩn và dọn dẹp tài nguyên sau thực hành. | 29/10/2026 | 29/10/2026 | - [Module 7 - 4: Bắt đầu với AWS Security Hub](https://000018.awsfcaj.com/) |
| 5 | **Truy cập lai an toàn tới Amazon S3 qua VPC Endpoint** <br> - Tìm hiểu AWS PrivateLink để kết nối riêng tư tới S3 mà không đi qua internet công cộng bằng cách tạo và kiểm thử Gateway Endpoint miễn phí thông qua định tuyến prefix-list trong VPC nội bộ. <br> - Cấu hình Interface Endpoint cấp địa chỉ IP riêng qua ENI cho kết nối lai từ VPC giả lập hạ tầng tại chỗ qua VPC peering, thiết lập mô phỏng DNS với Route 53 Resolver, áp dụng VPC endpoint policy và dọn dẹp tài nguyên. | 30/10/2026 | 30/10/2026 | - [Module 7 - 5: Truy cập lai an toàn tới S3 bằng VPC Endpoints](https://000111.awsfcaj.com/) |
| 6 | **Bảo vệ ứng dụng web với AWS Web Application Firewall** <br> - Tìm hiểu các khái niệm cốt lõi của AWS Web Application Firewall và chuẩn bị môi trường thực hành gồm tạo S3 bucket và triển khai ứng dụng web mẫu. <br> - Cấu hình Web ACL với các bộ quy tắc quản lý sẵn, tạo custom rule và advanced custom rule, kiểm thử hoạt động của quy tắc mới, bật ghi nhật ký truy cập và dọn dẹp tài nguyên. | 31/10/2026 | 31/10/2026 | - [Module 7 - 6: AWS Web Application Firewall](https://000026.awsfcaj.com/) |

### Kết quả đạt được tuần 7:

- **IAM Identity Center và Permission Boundaries:**
  - Tìm hiểu quản lý truy cập đa tài khoản qua IAM Identity Center, cấu hình CLI, giới hạn theo thời gian và Identity Store APIs.
  - Áp dụng IAM Permission Boundaries để giới hạn quyền tối đa cho user và ngăn chặn leo thang đặc quyền.
- **IAM Role có điều kiện và AWS Security Hub:**
  - Cấu hình chuyển đổi IAM Role kèm điều kiện giới hạn theo địa chỉ IP và khung thời gian truy cập.
  - Kích hoạt AWS Security Hub để gom cảnh báo từ GuardDuty, Inspector, Macie và theo dõi điểm tuân thủ bảo mật.
- **Truy cập S3 riêng tư bằng VPC Endpoints:**
  - Triển khai Gateway Endpoint trong private VPC và Interface Endpoint cho kết nối S3 hybrid qua VPC peering.
  - Thử nghiệm phân giải DNS với Route 53 Resolver, áp dụng endpoint policies và dọn dẹp tài nguyên sau bài lab.
- **Bảo vệ ứng dụng web với AWS WAF:**
  - Cấu hình Web ACL trên AWS WAF với các bộ rule quản lý sẵn, rule tùy chỉnh và nâng cao cho ứng dụng web mẫu.
  - Kiểm thử khả năng lọc lưu lượng, bật ghi log request và xóa sạch toàn bộ tài nguyên thử nghiệm.