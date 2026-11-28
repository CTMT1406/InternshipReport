---
title: "Worklog tuần 6"
date: 2026-11-03
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Cho Lambda ingest chạy tự động theo lịch và có cảnh báo khi lỗi.
* Dựng khung web React và nối web với API thật (API Gateway, Cognito, DynamoDB).
* Thêm Lambda dự báo (predict) chạy nối tiếp sau ingest.

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **Lên kế hoạch tuần**<br>+ Họp team project: Xác định, nghiên cứu solution architecture cho web app<br>+ Chốt thứ tự: lịch chạy và alarm trước, sau đó ưu tiên web<br>+ Bắt đầu PR lịch chạy ingest | 19/10/2026 | 19/10/2026 | [PR #17](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/17) |
| 3 | **Lịch chạy và cảnh báo**<br>+ Amazon EventBridge Scheduler gọi Lambda ingest mỗi tối thứ Ba đến thứ Bảy<br>+ CloudWatch alarm trên metric `Errors`, gửi email qua Amazon SNS | 20/10/2026 | 20/10/2026 | [PR #17](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/17)<br>[FCJ Lab 000008](https://000008.awsfcaj.com/)<br>[FCJ Lab 000077](https://000077.awsfcaj.com/) |
| 4 | **Khung web và sửa trust policy**<br>+ Khung web Vite + React: dữ liệu mẫu, biểu đồ quạt (fan chart), trang từng tài sản<br>+ Theo góp ý review: giới hạn trust policy của role Scheduler bằng điều kiện `aws:SourceArn`<br>+ Thêm test cho các stack CDK | 21/10/2026 | 21/10/2026 | [PR #17](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/17)<br>[PR #20](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/20)<br>[FCJ Lab 000044](https://000044.awsfcaj.com/) |
| 5 | **API thật cho web**<br>+ Họp team project: Hoàn thiện solution architecture, budget estimation cho web app<br>+ Review PR hạ tầng predict và API của nhóm<br>+ Merge và deploy PR #17<br>+ Deploy API Gateway + Cognito + DynamoDB (PR #27), xử lý lỗi trùng tên log group<br>+ Web gọi API thật; thêm job CI cho web, ghim Node 22 cho bản build Amplify | 22/10/2026 | 22/10/2026 | [PR #27](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/27)<br>[FCJ Lab 000078](https://000078.awsfcaj.com/)<br>[FCJ Lab 000081](https://000081.awsfcaj.com/) |
| 6 | **Hoàn thiện PR web**<br>+ Sửa PR #20 theo review<br>+ Trao đổi với nhóm về user thử trên Cognito và kế hoạch Amplify | 23/10/2026 | 23/10/2026 | [PR #20](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/20)<br>[FCJ Lab 000079](https://000079.awsfcaj.com/) |
| 7 | **Lambda predict**<br>+ Lambda predict chạy từ image, được gọi sau ingest bằng Lambda destinations (`OnSuccess`/`OnFailure`)<br>+ Web: nhãn "Mốc thống kê 252 phiên" cho mô hình baseline | 24/10/2026 | 24/10/2026 | [PR #32](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/32)<br>[PR #33](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/33)<br>[FCJ Lab 000022](https://000022.awsfcaj.com/) |
| CN | **Kiểm luồng ingest → predict**<br>+ Merge PR #32, #33, deploy hạ tầng predict<br>+ Kiểm dữ liệu dự báo được ghi vào DynamoDB<br>+ Bắt đầu review các PR #36–#41 | 25/10/2026 | 25/10/2026 | [PR #32](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/32)<br>[FCJ Lab 000060](https://000060.awsfcaj.com/) |

### Kết quả đạt được tuần 6

* Ingest chạy tự động theo lịch, có alarm gửi email khi Lambda lỗi.
* Web React gọi được API thật sau khi đăng nhập bằng Cognito.
* Có luồng tự động Scheduler → ingest → predict → DynamoDB.

### Khó khăn và cách giải quyết

* Deploy stack API báo lỗi `NAME_CONFLICT` vì log group của Lambda đã tồn tại từ một bản deploy cũ. Nhóm chọn cách để CDK tự đặt tên log group, sau đó `cdk diff` tạo được change set và deploy thành công.
* Khi review PR API, thấy web sẽ bị trình duyệt chặn vì CORS: với Lambda proxy integration, phản hồi `GET` phải tự trả header `Access-Control-Allow-Origin`, cấu hình preflight `OPTIONS` thôi là chưa đủ. Bản deploy ngày 22/10 đã thêm header CORS trong code Lambda và Gateway Response cho lỗi 4xx/5xx.
* Người review đề nghị thắt chặt trust policy của role Scheduler. Thêm điều kiện `aws:SourceArn` bên cạnh `aws:SourceAccount` và viết test để kiểm điều kiện này.
