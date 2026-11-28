---
title: "Worklog tuần 3"
date: 2026-11-03
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

* Học Module 6 (Storage) của khóa CPE, module dài nhất với 11 bài.
* Phân biệt được block, object và file storage, và biết khi nào dùng EBS, S3, EFS, FSx.
* Tham gia hai sự kiện: Watch Party AWS Cloud & AI Day Hanoi và Fireside Chat với Dr. Werner Vogels.

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **CPE Module 6: Storage (bài 1–3)**<br>+ Block, object và file storage; Shared Responsibility Model áp dụng cho storage<br>+ EC2 instance store và Amazon EBS<br>+ Vòng đời dữ liệu EBS: snapshot tăng dần, Amazon Data Lifecycle Manager | 28/09/2026 | 28/09/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[03-03](https://youtu.be/yAR6QRT3N1k) [03-04](https://youtu.be/hKr_TfGP7NY)<br>[Lab 000088](https://000088.awsfcaj.com/) |
| 3 | **Sự kiện: AWS Cloud & AI Day Hanoi – Watch Party TP. HCM**<br>+ Theo dõi các phiên phát từ Hà Nội về agentic AI và hạ tầng AWS tại Việt Nam<br>+ Ghi chép nội dung chính, chụp ảnh check-in<br>**Họp team project: Hoàn thiện idea, bổ sung thêm các tính năng dự kiến** | 29/09/2026 | 29/09/2026 | [Sự kiện 2](../../4-eventparticipated/4.2-event2/) |
| 4 | **CPE Module 6: Storage (bài 4–6)**<br>+ Amazon S3: bucket, object, Block Public Access, bucket policy<br>+ Các storage class của S3 và S3 Lifecycle<br>+ Xem demo thao tác S3 trên Console | 30/09/2026 | 30/09/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[04-01](https://youtu.be/_yunukwcAwc) [04-02](https://youtu.be/mPBjB6Ltl_Q)<br>[Lab 000057](https://000057.awsfcaj.com/) |
| 5 | **CPE Module 6: Storage (bài 7–9)**<br>+ Amazon EFS và các lớp lưu trữ của EFS<br>+ Amazon FSx và cách chọn loại FSx theo workload<br>+ AWS Storage Gateway: S3 File Gateway, Volume Gateway, Tape Gateway | 01/10/2026 | 01/10/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[04-03](https://youtu.be/YXn8Q_Hpsu4) [Lab 000025](https://000025.awsfcaj.com/)<br>[Lab 000024](https://000024.awsfcaj.com/) |
| 6 | **Sự kiện: Fireside Chat với Dr. Werner Vogels (sáng)**<br>+ Nghe CTO Amazon chia sẻ về vận hành hệ thống quy mô lớn, nguồn gốc DynamoDB và vai trò kỹ sư trong thời AI<br>**CPE Module 6: Storage (bài 10–11, chiều)**<br>+ AWS Elastic Disaster Recovery<br>+ So sánh các dịch vụ lưu trữ theo tình huống thực tế<br>+ Viết note tổng hợp có bảng so sánh toàn module và bộ câu tự kiểm tra | 02/10/2026 | 02/10/2026 | [Khóa CPE (AWS Skill Builder)](https://skillbuilder.aws/)<br>FCJ tương ứng:<br>[Lab 000100](https://000100.awsfcaj.com/) [Lab 000013](https://000013.awsfcaj.com/) |

### Kết quả đạt được tuần 3

* Hoàn thành đủ 11 bài của Module 6, có bảng so sánh các dịch vụ lưu trữ.
* Chọn được dịch vụ lưu trữ cho từng tình huống: S3 cho static website và backup, EBS cho database trên EC2, EFS khi nhiều instance cần dùng chung file.
* Tham dự Watch Party của AWS Cloud & AI Day Hanoi và Fireside Chat với Dr. Werner Vogels.

### Khó khăn và cách giải quyết

* Module 6 có nhiều cặp dịch vụ dễ nhầm (instance store với EBS, S3 Lifecycle với Intelligent-Tiering, EBS snapshot với Data Lifecycle Manager). Gom chúng vào một bảng "so sánh dễ nhầm" trong note để ôn nhanh.
* Hiểu sai "11 nines" của S3 là độ sẵn sàng. Thực ra đó là **durability** (khả năng object không bị mất trong một năm), còn availability là chỉ số khác.
