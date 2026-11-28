---
title: "Worklog tuần 4"
date: 2026-11-03
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

* Hoàn thành Module 7 (Databases) của khóa CPE và ôn lại Module 1 đến 7.
* Chuẩn bị cho dự án nhóm CPAWS: dự báo giá vàng, bạc, dầu thô và chatbot giải thích dự báo, chạy serverless trên AWS.
* Nhận vai trò Platform trong nhóm 5 người và cài đặt môi trường làm việc.

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **CPE Module 7: Databases**<br>+ Shared Responsibility Model cho database<br>+ Amazon RDS và Amazon Aurora; Multi-AZ và Read Replica<br>+ Amazon DynamoDB (NoSQL), ElastiCache và DAX<br>+ DocumentDB, Neptune, AWS Backup<br>+ Quiz 15 câu, cập nhật bảng tiến độ: xong Module 1–7<br>+ Nhóm tạo repo dự án CPAWS | 05/10/2026 | 05/10/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[06-01](https://youtu.be/OOD2RwWuLRw) [06-02](https://youtu.be/qbrobQZrokY) [06-03](https://youtu.be/UvdiRW34aNI)<br>[Lab 000005](https://000005.awsfcaj.com/) [Lab 000060](https://000060.awsfcaj.com/) [Lab 000061](https://000061.awsfcaj.com/) |
| 3 | **Ôn tập Module 1–7**<br>+ Làm bộ câu tự kiểm tra của Module 6<br>+ Ôn lại các điểm hay nhầm đã ghi trong note từng module | 06/10/2026 | 06/10/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>[FCJ: Explore AWS Services](https://cloudjourney.awsfcaj.com/1-explore/) |
| 4 | **Bắt đầu dự án nhóm CPAWS**<br>+ Clone repo, đọc proposal, kiến trúc dự kiến và các ADR<br>+ Lên danh sách việc tuần đầu của mảng Platform | 07/10/2026 | 07/10/2026 | [Repo CPAWS](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| 5 | **Học Git và cài công cụ**<br>+ Git cơ bản: clone, branch, commit, push, pull request<br>+ Cài Python 3.11, Node.js, AWS CLI v2, AWS CDK CLI | 08/10/2026 | 08/10/2026 | [Pro Git](https://git-scm.com/book/en/v2)<br>[FCJ Lab 000011](https://000011.awsfcaj.com/) |
| 6 | **Tìm hiểu Infrastructure as Code**<br>+ Cách CDK sinh template CloudFormation<br>+ Các lệnh `cdk synth`, `cdk diff`, `cdk deploy` | 09/10/2026 | 09/10/2026 | [FCJ Lab 000037](https://000037.awsfcaj.com/)<br>[FCJ Lab 000038](https://000038.awsfcaj.com/) |
| 7 | **Quy trình nhánh và CI**<br>+ Thống nhất nhánh `developer` (mặc định) và `production`, PR vào `developer`<br>+ Thiết lập CI chạy `ruff` và `pytest`<br>+ Viết file bàn giao để ghi lại vai trò, môi trường và tiến độ | 10/10/2026 | 10/10/2026 | [GitHub Actions](https://docs.github.com/en/actions)<br>[FCJ Lab 000017](https://000017.awsfcaj.com/) |

### Kết quả đạt được tuần 4

* Hoàn thành Module 1 đến 7 của khóa CPE, mỗi module có note và quiz.
* Nhận vai trò Platform trong dự án CPAWS: viết và deploy hạ tầng bằng CDK, build image, làm web và Amplify.
* Máy đã có đủ công cụ (Git, Python, Node.js, AWS CLI, CDK) và đã nắm quy trình nhánh, PR của nhóm.

### Khó khăn và cách giải quyết

* Nhầm Multi-AZ với Read Replica của RDS. Cách nhớ: Multi-AZ để chịu lỗi (bản standby không nhận đọc), Read Replica để tăng khả năng đọc.
* Nhầm số Aurora Replica (tối đa 15) với 6 bản sao dữ liệu của tầng storage Aurora. Đây là hai lớp khác nhau: replica là instance để đọc, 6 bản sao là cách storage giữ dữ liệu qua 3 AZ.
* Chưa từng dùng Git trước dự án. Học theo từng bước trên chính repo của nhóm và chỉ chạy các lệnh có rủi ro (commit, push, merge) sau khi hiểu tác động và cách hoàn tác.
