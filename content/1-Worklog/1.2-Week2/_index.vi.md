---
title: "Worklog tuần 2"
date: 2026-11-03
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

* Học Module 4 (Going Global) và Module 5 (Networking) của khóa CPE.
* Hiểu cách chọn Region, cách tổ chức mạng trong Amazon VPC và các cách kết nối vào AWS.
* Tham gia sự kiện đầu tiên của chương trình.

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **CPE Module 4: Going Global**<br>+ Tiêu chí chọn Region (compliance, độ trễ, dịch vụ có sẵn, giá)<br>+ Hạ tầng toàn cầu: Region, Availability Zone, edge location, AWS Outposts<br>+ Infrastructure as Code với AWS CloudFormation (cách khai báo declarative)<br>+ Quiz 12 câu | 21/09/2026 | 21/09/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[01-04](https://youtu.be/pjr5a-HYAjI) [01-05](https://youtu.be/2PQYqH_HkXw)<br>[Lab 000037](https://000037.awsfcaj.com/) |
| 3 | **CPE Module 5: Networking (bài 1–2)**<br>+ Giới thiệu mạng trên AWS<br>+ Tổ chức tài nguyên trong Amazon VPC: subnet, Internet Gateway, Virtual Private Gateway | 22/09/2026 | 22/09/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[02-01](https://youtu.be/O9Ac_vGHquM) [Lab 000003](https://000003.awsfcaj.com/) |
| 4 | **CPE Module 5: Networking (bài 3)**<br>+ Các cách kết nối vào AWS: AWS Client VPN, AWS Site-to-Site VPN, AWS Direct Connect | 23/09/2026 | 23/09/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[02-03](https://youtu.be/CXU8D3kyxIc) [Lab 000003](https://000003.awsfcaj.com/) |
| 5 | **CPE Module 5: Networking (bài 4–5)**<br>+ Subnet public và private, Security Group, Network ACL<br>+ Xem demo dựng Amazon VPC trên Console | 24/09/2026 | 24/09/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[02-02](https://youtu.be/BPuD1l2hEQ4) [Lab 000003](https://000003.awsfcaj.com/) |
| 6 | **CPE Module 5: Networking (bài 6–7)**<br>+ Họp team project: lên ý tưởng, phân tích, nghiên cứu để chọn lọc idea phù hợp<br>+ Mạng toàn cầu: DNS, Amazon Route 53, Amazon CloudFront, AWS Global Accelerator<br>+ Ví dụ kiến trúc toàn cầu (Cloud in Real Life)<br>+ Viết note tổng hợp, quiz 14 câu | 25/09/2026 | 25/09/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[Lab 000094](https://000094.awsfcaj.com/) [Lab 000010](https://000010.awsfcaj.com/) |
| 7 | **Sự kiện: Buildrathon Kickoff (CMC Global x AWS Study Group)**<br>+ Talkshow "The Thinking Behind Building the Bot" về AI Agent tại văn phòng AWS Việt Nam<br>+ Ghi chép nội dung chính, chụp ảnh check-in | 26/09/2026 | 26/09/2026 | [Sự kiện 1](../../4-eventparticipated/4.1-event1/) |

### Kết quả đạt được tuần 2

* Hoàn thành Module 4 và 5 của khóa CPE, có note và quiz cho từng module.
* Giải thích được đường đi của request từ người dùng qua Route 53, CloudFront tới tài nguyên trong VPC.
* Tham gia talkshow về AI Agent (Buildrathon Kickoff) tại văn phòng AWS Việt Nam.

### Khó khăn và cách giải quyết

* Nhầm ba khái niệm High Availability, Agility và Elasticity. Sau khi làm quiz thì tách được: HA là hệ thống vẫn chạy khi một phần bị lỗi, Agility là tốc độ thử và triển khai cái mới, Elasticity là tăng giảm tài nguyên theo nhu cầu.
* Tưởng subnet "public" là do tên subnet hoặc do VPC có Internet Gateway. Thực ra **route table** mới quyết định: subnet public khi route table của nó có đường `0.0.0.0/0` trỏ tới Internet Gateway.
* Nhầm Site-to-Site VPN với Virtual Private Gateway, và CloudFront với Global Accelerator. Ghi lại bảng so sánh trong note: VPN là kết nối, Virtual Private Gateway là đầu nối phía AWS; CloudFront cache nội dung ở edge, Global Accelerator chỉ tối ưu đường mạng tới ứng dụng.
