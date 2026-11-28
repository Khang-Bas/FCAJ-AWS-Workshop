---
title: "Sự kiện 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Báo cáo sự kiện: MEET UP

Tôi đã tham dự sự kiện cộng đồng **MEET UP** để tìm hiểu các phương pháp triển khai AI agent trong thực tế, cách chia sẻ tài nguyên mạng giữa nhiều tài khoản AWS và quy trình tự động hóa kiểm tra bảo mật. Xuyên suốt năm phiên chia sẻ kỹ thuật cùng các phần trình diễn trực tiếp, các diễn giả đã phân tích chi tiết kiến trúc triển khai, những đánh đổi khi vận hành và cơ chế kiểm soát quyền hạn trên AWS.

### Thông tin sự kiện

- **Ngày tổ chức:** October 24, 2026
- **Thời gian:** 09:00–12:00 (UTC+7)
- **Địa điểm:** Floor 26, Bitexco Financial Tower, Ho Chi Minh City
- **Vai trò:** Attendee

### Diễn giả nổi bật

| Diễn giả | Vai trò và Tổ chức |
| :--- | :--- |
| **Kiệt Trần** | AI Engineer, Revve AI. |
| **Long Huỳnh** | DevSecOps, Styl Solution. |
| **Thịnh Nguyễn** | Styl Solution. |
| **Xuân An** | Leader, AWS Student Builder Group HCMUTE. |
| **Khoa Kiều** | Tech Lead, ACB. |
| **Nghi Danh** | AWS Community Builder. |

### Mục tiêu tham dự

1. **Thiết kế Agent và Quản lý bộ nhớ:** Tìm hiểu cách các agent giọng nói và lập trình tổ chức luồng xử lý hội thoại, cô lập môi trường thực thi cũng như kiểm soát ngữ cảnh và lượng token tiêu thụ.
2. **Chia sẻ tài nguyên mạng đa tài khoản:** Nắm bắt cơ chế tái sử dụng hạ tầng mạng cốt lõi giữa nhiều tài khoản AWS mà vẫn duy trì quyền quản trị tập trung.
3. **Tự động hóa kiểm tra bảo mật:** Khảo sát cách các công cụ bảo mật ứng dụng AI rà soát mã nguồn hạ tầng và thực hiện kiểm thử xâm nhập trên môi trường thử nghiệm.

### Nội dung các phiên chia sẻ và Demo thực tế

#### 1. Hear, Think, Speak: Trợ lý giọng nói AI tiếng Việt

- Phần demo trực tiếp trình diễn một AI phỏng vấn gọi điện trao đổi bằng tiếng Việt trong ba phút với ứng viên vị trí Cloud Engineer, sau đó tự động xuất ra bản ghi hội thoại, tóm tắt nội dung và chấm điểm đánh giá.
- Kịch bản cuộc gọi đi theo trình tự rõ ràng từ chào hỏi, khai thác kinh nghiệm làm việc, đặt hai câu hỏi kỹ thuật, dành thời gian cho ứng viên đặt câu hỏi đến lời chào kết thúc.
- Để vận hành mượt mà chuỗi chuyển đổi giọng nói sang văn bản, xử lý LLM và tổng hợp giọng nói, hệ thống cần xử lý tốt tiếng Việt, hỗ trợ ngắt lời tự nhiên, giữ độ trễ thấp và kiểm duyệt nội dung trước khi phát âm thanh.

#### 2. Chia sẻ tài nguyên đa tài khoản với AWS Resource Access Manager

- Dịch vụ AWS Resource Access Manager cho phép chia sẻ subnet, Transit Gateway và các quy tắc Route 53 Resolver giữa nhiều tài khoản AWS nhằm tái sử dụng hạ tầng sẵn có.
- Tài khoản sở hữu vẫn giữ quyền quản lý trực tiếp tài nguyên, trong khi quyền truy cập được kiểm soát chặt chẽ thông qua quyền hạn RAM, chính sách IAM và Service Control Policy.
- Mô hình này phù hợp với các doanh nghiệp có nhiều nhóm phát triển vận hành trên các tài khoản tách biệt nhưng cần quản lý mạng tập trung.

#### 3. Rà soát mã nguồn và Kiểm thử bảo mật với AWS Continuum / Security Agent

- Phiên chia sẻ minh họa khả năng rà soát thiết kế hệ thống, mã Terraform, mã nguồn ứng dụng cùng các pull request hoặc merge request trên GitHub và GitLab bằng cách bình luận trực tiếp vào dòng mã bị ảnh hưởng và đề xuất bản vá.
- Bên cạnh phân tích tĩnh, agent còn có thể kiểm thử xâm nhập trên môi trường SIT và UAT bằng tài khoản thử nghiệm, dò tìm chuỗi lỗ hổng khai thác, xuất sơ đồ tấn công kèm bằng chứng và kiểm thử lại sau khi đội ngũ khắc phục lỗi.
- Khi áp dụng quy trình này, kỹ sư cần tính đến luồng đăng nhập xác thực, ngữ cảnh nghiệp vụ của hệ thống và mức tiêu thụ giờ tác vụ.

#### 4. Cô lập phiên chạy và Quản lý bộ nhớ trong Amazon Bedrock AgentCore

- Môi trường thực thi Bedrock AgentCore Runtime hỗ trợ cô lập từng phiên làm việc bằng MicroVM, quản lý phiên bản runtime và tách biệt các endpoint DEV với PROD.
- Hệ thống bộ nhớ lưu giữ lịch sử tương tác ngắn hạn đồng thời trích xuất thông tin dài hạn chạy ngầm để tái sử dụng cho các phiên làm việc tiếp theo.
- Các chiến lược lưu trữ bộ nhớ bao gồm bản tóm tắt hội thoại, sở thích người dùng, dữ kiện ngữ nghĩa và nhật ký tình huống ghi lại cách thức hoàn thành từng tác vụ.

#### 5. Vận hành liên tục và Kiểm soát ngữ cảnh với Kiro Crew

- Kiro Crew sử dụng các agent hỗ trợ rà soát mã nguồn và kiểm tra hệ thống liên tục suốt ngày đêm, được minh họa qua bài demo thu thập dữ liệu thị trường việc làm và tạo biểu đồ trực quan ngay dưới dạng Artifacts trong khung chat.
- Để kiểm soát dung lượng ngữ cảnh, tính năng Auto Compact giúp nén thông tin hội thoại trong khi công cụ phân tách ngữ cảnh hiển thị mức tiêu thụ token theo từng thành phần, kết hợp với việc dọn dẹp bộ nhớ cũ định kỳ.
- Việc giới hạn quyền hạn của agent là yêu cầu bắt buộc nhằm ngăn chặn rủi ro xóa nhầm hạ tầng hoặc làm lộ thông tin xác thực và khóa bí mật.

### Bài học rút ra và Cảm nhận cá nhân

- **Bài học thực tiễn:** Một hệ thống agent hiệu quả đòi hỏi quản lý chặt chẽ ngữ cảnh và bộ nhớ để giữ lại thông tin hữu ích đồng thời tối ưu lượng token, đi kèm nguyên tắc phân quyền tối thiểu, kiểm tra kết quả đầu ra và kiểm thử lại sau mỗi lần vá lỗi.
- **Cảm nhận cá nhân:** Phần demo phỏng vấn bằng AI tiếng Việt gây ấn tượng mạnh với tôi nhờ khả năng đối thoại tự nhiên, còn phần hỏi đáp về Kiro Crew là nội dung tôi tâm đắc nhất vì đi thẳng vào các bài toán thực tế về token, bộ nhớ và phân quyền cho agent.

Checked in at the event below:

![MEET UP](/images/4-EventParticipated/4.3-Event3/check-in.png)