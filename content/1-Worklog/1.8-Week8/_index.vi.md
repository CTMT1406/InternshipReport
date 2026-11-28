---
title: "Worklog tuần 8"
date: 2026-11-03
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Deploy API chatbot và nối khung chat trên web.
* Chạy mô hình mới ở chế độ shadow song song với mô hình đang dùng; viết hạ tầng cho job đánh giá độ chính xác.
* Đưa web lên AWS Amplify Hosting, vẽ sơ đồ kiến trúc hiện trạng và viết chương vận hành cho báo cáo nhóm.

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **Deploy `/chat` và web 7 thẻ**<br>+ Họp team project: Định hướng cách hiển thị và thiết kế dữ liệu<br>+ Ghi bằng chứng dự báo cũ cho phần đánh giá (#74)<br>+ Merge PR #63, deploy từng stack: `CpawsServing` → `CpawsApi` → `CpawsOps`<br>+ Review PR web #73; làm web 7 thẻ kỳ hạn, tạm ẩn khối độ chính xác bằng cờ cho tới khi route được deploy | 02/11/2026 | 02/11/2026 | [PR #63](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/63)<br>[PR #74](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/74)<br>[PR #78](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/78) |
| 3 | **Shadow model và khung chat**<br>+ PR CDK bật mô hình shadow và cấu hình phiên bản mô hình theo từng tài sản<br>+ Nối `ChatPanel` trên web với `POST /chat`, sửa theo review (request_id, hết lượt sau lỗi 429, ngày trích nguồn) | 03/11/2026 | 03/11/2026 | [PR #79](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/79)<br>[PR #80](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/80) |
| 4 | **Deploy shadow, job accuracy, Amplify**<br>+ Merge #79, #80; deploy mô hình shadow<br>+ PR #89: Lambda job đánh giá `rolling_8w`, lịch chạy để tắt, alarm lỗi<br>+ Deploy web lên Amplify Hosting bằng cách upload thủ công | 04/11/2026 | 04/11/2026 | [PR #89](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/89)<br>[FCJ Lab 000134](https://000134.awsfcaj.com/)<br>[Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html) |
| 5 | **Sơ đồ kiến trúc và CI**<br>+ Họp team project: Xây dựng pipeline thu thập giá theo thiết kế dữ liệu<br>+ Bằng chứng `shadow_release` cho job accuracy<br>+ Vẽ sơ đồ kiến trúc hiện trạng bằng draw.io với AWS Architecture Icons (PR #94)<br>+ CI cài `aws-cdk-lib` để chạy test hạ tầng (PR #95) | 05/11/2026 | 05/11/2026 | [PR #94](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/94)<br>[PR #95](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/95)<br>[AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| 6 | **Chương "Triển khai và vận hành"**<br>+ Viết chương cho báo cáo cuối của nhóm: 5 stack, luồng chạy, rollback, alarm, Amplify<br>+ Sửa theo góp ý review | 06/11/2026 | 06/11/2026 | [PR #96](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/96) |
| 7 | **CORS cho Amplify**<br>+ Deploy `CpawsApi` với origin là domain Amplify<br>+ Build lại web và đưa lên Amplify 2 lần; web hiện nguồn dữ liệu giá (PR #101)<br>+ Ghi lại lần deploy vào chương vận hành (PR #99) | 07/11/2026 | 07/11/2026 | [PR #99](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/99)<br>[PR #101](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/101)<br>[FCJ Lab 000134](https://000134.awsfcaj.com/) |
| CN | **Chuẩn bị chạy thử nội bộ**<br>+ Đưa bản web mới lên Amplify<br>+ Cập nhật chương vận hành (PR #103), làm rõ sơ đồ (#94) | 08/11/2026 | 08/11/2026 | [PR #103](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/103) |

### Kết quả đạt được tuần 8

* Chatbot chạy được trên web qua `POST /chat`.
* Mô hình mới chạy shadow mỗi tối song song với mô hình baseline, không ảnh hưởng dữ liệu người dùng thấy.
* Web có địa chỉ chạy trên Amplify Hosting; nhóm có sơ đồ kiến trúc hiện trạng và chương vận hành cho báo cáo.

### Khó khăn và cách giải quyết

* Route `/accuracy` chưa được deploy nên API Gateway trả 403 cho cả preflight `OPTIONS`, trình duyệt báo lỗi CORS. Thêm cờ build để tạm ẩn khối độ chính xác cho tới khi route có trên AWS.
* API chỉ cho một origin. Sau khi chuyển sang domain Amplify thì web chạy localhost với API thật bị chặn CORS. Nhóm chốt demo trên Amplify, còn chạy local thì dùng dữ liệu mẫu.
* Nối Amplify với GitHub cần owner của organization duyệt GitHub App. Để kịp lịch, nhóm deploy thủ công trước và để việc nối GitHub về sau.
* CDK không biết `CpawsApi` phụ thuộc bảng mới trong `CpawsServing` (ARN dựng theo tên). Deploy từng stack theo đúng thứ tự thay vì deploy cùng lúc.
