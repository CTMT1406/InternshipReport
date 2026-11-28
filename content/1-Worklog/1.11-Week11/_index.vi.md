---
title: "Worklog tuần 11"
date: 2026-11-03
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Release production cùng nhóm: kiểm bản `v1.0.0` sau deploy và deploy bản sửa lỗi `v1.0.1`.
* Ghi các lần deploy vào Chương 4 báo cáo nhóm.
* Giám sát tài khoản tự đăng ký mỗi ngày và làm báo cáo chi phí AWS cho nhóm.

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **Release production và deploy `v1.0.1`**<br>+ Làm cùng nhóm: Release production, hoàn thiện hồ sơ nộp và quay video demo<br>+ Kiểm `v1.0.0` sau deploy: log Lambda API không có lỗi, đăng ký thử một tài khoản mới (nhận mã qua email, đăng nhập, đăng xuất)<br>+ PR #147 ghi lần deploy `v1.0.0` vào Chương 4 và tài liệu vận hành, merge<br>+ Merge PR release #149; tag `v1.0.1` đang trỏ nhầm về commit của bản cũ nên gắn lại đúng commit trước khi deploy<br>+ `cdk diff` cả 5 stack (chỉ đổi code Lambda chat), deploy `CpawsApi`, build web và upload lên Amplify | 23/11/2026 | 23/11/2026 | [PR #147](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/147)<br>[PR #149](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/149)<br>[Git tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging) |
| 3 | **Script giám sát tự đăng ký**<br>+ Viết script PowerShell chỉ đọc: lấy sự kiện `SignUp` từ AWS CloudTrail, danh sách user trong Cognito và số lượt chatbot trong ngày<br>+ Lượt kiểm đầu tiên: chỉ có tài khoản của nhóm, chưa chạm ngưỡng; báo nhóm<br>+ Review bản sửa ADR-0014 về quy tắc giữ tự đăng ký mở có thời hạn (PR #148)<br>+ Chuẩn bị phần cập nhật Chương 4 cho `v1.0.1` | 24/11/2026 | 24/11/2026 | [CloudTrail: xem sự kiện bằng CLI](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events-cli.html)<br>[PR #148](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/148) |
| 4 | **Báo cáo chi phí và script giám sát bản 2**<br>+ Làm báo cáo chi phí AWS từ tháng 10 bằng Cost Explorer, chia theo dịch vụ và so với ngưỡng AWS Budgets; gửi nhóm<br>+ Phát hiện một khoản phí backup RDS ở region ngoài dự án, còn sót từ lúc mới tạo tài khoản; báo nhóm để xóa<br>+ Sửa script theo ADR-0014 bản cuối: kiểm mỗi ngày lúc 21:00, chỉ đếm tài khoản đã xác minh email, ghi sổ các tài khoản đã xét<br>+ Nhận ca giám sát 21:00 và chạy lượt đầu tiên | 25/11/2026 | 25/11/2026 | [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)<br>[AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| 5 | **Chương 4 cho `v1.0.1`**<br>+ PR #153 ghi lần deploy `v1.0.1` vào Chương 4 và tài liệu vận hành, merge | 26/11/2026 | 26/11/2026 | [PR #153](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/153) |

### Kết quả đạt được tuần 11

* Bản `v1.0.1` (sửa lỗi web và chatbot) chạy trên AWS, deploy từ đúng commit của nhánh `production`.
* Chương 4 của báo cáo nhóm ghi đủ hai lần deploy `v1.0.0` và `v1.0.1`.
* Nhóm có báo cáo chi phí theo dịch vụ, và khoản phí RDS còn sót đã được xóa.
* Tài khoản tự đăng ký được kiểm bằng script chỉ đọc, chưa lượt nào chạm ngưỡng phải đóng đăng ký.

### Khó khăn và cách giải quyết

* Tag `v1.0.1` trỏ về commit của bản cũ. Nếu deploy theo tên tag thì vẫn chạy code cũ. Mình kiểm commit thật của nhánh `production` trước khi deploy, gắn lại tag cho đúng, và từ đó luôn kiểm commit thay vì tin tên tag.
* AWS CLI trên Windows báo lỗi `charmap` khi output có tiếng Việt được đưa vào biến PowerShell. Cách sửa là dùng `--query` để chỉ lấy các trường không dấu.
* Không xem được chi tiết khoản phí RDS, vì policy của nhóm chặn mọi region ngoài dự án (đúng như thiết kế). Mình nhờ thành viên phụ trách bảo mật kiểm và xóa.
* Lần chạy thử đầu tiên, file danh sách người được mời bị rỗng, nên tài khoản của nhóm bị xếp là "chưa nhận ra". Lần đó chạy ở chế độ không ghi sổ nên không ảnh hưởng. Từ đó mình kiểm số dòng của file trước khi chạy thật.
