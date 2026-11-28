---
title: "Worklog tuần 9"
date: 2026-11-03
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Deploy API đọc độ chính xác `/accuracy` và job đánh giá `rolling_8w`, rồi bật lịch chạy hằng ngày.
* Hiện khối "Độ tin cậy" trên web.

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **Review API accuracy**<br>+ Họp team project: Xây dựng mốc so sánh và đánh giá mô hình<br>+ Review PR #87 (bảng accuracy và Lambda đọc) phần CDK, hạ tầng, API<br>+ Review PR #104 (log kiểm link trích dẫn của chatbot)<br>+ Ghép `developer` mới vào nhánh #89 | 09/11/2026 | 09/11/2026 | [PR #87](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/87)<br>[PR #104](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/104) |
| 3 | **Deploy `/accuracy`**<br>+ Deploy `CpawsServing` (bảng accuracy) rồi `CpawsApi` (route `/accuracy/{asset}` có Cognito)<br>+ Xử lý việc PR #89 bị merge trước khi review IAM xong | 10/11/2026 | 10/11/2026 | [PR #87](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/87)<br>[PR #89](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/89) |
| 4 | **Deploy job accuracy**<br>+ Sửa theo review IAM của PR #89, deploy `CpawsData` (job, lịch tắt) và `CpawsOps` (alarm)<br>+ Chạy thử `dry_run` cho 4 tài sản<br>+ Review PR #117 (quy đổi ra số tiền), mở PR #118 bật lịch | 11/11/2026 | 11/11/2026 | [PR #117](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/117)<br>[PR #118](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/118)<br>[FCJ Lab 000022](https://000022.awsfcaj.com/) |
| 5 | **Bật lịch job accuracy**<br>+ Họp team project: Chốt mô hình chạy production và viết code Lambda predict<br>+ Merge PR #118, deploy `CpawsData`: lịch chạy chuyển sang ENABLED<br>+ Theo dõi lượt chạy thật đầu tiên: 4 tài sản hoàn thành, các alarm ở trạng thái OK | 12/11/2026 | 12/11/2026 | [PR #118](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/118)<br>[FCJ Lab 000008](https://000008.awsfcaj.com/) |
| 6 | **Bật khối độ tin cậy trên web**<br>+ Build web với cờ accuracy bật, đưa lên Amplify; kiểm `/accuracy` trả 200 cho 4 tài sản, không lỗi CORS<br>+ Deploy `CpawsApi` với bộ tin tức mới, smoke test<br>+ Cập nhật sơ đồ hiện trạng (#125) và chương vận hành (#124, #126)<br>+ Nhận phần slide bảo vệ | 13/11/2026 | 13/11/2026 | [PR #124](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/124)<br>[PR #125](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/125)<br>[PR #126](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/126) |
| 7 | **Sự kiện: FCAJ x FPTU – Cloud Mastery 1**<br>+ Phiên "From Prototype to Production": bốn trụ cột bảo mật, mở rộng, tin cậy, chi phí cho AI doanh nghiệp<br>+ Case study Cox Automotive, Mobileye, Duolingo và các thành phần của Amazon Bedrock AgentCore (Runtime, Identity, Gateway, Memory, Observability) | 14/11/2026 | 14/11/2026 | [Sự kiện 5](../../4-eventparticipated/4.5-event5/) |
| CN | **Đăng blog**<br>+ Đăng bài "Mỗi tối chạy một việc rồi xử lý tiếp: Có cần một server chạy 24/7 hay Step Functions không?" lên AWS Study Group (Blog 5 trong mục Blogs) | 15/11/2026 | 15/11/2026 | [Blog 5](../../3-blogsposted/3.5-blog5/) |

### Kết quả đạt được tuần 9

* Job đánh giá độ chính xác chạy theo lịch mỗi tối, kết quả đọc được qua `/accuracy`.
* Web hiện khối "Độ tin cậy" (đang thu thập đủ số phiên) và khối quy đổi ra số tiền.
* Đăng bài blog đầu tiên lên AWS Study Group, về EventBridge Scheduler, Lambda và Lambda Destinations.

### Khó khăn và cách giải quyết

* PR #89 (có thay đổi IAM) bị merge nhầm trước khi người phụ trách IAM review xong. Nhóm đóng PR revert, giữ code và hoàn tất review IAM trên PR đã merge; chỉ deploy job sau khi review đạt. Từ 11/11 nhóm áp dụng thêm quy tắc: PR có thay đổi IAM phải được review trong 24 giờ.
* Gọi Lambda bằng AWS CLI trong PowerShell 5.1 bị mất dấu ngoặc kép trong JSON. Cách xử lý: ghi payload ra file rồi truyền bằng `fileb://`.
