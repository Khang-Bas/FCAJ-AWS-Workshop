---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Khảo sát kỹ thuật thiết kế dữ liệu NoSQL trên Amazon DynamoDB, di trú ứng dụng nguyên khối qua AWS CodeStar và kiến trúc serverless với Lambda, S3 cùng API Gateway.
- Thiết kế quy trình triển khai hạ tầng bằng mã nguồn với AWS SAM và bảo mật ứng dụng web serverless qua xác thực Amazon Cognito.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Làm chủ thiết kế dữ liệu NoSQL và kiến trúc trên Amazon DynamoDB Immersion Day** <br> - Thực hành các thao tác cốt lõi trên DynamoDB qua CLI và console gồm truy vấn query, quét scan, giao dịch transaction, Global Secondary Index, sao lưu Point-In-Time Recovery và di trú dữ liệu từ MySQL bằng AWS DMS. <br> - Khám phá các mẫu thiết kế NoSQL nâng cao như phân mảnh ghi GSI write sharding, nạp chồng khóa key overloading, sparse index, composite key, adjacency list, Global Tables, bắt thay đổi dữ liệu CDC qua DynamoDB và Kinesis Streams cùng tích hợp zero-ETL với OpenSearch và Amazon Bedrock. | 16/11/2026 | 16/11/2026 | - [Module 10 - 1: Amazon DynamoDB Immersion Day](https://000039.awsfcaj.com/) |
| 2 | **Tự động hóa di trú ứng dụng nguyên khối và triển khai Windows Service với AWS CodeStar và CodeDeploy** <br> - Thiết lập dự án AWS CodeStar và kết nối Eclipse IDE với AWS CodeCommit để di trú ứng dụng Java Spring nguyên khối lên Amazon Elastic Beanstalk kèm luồng phát hành CI/CD tự động và xử lý lỗi triển khai. <br> - Khởi tạo máy chủ Windows EC2, cấu hình S3 bucket lưu trữ gói triển khai cùng nhóm triển khai CodeDeploy để tự động phát hành Windows Service, đồng thời giám sát dịch vụ qua Eclipse IDE và Elastic Beanstalk. | 17/11/2026 | 17/11/2026 | - [Module 10 - 2: Cấu hình tự động phát hành ứng dụng](https://000051.awsfcaj.com/) |
| 3 | **Xây dựng luồng xử lý serverless với AWS Lambda, Amazon S3 và DynamoDB** <br> - Tìm hiểu kiến trúc ứng dụng serverless trên AWS, tạo S3 bucket kèm IAM policy cấp quyền truy cập và xây dựng hàm AWS Lambda kích hoạt từ sự kiện S3 để xử lý, tối ưu hóa hình ảnh tự động. <br> - Khởi tạo bảng Amazon DynamoDB, viết hàm Lambda để ghi và lưu trữ dữ liệu vào DynamoDB, kiểm thử toàn bộ quy trình và dọn dẹp tài nguyên. | 18/11/2026 | 18/11/2026 | - [Module 10 - 3: Serverless - Tương tác giữa Lambda với S3 và DynamoDB](https://000078.awsfcaj.com/) |
| 4 | **Xây dựng ứng dụng web serverless với React, API Gateway, Lambda và DynamoDB** <br> - Triển khai giao diện web React, tạo bảng Amazon DynamoDB và xây dựng các hàm AWS Lambda thực hiện chức năng ghi, liệt kê và xóa dữ liệu. <br> - Cấu hình các phương thức trên Amazon API Gateway kèm kích hoạt CORS, kiểm thử API bằng Postman lẫn giao diện front-end và dọn dẹp tài nguyên. | 19/11/2026 | 19/11/2026 | - [Module 10 - 4: Serverless - Xây dựng Frontend gọi API Gateway](https://000079.awsfcaj.com/) |
| 5 | **Triển khai ứng dụng serverless với AWS SAM** <br> - Tìm hiểu framework AWS Serverless Application Model cho phép khai báo hàm xử lý, API và cơ sở dữ liệu bằng tệp cấu hình YAML để tự động chuyển đổi thành ngăn xếp AWS CloudFormation khi triển khai. <br> - Triển khai giao diện front-end, bảng DynamoDB, các hàm Lambda liệt kê, ghi, xóa và thay đổi kích thước ảnh cùng các phương thức CRUD trên API Gateway bằng SAM, sau đó kiểm thử qua Postman và dọn dẹp tài nguyên. | 20/11/2026 | 20/11/2026 | - [Module 10 - 5: Serverless - Triển khai ứng dụng với SAM](https://000080.awsfcaj.com/) |
| 6 | **Bảo mật ứng dụng web serverless với Amazon Cognito** <br> - Tìm hiểu Amazon Cognito User Pool phục vụ đăng ký, đăng nhập và cấp token người dùng cùng Identity Pool để quy đổi token thành thông tin xác thực AWS tạm thời. <br> - Khởi tạo Cognito User Pool, cấu hình API Gateway kết nối Lambda có lớp bảo vệ xác thực, kiểm thử luồng đăng nhập trên ứng dụng front-end và dọn dẹp tài nguyên. | 21/11/2026 | 21/11/2026 | - [Module 10 - 6: Serverless - Xác thực với Amazon Cognito](https://000081.awsfcaj.com/) |

### Kết quả đạt được tuần 10:

- Phân tích được các chiến lược đánh chỉ mục phụ NoSQL, cách triển khai thủ công trên console so với mẫu YAML của AWS SAM và vai trò của Cognito User Pool với Identity Pool.
- Tích hợp hoàn chỉnh được lưu trữ DynamoDB, xử lý Lambda, API Gateway và xác thực người dùng Cognito thành ứng dụng web serverless hoàn chỉnh.