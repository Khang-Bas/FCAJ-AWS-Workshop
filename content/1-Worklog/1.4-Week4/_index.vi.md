---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Ôn tập bộ nhớ đệm với Amazon ElastiCache cho Redis, hạ tầng mạng Transit Gateway, phân phối nội dung toàn cầu với Amazon CloudFront và máy trạm ảo Amazon WorkSpaces.
- Thực hành thao tác Redis qua Python Boto3, cấu hình origin, chuyển đổi dự phòng, security header và hàm Lambda@Edge trên CloudFront, đồng thời phân chia công việc cho từng role trong dự án nhóm.

### Các công việc cần triển khai trong tuần này:

| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 1 | **Bộ nhớ đệm Amazon ElastiCache cho Redis và Python SDK** <br> - Tìm hiểu cách triển khai Amazon ElastiCache cho Redis gồm subnet group, phân quyền truy cập, user group từ phiên bản Redis 6.0 trở lên và hai chế độ cluster mode disabled với cluster mode enabled. <br> - Dùng AWS SDK cho Python Boto3 để kết nối tới node ElastiCache và thực hiện các thao tác lưu và lấy dữ liệu string, hash, gửi và nhận tin qua kênh Pub/Sub, đọc ghi stream và dọn dẹp cluster. | 05/10/2026 | 05/10/2026 | - [Module 4 - 1: Amazon ElastiCache - Redis](https://000061.awsfcaj.com/) <br> - [Module 4 - 2: Dùng AWS SDK với ElastiCache](https://000061.awsfcaj.com/4-sdkelasticache/) |
| 2 | **AWS Transit Gateway và kiến trúc mạng VPC nâng cao** <br> - Ôn tập hạ tầng toàn cầu AWS gồm Region, Availability Zone và Edge Location cùng các thành phần VPC cốt lõi như subnet, route table, ENI, Elastic IP, Internet Gateway, NAT Gateway, Security Group, NACL và VPC Endpoint. <br> - So sánh VPC Peering với mô hình định tuyến trung tâm AWS Transit Gateway kết nối các mạng Non-Prod, Production, Shared Services và hạ tầng tại chỗ qua bảng định tuyến, blackhole route, Site-to-Site VPN, Direct Connect và Network Load Balancer tầng 4. | 06/10/2026 | 06/10/2026 | - [Module 4 - 3: AWS Transit Gateway và kiến trúc mạng nâng cao](https://000092.awsfcaj.com/) |
| 3 | **Lưu trữ web tĩnh với CloudFront và S3 cùng họp nhóm chốt đề tài** <br> - Thực hành lưu trữ trang web tĩnh trên Amazon S3 bằng cách tạo bucket, tải lên file index.html và cấu hình Amazon CloudFront phía trước để tăng tốc tải trang và bảo vệ quyền truy cập trước khi dọn dẹp tài nguyên. <br> - Nhóm thảo luận và chốt đề tài để triển khai, đồng thời tìm hiểu và liệt kê những công việc cần làm cho từng role. | 07/10/2026 | 07/10/2026 | - [Module 4 - 4: CloudFront với S3 Bucket Origin](https://000094.awsfcaj.com/) |
| 4 | **Tạo CloudFront distribution, xóa cache invalidation và trang lỗi tùy chỉnh** <br> - Tìm hiểu kiến trúc mạng phân phối nội dung Amazon CloudFront, các điểm biên edge location, Origin Access Control để giữ bucket S3 ở trạng thái riêng tư và các gói cước. Tạo CloudFront distribution trỏ về S3 và đặt index.html làm trang gốc mặc định. <br> - Kiểm thử tính năng invalidation theo đường dẫn để xóa bản lưu cũ trên edge cache và kiểm tra header hit hoặc miss trong công cụ trình duyệt. Cấu hình trang lỗi tùy chỉnh cho mã lỗi 403 Forbidden và 504 Gateway Timeout để trả về giao diện HTML thân thiện. | 08/10/2026 | 08/10/2026 | - [Module 4 - 5: Tổng quan Workshop AWS CloudFront](https://000130.awsfcaj.com/) <br> - [Module 4 - 6: Tạo CloudFront Distribution](https://000130.awsfcaj.com/3-create-cloudfront-distribution/) <br> - [Module 4 - 7: Kiểm thử Distribution Invalidations](https://000130.awsfcaj.com/4-distribution-invalidations/) <br> - [Module 4 - 8: Cấu hình trang lỗi tùy chỉnh](https://000130.awsfcaj.com/5-custom-error-page/) |
| 5 | **Cấu hình Origin Group, Security Header và Cache Behavior trên CloudFront** <br> - Thiết lập tính sẵn sàng cao bằng cách tạo thêm một bucket S3 dự phòng ở region khác, cập nhật bucket policy cho phép CloudFront đọc dữ liệu và gom hai origin thành một nhóm để tự động chuyển hướng khi gặp lỗi 403 và 404. <br> - Áp dụng chính sách SecurityHeadersPolicy có sẵn để chèn thêm các header bảo mật như HSTS, X-Frame-Options và nosniff mà không cần sửa mã nguồn gốc. Tạo thêm cache behavior riêng cho đường dẫn /serverless với chính sách CachingDisabled và AllViewer. | 09/10/2026 | 09/10/2026 | - [Module 4 - 9: Tạo Origin Group](https://000130.awsfcaj.com/6-origin-group/) <br> - [Module 4 - 10: Cấu hình Response Headers](https://000130.awsfcaj.com/7-response-headers/) <br> - [Module 4 - 11: Tạo Cache Behavior](https://000130.awsfcaj.com/8--cache-behavior/) |
| 6 | **Triển khai Lambda@Edge và tìm hiểu Amazon WorkSpaces** <br> - Tạo hàm Lambda@Edge bằng Node.js tại region US East N. Virginia, cập nhật IAM trust policy cho dịch vụ edgelambda.amazonaws.com, chạy thử mã tạo bảng HTML từ request header và xuất bản phiên bản đánh số. Gắn hàm vào behavior /serverless tại sự kiện origin request và kiểm tra các bản sao replica trên toàn cầu. <br> - Khám phá dịch vụ máy trạm ảo Windows trên đám mây với Amazon WorkSpaces gồm các bước chuẩn bị môi trường, triển khai WorkSpaces, kết nối qua trình duyệt hoặc ứng dụng client và dọn dẹp tài nguyên. | 10/10/2026 | 10/10/2026 | - [Module 4 - 12: Tạo hàm Lambda@Edge](https://000130.awsfcaj.com/9-lambda@edge-function/) <br> - [Module 4 - 13: Triển khai Lambda@Edge lên CloudFront](https://000130.awsfcaj.com/10-deploy-lambda@edge-function/) <br> - [Module 4 - 14: Windows trên AWS - Amazon WorkSpaces](https://000093.awsfcaj.com/) |

### Kết quả đạt được tuần 4:

- **Caching với ElastiCache (Redis) và mạng Transit Gateway:**
  - Nắm cơ chế cluster mode của Redis và dùng Python Boto3 thao tác với string, hash, Pub/Sub và stream.
  - So sánh VPC Peering với mô hình hub-and-spoke của Transit Gateway cùng kết nối hybrid và Network Load Balancer.
- **Phân phối nội dung, failover và bảo mật trên CloudFront:**
  - Host web tĩnh trên S3 qua CloudFront với OAC, thử nghiệm xóa cache và cấu hình trang lỗi 403/504 tùy chỉnh.
  - Tạo Origin Group đa vùng để tự động chuyển đổi khi có lỗi và áp dụng chính sách security headers.
- **Xử lý tại biên với Lambda@Edge:**
  - Tạo cache behavior cho đường dẫn `/serverless` và triển khai hàm Lambda@Edge Node.js tại vùng `us-east-1`.
  - Cập nhật IAM trust policy và kiểm tra các bản sao tại edge location khi xử lý origin request.
- **Amazon WorkSpaces và lập kế hoạch đồ án nhóm:**
  - Triển khai, kết nối thử nghiệm máy ảo Windows trên Amazon WorkSpaces rồi dọn dẹp tài nguyên sau bài lab.
  - Chốt đề tài dự án cùng cả nhóm và phân chia đầu việc cụ thể cho từng vị trí.