---
title: "Sự kiện 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Báo cáo sự kiện: The Thinking Behind Building the Bot

Tôi đã tham dự buổi talkshow **The Thinking Behind Building the Bot** do **CMC Global** và **VietAWS** đồng tổ chức để tìm hiểu cách các hệ thống AI Agent vượt ra khỏi phạm vi trả lời câu hỏi đơn lẻ nhằm giải quyết những bài toán thực tế trong phát triển phần mềm và vận hành doanh nghiệp. Các phiên chia sẻ tập trung vào cách một bot tự động nắm bắt ngữ cảnh, phối hợp cùng đội ngũ kỹ thuật và hoạt động trong giới hạn tự chủ được kiểm soát chặt chẽ.

### Thông tin sự kiện

| Ngày tổ chức | Thời gian | Địa điểm | Đơn vị tổ chức | Vai trò |
| :--- | :--- | :--- | :--- | :--- |
| Thứ Bảy, ngày 26/09/2026 | 09:00–12:00 UTC+7 | Tầng 26, Tòa nhà Bitexco Financial Tower, số 2 đường Hải Triều, phường Sài Gòn, Thành phố Hồ Chí Minh | CMC Global × VietAWS | Người tham dự |

### Diễn giả nổi bật

| Diễn giả | Vai trò và Tổ chức |
| :--- | :--- |
| **Bùi Nhật Trường** | Technical Leader, CMC Global. |
| **Nguyễn Gia Hưng** | Head of Solutions Architect, AWS. |

### Chương trình công bố

- **09:00–09:30 | Buildathon Kickoff:** Giới thiệu thử thách, mục tiêu, tiêu chí chấm điểm và tổng quan về AWS Cloud cùng GenAI.
- **09:30–09:45 | Ice-breaking:** Giao lưu với các thành viên tham dự và chuẩn bị phối hợp nhóm.
- **09:45–10:30 | Talkshow: Building a Career in Cloud & AI:** Góc nhìn từ thực tế doanh nghiệp, các dự án ứng dụng và cơ hội phát triển nghề nghiệp.
- **10:30–10:45 | Q&A:** Giải đáp thắc mắc về AWS, GenAI, định hướng nghề nghiệp, chứng chỉ và thử thách của chương trình.
- **10:45–11:15 | AI Agent Challenge:** Thực hành prompt engineering, RAG, knowledge base và các khái niệm cốt lõi về AI Agent.
- **11:15–11:20 | Closing Remarks:** Chia sẻ tài nguyên học tập và các hoạt động cộng đồng tiếp theo.

### Mục tiêu tham dự

1. **Vòng lặp hành động của Agent:** Tìm hiểu cách AI Agent chuyển dịch từ việc chỉ phản hồi câu hỏi sang lựa chọn công cụ và thực thi từng bước để đạt mục tiêu đề ra.
2. **Phối hợp liên múi giờ:** Liên hệ thiết kế agent với quy trình làm việc giữa khối kinh doanh và phát triển phần mềm ở các múi giờ khác nhau, bao gồm ngữ cảnh ticket, ghi chú tiến độ, cảnh báo sự cố và phân quyền tự chủ có kiểm soát.
3. **Trao đổi cộng đồng và nghề nghiệp:** Tham gia thử thách AI Agent Challenge, đồng thời trao đổi kinh nghiệm về dự án thực tế, bộ kỹ năng Cloud và AI cùng lộ trình phát triển sự nghiệp.

### Nội dung nổi bật và Demo thực tế

#### Xây dựng AI Agent như một thành viên trong đội phát triển

Thay vì chỉ nhìn nhận bot như một giao diện hỏi đáp thông thường, các diễn giả định vị AI Agent như một cộng sự có khả năng hiểu ngữ cảnh, tận dụng bộ nhớ và tự quyết định bước xử lý tiếp theo. Cách tiếp cận này đặt ra những bài toán kiến trúc quan trọng về việc nên ủy thác tác vụ nào và giới hạn quyền hạn của hệ thống ở mức độ bao nhiêu. Bên cạnh các thảo luận về ứng dụng doanh nghiệp, bài toán phát triển phần mềm và thử thách tương tác cùng bot, sự kiện còn mở ra cơ hội kết nối doanh nghiệp, trao đổi ý tưởng và tham gia phỏng vấn trực tiếp.

#### Demo phối hợp giữa Business, Development và QA qua các múi giờ

- Phần trình diễn trực tiếp mô phỏng quy trình làm việc khi bộ phận kinh doanh và đội ngũ phát triển hoạt động ở hai múi giờ tách biệt, trong đó phía kinh doanh gửi ticket cho AI Agent vào khung giờ lập trình viên đã nghỉ làm.
- Trong khoảng thời gian ngoài giờ hành chính, agent tự động tiếp nhận yêu cầu, ghi nhận nhật ký tiến độ cùng các vướng mắc phát sinh và gửi thông báo để kỹ sư nắm bắt ngay ngữ cảnh khi bắt đầu ngày làm việc mới, minh họa rõ nét cách cộng tác bất đồng bộ giữa các nhóm.

### Bài học rút ra

#### 1. Cân bằng mức độ tự chủ với rủi ro vận hành

- Quyết định của mô hình ngôn ngữ không thể thay thế cơ chế phân quyền hợp lệ. Quyền truy cập công cụ cần được giới hạn chặt chẽ kèm bước kiểm tra tham số đầu vào, đồng thời mọi thao tác làm thay đổi dữ liệu quan trọng hoặc hệ thống thực tế đều phải có quy trình phê duyệt và khôi phục rõ ràng, chẳng hạn cấu hình [xác nhận của người dùng cho hành động của agent](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html).
- Để đưa một bản demo ấn tượng vào vận hành ổn định, đội ngũ phát triển cần đánh giá tỷ lệ hoàn thành tác vụ, các tình huống lỗi, độ trễ và chi phí, đồng thời kiểm tra dấu vết thực thi qua [AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html) mỗi khi hành vi hệ thống sai lệch so với kỳ vọng.

#### 2. Phân tách ngữ cảnh hội thoại, bộ nhớ và RAG

- Lịch sử hội thoại chỉ giúp duy trì ngữ cảnh trong một phiên tương tác hiện tại, trong khi bộ nhớ dài hạn đòi hỏi chiến lược lưu trữ và truy xuất trạng thái có chủ đích. Ngược lại, RAG truy xuất các tài liệu liên quan để làm căn cứ cho câu trả lời thay vì ghi nhớ các yêu cầu trước đó của người dùng, như được trình bày trong tài liệu về [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) và [Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html).
- Khi bàn giao công việc lại cho lập trình viên ở ca làm việc tiếp theo, hệ thống cần cung cấp đầy đủ yêu cầu gốc của ticket, lịch sử các bước đã thực thi và những câu hỏi còn bỏ ngỏ. Việc lưu giữ trạng thái vận hành của ticket phục vụ mục đích khác với việc tra cứu tài liệu tham khảo, và cả hai luồng đều cần kiểm tra độc lập về độ tin cậy của nguồn dữ liệu cũng như quyền truy cập.

#### 3. Xác định rõ mục tiêu và vòng lặp thực thi

- Mỗi luồng xử lý của agent cần xác định cụ thể nhiệm vụ, tiêu chí hoàn thành đo lường được, danh sách công cụ được phép gọi và điều kiện dừng. Theo cơ chế [điều phối agent trên AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-how.html), mô hình LLM đề xuất bước tiếp theo, còn mã nguồn ứng dụng sẽ thực thi công cụ hợp lệ và trả kết quả về cho vòng lặp kế tiếp.
- Như bài demo bàn giao ticket đã chỉ ra, ghi chú tiến độ cần tách bạch rõ phần việc đã xong, các điểm nghẽn hiện tại và hành động tiếp theo dành cho lập trình viên. Riêng với các tác vụ kiểm thử QA, thông báo hoàn tất phải đi kèm kết quả kiểm tra cụ thể hoặc nêu rõ những hạng mục vẫn cần xác minh thủ công.

### Tài liệu tham khảo

1. [Event program and poster](https://luma.com/8fe9vvps)
2. [CMC Global Careers: event recap](https://vn.linkedin.com/company/cmc-global-careers)
3. [AWS: What are AI Agents?](https://aws.amazon.com/what-is/ai-agents/)
4. [AWS: AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
5. [AWS: Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
6. [AWS: Agent action confirmation](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html)
7. [AWS: AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)

Checked in at the event below:

![CMC Global × VietAWS](/images/4-EventParticipated/4.1-Event1/check-in.png)