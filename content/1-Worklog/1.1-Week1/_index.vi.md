---
title: "Worklog tuần 1"
date: 2026-11-03
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1

* Làm quen chương trình First Cloud AI Journey, nội quy và cách chấm điểm.
* Bắt đầu lộ trình The First Cloud Journey: tạo tài khoản, quản lý chi phí, AWS Support và IAM.
* Học Module 1 đến 3 của khóa AWS Cloud Practitioner Essentials (CPE): khái niệm cloud và các dịch vụ compute.

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **Khởi động chương trình**<br>+ Đọc thông tin chương trình, nội quy thực tập và cách chấm điểm<br>+ Xem lộ trình phần Explore AWS Services, lập checklist các workshop cần học<br>+ Lab 000001: gói Free Tier, cách nhận đủ credit và những dịch vụ dễ làm hao credit | 14/09/2026 | 14/09/2026 | [FCAJ rules](https://hcm-rules.awsfcaj.com/)<br>[FCJ: Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/)<br>[FCJ Lab 000001](https://000001.awsfcaj.com/) |
| 3 | **Lab 000007, 000009 và bắt đầu 000002**<br>+ AWS Budgets: cost budget, usage budget, RI budget, Savings Plans budget, dọn tài nguyên<br>+ AWS Support: các gói hỗ trợ, cách mở và quản lý support case<br>+ IAM: phần giới thiệu, IAM user và IAM group<br>+ Tới lab IAM thì chuyển sang học lý thuyết theo khóa CPE, sau đó đối chiếu lại với các bài trong lộ trình FCJ | 15/09/2026 | 15/09/2026 | [FCJ Lab 000007](https://000007.awsfcaj.com/)<br>[FCJ Lab 000009](https://000009.awsfcaj.com/)<br>[FCJ Lab 000002](https://000002.awsfcaj.com/) |
| 4 | **CPE Module 1: Introduction to the Cloud**<br>+ Mô hình client-server, định nghĩa cloud computing, các kiểu triển khai cloud<br>+ Sáu lợi ích của AWS Cloud<br>+ Hạ tầng toàn cầu: Region, Availability Zone, edge location<br>+ Shared Responsibility Model<br>+ Viết note tổng hợp, làm quiz 8 câu | 16/09/2026 | 16/09/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[01-01](https://youtu.be/HxYZAK1coOI) [01-02](https://youtu.be/IK59Zdd1poE) [01-03](https://youtu.be/HSzrWGqo3ME)<br>[01-04](https://youtu.be/pjr5a-HYAjI) [05-01](https://youtu.be/tsobAlSg19g) |
| 5 | **CPE Module 2: Compute in the Cloud**<br>+ Amazon EC2 và các nhóm instance type<br>+ Ba cách tạo tài nguyên (Console, CLI, SDK) đều gọi chung một bộ API<br>+ Các mô hình giá EC2<br>+ EC2 Auto Scaling và Elastic Load Balancing<br>+ Messaging với Amazon SQS và Amazon SNS<br>+ Quiz 12 câu | 17/09/2026 | 17/09/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[03-01](https://youtu.be/-t5h4N6vfBs) [03-07](https://youtu.be/Ew3QRaKJQSA) [02-03](https://youtu.be/CXU8D3kyxIc)<br>[Lab 000004](https://000004.awsfcaj.com/) [Lab 000006](https://000006.awsfcaj.com/) [Lab 000077](https://000077.awsfcaj.com/) |
| 5–6 | **CPE Module 3: Exploring Compute Services**<br>+ Serverless và AWS Lambda<br>+ Container và điều phối container: Amazon ECS, Amazon EKS, AWS Fargate<br>+ Các dịch vụ compute khác: Elastic Beanstalk, AWS Batch, Lightsail<br>+ Quiz 10 câu | 17/09/2026 | 18/09/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[Lab 000022](https://000022.awsfcaj.com/) [Lab 000015](https://000015.awsfcaj.com/)<br>[Lab 000016](https://000016.awsfcaj.com/) [Lab 000045](https://000045.awsfcaj.com/) |

### Kết quả đạt được tuần 1

* Nắm quy định và cách chương trình chấm điểm.
* Làm xong các lab đầu của lộ trình FCJ: tạo tài khoản, đặt budget và tìm hiểu AWS Support.
* Hoàn thành Module 1 đến 3 của khóa CPE, mỗi module có một file note và một bộ quiz.

### Khó khăn và cách giải quyết

* Dễ nhầm EC2 Auto Scaling với Elastic Load Balancing. Cách phân biệt: Auto Scaling thay đổi số lượng instance theo tải, còn ELB chia request cho các instance đang có.
* Hiểu sai giới hạn 15 phút của AWS Lambda là giới hạn cho cả hàng đợi. Thực ra đây là thời gian tối đa của **một lần gọi** hàm; việc chạy lâu hơn nên dùng dịch vụ khác như AWS Batch hoặc container.
