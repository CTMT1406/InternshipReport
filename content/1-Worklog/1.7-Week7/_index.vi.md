---
title: "Worklog tuần 7"
date: 2026-11-03
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Theo dõi những lượt dự báo tự động đầu tiên và xử lý lỗi phát sinh.
* Thêm bảng DynamoDB cho nhãn tin tức và cảnh báo khi dữ liệu giá bị cũ.
* Viết hạ tầng cho API chatbot `POST /chat` (Lambda gọi Amazon Bedrock).

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **Review PR và spec dashboard**<br>+ Họp team: đánh giá các tiêu chí well architected và sửa đổi kiến trúc dự án<br>+ Review các PR #36–#41 của nhóm<br>+ Viết đặc tả trang dashboard trên web<br>**Sự kiện: Smart Plushies for Children (chiều)**<br>+ Tình nguyện cùng Amazon và Operation Smile Vietnam tại văn phòng TP. HCM | 26/10/2026 | 26/10/2026 | [Danh sách PR](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pulls?q=is%3Apr) |
| 3 | **Bảng nhãn tin và cảnh báo dữ liệu cũ**<br>+ Bảng DynamoDB `NewsLabels` trong stack `CpawsServing`, quyền IAM tách theo từng statement<br>+ Ingest ghi log `INGEST_STALE` khi phiên giá mới nhất cũ hơn lịch giao dịch | 27/10/2026 | 27/10/2026 | [PR #43](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/43)<br>[PR #44](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/44)<br>[FCJ Lab 000060](https://000060.awsfcaj.com/) |
| 4 | **Lượt dự báo tự động đầu tiên**<br>+ Kiểm lượt chạy tối 27/10: Scheduler → ingest → predict ghi 4 tài sản vào DynamoDB<br>+ Build image ingest mới, đổi tag mặc định trong CDK<br>+ Merge PR #43, #44, #50 và deploy `CpawsServing`<br>+ Review RFC đánh giá độ chính xác theo cửa sổ trượt (#45) | 28/10/2026 | 28/10/2026 | [PR #50](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/50)<br>[PR #45](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/45)<br>[FCJ Lab 000008](https://000008.awsfcaj.com/) |
| 5 | **Review và theo dõi vận hành**<br>+ Làm cùng nhóm: Hoàn thiện toàn bộ proposal CPAWS<br>+ Review các PR #48, #51–#57<br>+ Kiểm trường `created_at` của bản ghi dự báo<br>+ Theo dõi lỗi init timeout của Lambda ingest | 29/10/2026 | 29/10/2026 | [PR #48](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/48)<br>[PR #53](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/53) |
| 6–7 | **Hạ tầng `POST /chat` và image predict mới**<br>+ PR CDK cho `/chat`: Lambda chat, bảng đếm lượt dùng (TTL), alarm<br>+ Build và deploy image predict của PR #48, xác nhận lượt ghi thật; đổi tag image mặc định (PR #68)<br>+ Review hợp đồng dữ liệu đánh giá (#65) | 30/10/2026 | 31/10/2026 | [PR #63](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/63)<br>[PR #68](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/68)<br>[FCJ Lab 000066](https://000066.awsfcaj.com/) |

### Kết quả đạt được tuần 7

* Hệ thống tự chạy dự báo mỗi tối cho 4 tài sản (vàng, bạc, Brent, WTI) mà không cần thao tác tay.
* Có bảng nhãn tin tức cho chatbot và cảnh báo khi dữ liệu giá bị cũ.
* Hoàn thành PR hạ tầng cho API chatbot, sẵn sàng deploy đầu tuần sau.

### Khó khăn và cách giải quyết

* Lambda ingest thỉnh thoảng bị init timeout ở lần chạy lạnh (quá 10 giây khi import thư viện từ image lớn). Lambda tự init lại nên lượt chạy vẫn xong; nhóm giữ cấu hình 1024 MB / 300 giây và tiếp tục theo dõi.
* Có nhiều PR mở cùng lúc, dễ review nhầm bản cũ. Luôn kiểm commit mới nhất của PR và chạy test trên bản đó trước khi góp ý.
