---
title: "Sự kiện 5"
date: 2026-11-14
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Báo cáo sự kiện: MEET UP

Tôi đã tham dự buổi **MEET UP** cộng đồng để tìm hiểu những yêu cầu cần thiết khi đưa một bản thử nghiệm AI vào môi trường vận hành thực tế tại doanh nghiệp cũng như cách **Amazon Bedrock AgentCore** hỗ trợ chạy các agent an toàn ở quy mô lớn. Qua bốn phiên chia sẻ chuyên sâu, các diễn giả đã phân tích cụ thể các mô hình kiến trúc, bài học triển khai thực tế từ doanh nghiệp và các thành phần cốt lõi trên AWS.

### Thông tin sự kiện

- **Ngày tổ chức:** November 14, 2026
- **Thời gian:** 09:00–12:00 (UTC+7)
- **Địa điểm:** Floor 26, Bitexco Financial Tower, Ho Chi Minh City
- **Vai trò:** Attendee

### Diễn giả nổi bật

| Diễn giả | Vai trò và Tổ chức |
| :--- | :--- |
| **Trần Phương Huyền** | AI Engineer Fresher, FPT Software. |
| **Nguyễn Lâm Anh** | AI Engineer, FCAJ. |
| **Huỳnh An Khương** | AI Engineer, FPT Software. |
| **Nguyễn Quốc Bảo** | Cloud Engineer, AWS First Cloud AI Journey. |
| **Khang Dương** | FCAJ member. |

### Mục tiêu tham dự

1. **Sẵn sàng đưa AI từ thử nghiệm lên vận hành thực tế:** Nắm bắt các yếu tố về kiến trúc, vận hành và tối ưu chi phí để chuyển đổi một bản demo AI thành dịch vụ tin cậy cho doanh nghiệp.
2. **Hạ tầng vận hành Agent được quản lý:** Tìm hiểu cách Amazon Bedrock AgentCore giải quyết bài toán cô lập phiên chạy, kết nối công cụ, quản trị định danh, lưu trữ bộ nhớ và giám sát ở quy mô lớn.

### Nội dung các phiên chia sẻ

#### 1. From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud — Khang Dương

- Diễn giả sử dụng hình ảnh ẩn dụ về ngành ẩm thực xuyên suốt bài trình bày: bản thử nghiệm giống như căn bếp gia đình, AI doanh nghiệp giống chuỗi nhà hàng lớn và điện toán đám mây đóng vai trò như bếp trung tâm.
- Nếu AI trong môi trường học thuật tập trung tối ưu độ chính xác trên tập dữ liệu sạch và cố định, thì AI doanh nghiệp phải tạo ra giá trị kinh doanh liên tục suốt ngày đêm trên dữ liệu thực tế luôn biến động phục vụ hàng triệu người dùng.
- Một hệ thống AI thực thụ đòi hỏi nhiều hơn một mô hình đơn lẻ, cần kết hợp đường ống dữ liệu và giám sát cùng bốn trụ cột chính: bảo mật với KMS, IAM và Guardrails; mở rộng linh hoạt bằng Lambda, Auto Scaling và Load Balancer; độ tin cậy qua kiểm tra sức khỏe, thử lại, chuyển đổi dự phòng và cảnh báo; cùng tối ưu chi phí bằng cơ chế trả theo mức dùng, chọn đúng cấu hình và lưu đệm.
- Cách ứng dụng AI hiệu quả là dùng mô hình lớn để điều phối tổng thể, giao các tác vụ đơn giản cho mô hình nhỏ chi phí thấp và lưu đệm những câu hỏi lặp lại.

#### 2. Enterprise Challenges and Amazon Bedrock AgentCore — Nguyễn Lâm Anh

- Nhiều bản thử nghiệm gặp khó khăn khi đưa lên vận hành vì mỗi nhóm phát triển đều phải xây dựng lại hạ tầng nền tảng giống nhau cho agent, bài toán này được minh họa qua câu chuyện của Duolingo về tầm quan trọng của một nền tảng agent dùng chung.
- Lập trình viên có thể xây dựng agent ngay trong ứng dụng bằng Strands Agents SDK thông qua việc kết hợp mô hình với các công cụ như tra cứu đơn hàng, trong khi AgentCore Runtime đảm nhận việc thực thi với tài nguyên tính toán được quản lý, cô lập từng phiên và tự động mở rộng.
- Theo phân tách trách nhiệm này, AgentCore lo phần hạ tầng chạy nền, còn đội ngũ phát triển làm chủ quy tắc nghiệp vụ, dữ liệu, công cụ và kiểm thử.
- Bản đồ kiến trúc của AgentCore bao gồm năm thành phần cốt lõi: Runtime, Identity, Gateway, Memory và Observability.

#### 3. From Prototype to Production: Case Studies — Trần Phương Huyền

- Việc đưa AI agent vào vận hành thực tế đối mặt với ba thách thức lớn: bảo mật và khả năng mở rộng, tích hợp hệ thống và quản lý ngữ cảnh, cùng khả năng quan sát và đánh giá chất lượng.
- Cox Automotive đã chuẩn hóa trên AgentCore với Runtime, Identity, Guardrails, Memory và Observability, đưa thành công 17 giải pháp agent vào vận hành từ 57 ý tưởng ban đầu và rút ngắn thời gian ước tính sửa chữa đội xe từ 8–48 giờ xuống còn khoảng 30 phút.
- Mobileye triển khai kiến trúc lai kết hợp hệ thống ticket tại chỗ với agent hỗ trợ trên đám mây truy xuất dữ liệu trực tiếp qua MCP, tự động hóa 66% số lượng ticket với tỷ lệ thành công đạt 98%.
- Vì agent không phát sinh lỗi ngoại lệ rõ ràng như phần mềm truyền thống nên mỗi lượt chạy đều phải được truy vết và chấm điểm bằng kiểm tra mã nguồn, LLM-as-a-judge và red teaming, đồng thời cần đặt mục tiêu cụ thể trước khi xây dựng.

#### 4. The Core of Agent: AgentCore Components — Nguyễn Quốc Bảo & Huỳnh An Khương

- **Identity:** Xác thực chiều vào kiểm tra người dùng đang gọi agent, xác thực chiều ra kiểm soát việc agent truy cập tài nguyên thay mặt người dùng, và Workload Access Token mang theo đồng thời cả định danh của agent lẫn người dùng.
- **Gateway:** Chuyển đổi các API và công cụ sẵn có thành công cụ chuẩn MCP đi kèm tìm kiếm công cụ, kiểm soát truy cập chi tiết và kết nối riêng tư, giúp agent không cần tích hợp riêng lẻ cho từng công cụ.
- **Memory:** Bộ nhớ ngắn hạn lưu trữ lịch sử tương tác thô, trong khi bộ nhớ dài hạn trích xuất sở thích, bản tóm tắt và nhật ký tình huống vào kho vector được mã hóa và phân tách theo từng namespace.
- **Observability:** Xuất dữ liệu truy vết tương thích chuẩn OpenTelemetry cho lượng token, lệnh gọi công cụ và lệnh gọi LLM, tích hợp trực tiếp với CloudWatch.
- **Ứng dụng vào hệ thống thực tế:** Kết hợp các mẫu đa agent với Strands gồm định tuyến, tuần tự, song song và đánh giá tối ưu cùng vòng lặp ReAct, RAG, phê duyệt có sự tham gia của con người và công cụ truy vết Langfuse.

### Bài học rút ra

- **Lập kế hoạch vượt ra ngoài bản demo:** Một bản demo chạy được mới chỉ là điểm khởi đầu; các yếu tố bảo mật, mở rộng, độ tin cậy và chi phí cần được tính toán ngay từ ngày đầu tiên.
- **Kết nối dữ liệu thực kèm phân quyền rõ ràng:** Agent chỉ phát huy giá trị khi được kết nối với hệ thống và dữ liệu thực tế dưới các giới hạn quyền hạn minh bạch về phạm vi được phép thao tác.
- **Ghi nhật ký và đánh giá mọi lượt chạy:** Do agent thường thất bại âm thầm thay vì báo lỗi trực diện, đội ngũ cần xác định mục tiêu đo lường trước khi xây dựng và duy trì giám sát, đánh giá liên tục.

### Cảm nhận cá nhân

Tôi cảm thấy rất vui và trân trọng khi các diễn giả đã dành nhiều thời gian và tâm huyết chia sẻ những kiến thức thực tiễn vô cùng giá trị cho chặng đường sắp tới. Khi có cơ hội làm việc tại các tập đoàn, doanh nghiệp lớn và tham gia trực tiếp vào những dự án quy mô, tôi sẽ không còn cảm thấy bỡ ngỡ nhờ đã được tiếp cận và lắng nghe những chủ đề này từ trước. Với một người mới bắt đầu làm quen với Cloud và AWS, tôi thực sự ấn tượng trước khối lượng kiến thức mới mẻ nhưng rất cuốn hút, giúp giải đáp được nhiều thắc mắc của bản thân trong quá trình học tập.

---
Checked in at the event below:

![MEET UP](/images/4-EventParticipated/4.5-Event5/check-in.webp)