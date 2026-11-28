---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

- Tìm hiểu phân quyền IAM dựa trên thẻ tag, quản trị máy chủ với AWS Systems Manager, hạ tầng dưới dạng mã với CloudFormation và CDK cùng giám sát mạng bằng VPC Flow Logs.
- Thực hành viết IAM policy có điều kiện, kết nối tới máy chủ private qua Session Manager và triển khai stack từ AWS CloudShell.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Quản lý quyền truy cập EC2 theo thẻ tag với AWS IAM** <br> - Áp dụng nguyên tắc đặc quyền tối thiểu IAM bằng cách tạo nhóm AdminGroup, tài khoản AdminUser có bật MFA và năm policy JSON chứa điều kiện giới hạn thao tác EC2 trong hai region us-east-1, us-west-1 và thẻ nhóm Alpha. <br> - Tạo role ec2-admin-team-alpha, gắn các policy tùy chỉnh và sửa trust policy để AdminUser có thể assume role qua STS trước khi kiểm thử quyền và dọn dẹp tài nguyên. | 19/10/2026 | 19/10/2026 | - [Module 6 - 1: Quản lý quyền truy cập EC2 theo Resource Tag với AWS IAM](https://000028.awsfcaj.com/) <br> - [Video: Create IAM User](http://www.youtube.com/watch?v=vkBJ0Cxc6Nw) <br> - [Video: Create IAM Policy](http://www.youtube.com/watch?v=XXjEpIRWJBk) <br> - [Video: Create IAM Role](http://www.youtube.com/watch?v=pJWANviu8QM) |
| 2 | **Quản lý bản vá và vận hành máy chủ với AWS Systems Manager** <br> - Tìm hiểu AWS Systems Manager giúp tập trung dữ liệu vận hành, theo dõi lịch sử API, danh mục phần mềm và mức độ tuân thủ trên các nhóm tài nguyên logic. <br> - Sử dụng Patch Manager để tự động cập nhật bản vá hệ điều hành và ứng dụng cho cụm máy chủ EC2, thiết bị biên và máy chủ Windows hoặc Linux tại chỗ. | 20/10/2026 | 20/10/2026 | - [Module 6 - 2: Quản lý bản vá và chạy lệnh trên nhiều máy chủ với AWS Systems Manager](https://000031.awsfcaj.com/) |
| 3 | **Truy cập máy chủ an toàn với AWS Systems Manager Session Manager** <br> - Khám phá tính năng Session Manager thuộc AWS Systems Manager để kết nối tới máy chủ public và private trong VPC mà không cần mở cổng SSH, dựng Bastion Host hay quản lý khóa SSH. <br> - Thực hành khởi tạo phiên kết nối được kiểm soát nhằm đáp ứng chính sách bảo mật doanh nghiệp, lưu nhật ký truy cập và quản trị đa nền tảng. | 21/10/2026 | 21/10/2026 | - [Module 6 - 3: Làm việc với Amazon Systems Manager - Session Manager](https://000058.awsfcaj.com/) |
| 4 | **Hạ tầng dưới dạng mã với AWS CloudFormation và CloudShell** <br> - Tìm hiểu AWS CloudFormation cho phép mô tả và khởi tạo tài nguyên đám mây tự động trên nhiều region và tài khoản bằng các tệp mã mẫu mà không tốn thêm phí dịch vụ. <br> - Sử dụng AWS CloudShell làm môi trường dòng lệnh miễn phí trên trình duyệt tích hợp sẵn AWS CLI và kế thừa trực tiếp quyền IAM hiện tại mà không cần chờ khởi động EC2 hay cấu hình mạng. | 22/10/2026 | 22/10/2026 | - [Module 6 - 4: AWS CloudFormation](https://000037.awsfcaj.com/) |
| 5 | **Xây dựng kiến trúc đám mây với AWS Cloud Development Kit** <br> - Ôn tập cách CloudFormation triển khai các stack tài nguyên từ tệp JSON hoặc YAML giúp dễ dàng quản lý phiên bản, cập nhật và xóa đồng bộ toàn bộ hạ tầng. <br> - Tìm hiểu AWS CDK hoạt động phía trên CloudFormation cho phép định nghĩa kiến trúc AWS bằng các ngôn ngữ lập trình phổ biến như TypeScript, JavaScript, Python, Java và C#. | 23/10/2026 | 23/10/2026 | - [Module 6 - 5: CDK cơ bản](https://000038.awsfcaj.com/) |
| 6 | **Giám sát lưu lượng mạng với VPC Flow Logs** <br> - Cấu hình VPC Flow Logs để ghi nhận thông tin lưu lượng IP đi và đến các giao diện mạng trong VPC rồi đẩy dữ liệu log về Amazon CloudWatch Logs hoặc Amazon S3. <br> - Phân tích dữ liệu flow log nhằm chẩn đoán các quy tắc security group chặn quá chặt, xác định hướng luồng dữ liệu và giám sát máy chủ EC2 mà không làm tăng độ trễ mạng. | 24/10/2026 | 24/10/2026 | - [Module 6 - 6: Giám sát hạ tầng mạng](https://000074.awsfcaj.com/) |

### Kết quả đạt được tuần 6:

- Đối chiếu được mô hình dùng Bastion Host qua SSH với Session Manager, template CloudFormation với mã nguồn AWS CDK và hai nơi lưu VPC Flow Logs.
- Thiết lập được IAM role giới hạn theo thẻ tag, tự động vá lỗi máy chủ qua Systems Manager và kiểm tra lưu lượng mạng mà không ảnh hưởng độ trễ.