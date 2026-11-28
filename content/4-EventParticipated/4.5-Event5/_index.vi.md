---
title: "Sự kiện 5: FCAJ x FPTU – Cloud Mastery 1"
date: 2026-11-03
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Bài thu hoạch “FCAJ x FPTU: Cloud Mastery 1”

Buổi chia sẻ chính thức của chương trình First Cloud AI Journey dành cho sinh viên Đại học FPT, xoay quanh việc đưa ứng dụng AI từ bản thử nghiệm lên môi trường doanh nghiệp và các thành phần của Amazon Bedrock AgentCore.

### Mục Đích Của Sự Kiện

- Chỉ ra khoảng cách giữa một mô hình AI chạy được trong lớp học và một ứng dụng AI phục vụ hàng triệu người dùng.
- Giới thiệu cách các doanh nghiệp xây AI agent trên AWS qua các case study thật.
- Đi sâu vào các thành phần của Amazon Bedrock AgentCore: Runtime, Identity, Gateway, Memory, Observability.

### Danh Sách Diễn Giả

- **Khang Dương** – FCAJ member
- **Huyền** – AI Engineer Fresher, FPT Software HCMC
- **Nguyễn Lâm Anh** – AI Engineer, FCAJ
- **Nguyễn Quốc Bảo** – Cloud Engineer, AWS First Cloud AI Journey
- **Huỳnh An Khương** – AI Engineer, FPT Software

### Nội Dung Nổi Bật

#### From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud

- So sánh bằng hình ảnh nhà hàng: prototype là bếp nhà, AI doanh nghiệp là chuỗi nhà hàng, cloud là bếp trung tâm. AI trong lớp học nhắm tới độ chính xác trên bộ dữ liệu sạch, còn AI doanh nghiệp phải tạo giá trị kinh doanh với dữ liệu thay đổi liên tục, hàng triệu người dùng và chạy 24/7.
- Một ứng dụng AI cần nhiều hơn mô hình, gồm bốn trụ cột:
  - **Bảo mật:** KMS cho dữ liệu, IAM cho quyền truy cập, Guardrails cho rủi ro riêng của AI.
  - **Khả năng mở rộng:** Lambda, Auto Scaling, Load Balancer.
  - **Độ tin cậy:** health check, retry, failover, alarm.
  - **Chi phí:** trả theo mức dùng, chọn đúng cỡ tài nguyên, caching.
- Dùng AI khôn ngoan: một mô hình lớn làm "bếp trưởng" điều phối, các mô hình nhỏ, rẻ làm từng việc; chọn đúng mô hình cho đúng việc và cache các câu hỏi lặp lại.

#### AI in Enterprise: Enterprise Challenges and Amazon Bedrock AgentCore

- **Case study Cox Automotive:** khi mở rộng agent trong doanh nghiệp gặp hai vấn đề, bảo mật (agent truy cập dữ liệu nhạy cảm, cần quyền chi tiết cho từng agent) và thiếu một môi trường chuẩn để chạy, điều phối agent. Họ chuẩn hóa trên AgentCore Runtime, AgentCore Identity và Amazon Bedrock Guardrails, rồi đưa 17 agent vào production từ 57 ý tưởng.
- **Case study Mobileye:** agent hỗ trợ kỹ thuật theo mô hình hybrid, hệ thống ticket nằm on-premises còn agent chạy trên AgentCore. Credential nằm trong Secrets Manager, mọi bước được trace. Agent tự động xử lý khoảng 66% tổng số ticket, thời gian phản hồi giảm từ vài giờ xuống khoảng 1 phút.
- **Agent không "báo lỗi" như code thường,** nên phải quan sát và chấm điểm từng lượt chạy: kiểm tra bằng code, dùng LLM-as-a-judge, red teaming.
- **Ba điều rút ra từ phần này:**
  - Đưa bảo mật và khả năng mở rộng vào nền móng ngay từ đầu, không vá sau.
  - Agent chỉ tạo giá trị khi được nối với hệ thống và dữ liệu thật.
  - Không đo được thì không tin được: ghi log mọi thứ, đặt mục tiêu trước.
- **Case study Duolingo:** mỗi nhóm tự dựng lại cùng một bộ hạ tầng cho agent, nên cần một nền tảng agent dùng chung.
- **Strands Agents SDK và AgentCore Runtime:** viết agent bằng Strands (ví dụ trong buổi là một agent tra cứu đơn hàng), chạy trên AgentCore Runtime. Runtime lo compute, cô lập phiên và mở rộng; người làm vẫn phải lo quy tắc nghiệp vụ, dữ liệu, công cụ và kiểm thử.

#### Lõi của Agent

- **AgentCore Identity:** tách xác thực chiều vào (người dùng có được gọi agent không) và chiều ra (agent có được truy cập tài nguyên thay mặt người dùng không), theo khung 5 bước.
- **AgentCore Gateway:** cổng chung để agent dùng công cụ và API qua MCP, có tìm kiếm công cụ và phân quyền, dùng được cho hàng trăm agent và hàng nghìn công cụ.
- **AgentCore Memory:** bộ nhớ ngắn hạn (lưu nguyên cuộc trò chuyện) và dài hạn (rút ra ý chính, sở thích người dùng, lưu trong vector store). Bộ nhớ là phần hay bị bỏ quên khi xây ngữ cảnh cho agent.
- **AgentCore Observability:** "Bạn không thể sửa, thứ bạn không thể thấy". Trace từng bước của agent (lời gọi công cụ, lời gọi LLM, token, độ trễ) và đưa lên dashboard cùng các chỉ số sức khỏe của dịch vụ. Observability tích hợp với Amazon CloudWatch.

#### Hỏi đáp và kết thúc chương trình

- Người tham dự đặt câu hỏi cho diễn giả về các chủ đề đã trình bày.
- Mini quiz cuối buổi, điền form phản hồi và chụp ảnh lưu niệm cùng diễn giả.

### Những Gì Học Được

#### Hệ thống quanh mô hình

- Phần khó của AI trong doanh nghiệp không nằm ở mô hình mà ở hệ thống quanh nó: bảo mật, độ tin cậy, khả năng mở rộng và chi phí.

#### Danh tính và quyền cho agent

- Với agent, quản lý danh tính và quyền phải tách hai chiều: ai được gọi agent, và agent được làm gì thay mặt người dùng.

#### Quan sát và đánh giá agent

- Agent có thể trả lời sai mà không báo lỗi, nên phải trace và đánh giá từng lượt chạy thay vì chỉ chờ lỗi xuất hiện.

#### Chi phí khi dùng mô hình

- Không phải câu hỏi nào cũng cần mô hình lớn. Chia việc cho mô hình nhỏ và cache câu hỏi lặp lại giúp giảm chi phí rõ rệt.

### Một số hình ảnh khi tham gia sự kiện

![Ảnh check-in tại sự kiện Cloud Mastery 1](/images/4-EventParticipated/4.5-Event5/checkin.jpg)

*Hình 1: Check-in tại phòng sự kiện, tầng 26 Bitexco Financial Tower, sáng 14/11/2026.*

![Phiên From Prototype to Production](/images/4-EventParticipated/4.5-Event5/slide-prototype-to-production.jpg)

*Hình 2: Phiên mở đầu "From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud".*

![Các thành phần của Amazon Bedrock AgentCore](/images/4-EventParticipated/4.5-Event5/slide-agentcore-map.jpg)

*Hình 3: Slide tổng quan các thành phần của Amazon Bedrock AgentCore: Runtime, Identity, Gateway, Memory, Observability.*

> Tổng thể, sự kiện giúp mình hiểu đưa AI lên production là bài toán hệ thống: bảo mật, độ tin cậy, khả năng quan sát và chi phí quan trọng không kém bản thân mô hình.
