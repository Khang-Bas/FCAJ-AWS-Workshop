---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Tìm hiểu tính năng VM Import/Export, di trú cơ sở dữ liệu với AWS DMS, tự động tối ưu chi phí bằng Lambda và giám sát qua Grafana.
- Khám phá quy trình Kiro Spec-Driven Development cùng cách phân loại tài nguyên bằng AWS Tags và Resource Groups.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **VM Import/Export và các dịch vụ máy chủ ảo trên AWS** <br> - Tìm hiểu tính năng VM Import/Export để chuyển đổi image máy ảo giữa môi trường tại chỗ và Amazon EC2 thông qua Amazon S3 phục vụ di trú, sao lưu và phục hồi thảm họa mà không tốn phí dịch vụ bổ sung. <br> - Ôn tập các dịch vụ tính toán và lưu trữ cốt lõi qua video gồm Amazon EC2 với ổ EBS, Amazon Lightsail cho tải nhẹ, lưu trữ dùng chung EFS và FSx cùng dịch vụ AWS Application Migration Service. | 12/10/2026 | 12/10/2026 | - [Module 5 - 1: VM Import/Export](https://000014.awsfcaj.com/) <br> - [Video: Compute VM on AWS](https://www.youtube.com/watch?v=-t5h4N6vfBs) |
| 2 | **Chuyển đổi lược đồ và di trú cơ sở dữ liệu với AWS DMS** <br> - Tìm hiểu quy trình chuyển đổi cơ sở dữ liệu không đồng nhất bằng AWS Schema Conversion Tool và tính năng Convert and Migrate trên console để chuyển đổi schema, view, stored procedure và function đồng thời đánh dấu các đối tượng cần chỉnh thủ công. <br> - Nắm cách dùng AWS Database Migration Service để chuyển dữ liệu từ nguồn tại chỗ, EC2 hoặc RDS sang đích quan hệ hay phi quan hệ với thời gian gián đoạn tối thiểu, cùng AWS DMS Serverless tự động co giãn tài nguyên khi chạy full load và CDC. | 13/10/2026 | 13/10/2026 | - [Module 5 - 2: Chuyển đổi lược đồ và di trú cơ sở dữ liệu](https://000043.awsfcaj.com/) <br> - [Module 5 - 3: Sao chép dữ liệu với AWS DMS Serverless](https://000043.awsfcaj.com/4-serverless/) |
| 3 | **Tối ưu chi phí EC2 tự động với AWS Lambda** <br> - Chuẩn bị VPC, security group, máy chủ EC2 và Slack incoming webhook, sau đó gắn thẻ environment_auto cho instance và tạo IAM role cấp quyền cho Lambda. <br> - Viết hai hàm Lambda bằng Python để tự động tắt và bật các EC2 có gắn thẻ, so sánh lịch chạy rate-based khi kiểm thử với cron-based trong thực tế, kiểm tra kết quả và dọn dẹp tài nguyên. | 14/10/2026 | 14/10/2026 | - [Module 5 - 4: Tối ưu chi phí EC2 với Lambda](https://000022.awsfcaj.com/) <br> - [Module 5 - 5: Gắn thẻ cho Instance](https://000022.awsfcaj.com/3-createtagforinstance/) <br> - [Module 5 - 6: Tạo Role cho Lambda](https://000022.awsfcaj.com/4-createroleforlambda/) <br> - [Module 5 - 7: Tạo hàm Lambda](https://000022.awsfcaj.com/5-createlambdafunction/) |
| 4 | **Giám sát tài nguyên AWS với Grafana** <br> - Tìm hiểu Grafana là công cụ phân tích và trực quan hóa mã nguồn mở giúp truy vấn dữ liệu chuỗi thời gian từ Prometheus, InfluxDB, MySQL và PostgreSQL lên các dashboard tùy chỉnh. <br> - Nắm các tính năng chính gồm dashboard động với biến mẫu, khám phá metric và log cùng Loki, kết hợp nhiều nguồn dữ liệu trên một biểu đồ, chú thích sự kiện và thiết lập quy tắc cảnh báo trực quan. | 15/10/2026 | 15/10/2026 | - [Module 5 - 8: Bắt đầu với Grafana cơ bản](https://000029.awsfcaj.com/) |
| 5 | **Áp dụng phương pháp Kiro Spec-Driven Development** <br> - Tìm hiểu Kiro Spec-Driven Development với tài liệu đặc tả kỹ thuật đóng vai trò nguồn chân lý duy nhất và hợp đồng ràng buộc giữa product, dev và QA nhằm tránh tình trạng tài liệu lệch khỏi mã nguồn. <br> - Thực hành quy trình ưu tiên đặc tả từ bước xác định phạm vi tính năng, mô tả chi tiết đầu vào, đầu ra, quy tắc và xử lý lỗi, duyệt đặc tả trước khi lập trình cho đến kiểm thử và cập nhật đặc tả trước mọi thay đổi mã nguồn. | 16/10/2026 | 16/10/2026 | - [Module 5 - 9: Kiro Spec Driven Development](https://000036.awsfcaj.com/) |
| 6 | **Quản lý tài nguyên AWS bằng Tags và Resource Groups** <br> - Tìm hiểu thẻ tag trên AWS dưới dạng cặp khóa và giá trị siêu dữ liệu cho phép gắn tối đa 50 thẻ người dùng trên mỗi tài nguyên để phân loại theo mục đích, người phụ trách hoặc môi trường. <br> - Thực hành dùng AWS Resource Groups để gom nhóm và quản lý đồng loạt nhiều tài nguyên trong cùng một region thông qua truy vấn theo thẻ tag và truy vấn theo AWS CloudFormation stack. | 17/10/2026 | 17/10/2026 | - [Module 5 - 10: Quản lý tài nguyên với Tags và Resource Groups](https://000027.awsfcaj.com/) |

### Kết quả đạt được tuần 5:

- **Di chuyển máy ảo và cơ sở dữ liệu:**
  - Nắm cơ chế VM Import/Export qua S3 cùng các tùy chọn compute, lưu trữ dùng chung và AWS MGN.
  - Tìm hiểu chuyển đổi schema không đồng nhất bằng AWS SCT và di chuyển dữ liệu ít gián đoạn với AWS DMS, DMS Serverless.
- **Tự động hóa chi phí EC2 và giám sát với Grafana:**
  - Viết hàm Python Lambda kết hợp IAM role, tag và lịch rate/cron để tự động bật/tắt EC2 kèm thông báo Slack.
  - Tìm hiểu cách tạo dashboard động, thiết lập cảnh báo và truy vấn log với Loki từ nhiều nguồn dữ liệu trên Grafana.
- **Phát triển hướng đặc tả với Kiro (SDD):**
  - Nắm cách Kiro SDD dùng tài liệu đặc tả làm chuẩn chung giữa các nhóm để tránh lệch pha giữa tài liệu và code.
  - Áp dụng quy trình spec-first: chốt phạm vi, quy tắc và trạng thái lỗi trước khi viết code và kiểm thử.
- **Quản lý tài nguyên bằng Tags và Resource Groups:**
  - Dùng cặp key-value tags để phân loại hạ tầng AWS theo mục đích, người phụ trách và môi trường.
  - Gom nhóm và quản lý tài nguyên trong cùng region qua truy vấn theo tag và theo CloudFormation stack trên Resource Groups.