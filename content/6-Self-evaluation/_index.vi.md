---
title: "Tự đánh giá"
date: 2026-11-03
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Mình thực tập tại **Công ty TNHH Amazon Web Services Việt Nam**, chương trình **First Cloud AI Journey (FCAJ)**, từ 14/09/2026 đến 14/12/2026. Bốn tuần đầu mình học nền tảng AWS qua lộ trình FCJ và khóa AWS Cloud Practitioner Essentials. Từ 12/10, mình tham gia dự án nhóm **CPAWS** (dự báo giá vàng, bạc, dầu thô kèm chatbot giải thích) với vai trò **Platform**: viết và deploy hạ tầng bằng AWS CDK, Lambda, web React trên AWS Amplify, review phần hạ tầng trong PR của nhóm, và vận hành bản production. Qua chương trình, mình tiến bộ rõ nhất ở hạ tầng dạng code, cách deploy an toàn (`cdk diff` trước, deploy từng stack), đọc tài liệu AWS để tự kiểm chứng, và làm việc nhóm qua pull request.

| STT | Tiêu chí | Tốt | Khá | Trung bình | Nhận xét |
| --- | -------- | --- | --- | ---------- | -------- |
| 1 | **Kiến thức chuyên môn** | ☐ | ✅ | ☐ | Từ chỗ mới làm quen AWS, mình đã tự viết và deploy được các stack CDK gồm S3, ECR, Lambda container image, EventBridge Scheduler, DynamoDB, API Gateway, Cognito, CloudWatch alarm, và đưa web lên Amplify. Mảng mạng (VPC, subnet, VPN) mình chỉ học qua lab, vì dự án là serverless nên chưa dùng thực tế. |
| 2 | **Khả năng tự học và nghiên cứu** | ✅ | ☐ | ☐ | Học hết khóa Cloud Practitioner Essentials kèm note và quiz cho từng module. Khi làm dự án, mình đối chiếu tài liệu CloudFormation và CDK trước khi kết luận, ví dụ kiểm thuộc tính nào của Cognito user pool được sửa tại chỗ. Mình cũng tự dựng thử nghiệm trên tài khoản cá nhân để viết blog. |
| 3 | **Tính chủ động** | ✅ | ☐ | ☐ | Nhận các việc hạ tầng và deploy, góp ý trước cho những rủi ro mình thấy (thay user pool, cờ web không chặn được ai, giới hạn lượt chatbot). Tự làm báo cáo chi phí cho nhóm và phát hiện một khoản phí còn sót ở region ngoài dự án. |
| 4 | **Kỷ luật và tuân thủ quy định** | ☐ | ✅ | ☐ | Tuân thủ quy trình của nhóm: deploy ngoài các khung giờ hệ thống chạy, có review trước khi merge, không đưa thông tin tài khoản lên repo. Mình chưa lên văn phòng đủ số buổi khuyến nghị và có 2 tối quên chạy giám sát. |
| 5 | **Giao tiếp** | ☐ | ✅ | ☐ | Báo kết quả deploy, kiểm tra và chi phí cho nhóm sau mỗi lần làm; comment review ghi rõ đã kiểm gì và kết quả ra sao. Có lúc tin nhắn của mình còn dài, cần viết gọn hơn để mọi người đọc nhanh. |
| 6 | **Làm việc nhóm** | ✅ | ☐ | ☐ | Review phần hạ tầng, CDK và IAM trong PR của các thành viên, làm theo phân công và mốc thời gian của trưởng nhóm, phối hợp với người phụ trách bảo mật trước khi đổi cấu hình đăng nhập. Dự đủ các buổi họp team. |
| 7 | **Giải quyết vấn đề** | ✅ | ☐ | ☐ | Xử lý được các lỗi gặp khi làm: log group trùng tên khi deploy, CORS giữa web và API, hash file trong image lệch do xuống dòng CRLF/LF, tag release trỏ nhầm commit. Mỗi lần mình tìm nguyên nhân trước, rồi ghi lại cách tránh. |
| 8 | **Đóng góp cho Workshop** | ✅ | ☐ | ☐ | Phần hạ tầng CDK, các hàm Lambda chạy theo lịch, API, Cognito và web trên Amplify trong Workshop của nhóm có phần mình viết và deploy. Mình cũng viết Chương 4 (kiến trúc, triển khai, vận hành) của báo cáo nhóm và deploy hai bản `v1.0.0`, `v1.0.1` từ nhánh `production`. |

### Cần cải thiện

* Học sâu hơn phần mạng trên AWS (VPC, private subnet, VPC endpoint), vì dự án vừa rồi chưa cần tới.
* Viết tin nhắn và báo cáo gọn hơn, đưa kết luận lên đầu.
* Đặt nhắc việc cho các việc lặp lại hằng ngày để không bỏ sót.
