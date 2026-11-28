---
title: "Worklog tuần 10"
date: 2026-11-03
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Mở tự đăng ký tài khoản trên web cho người chấm (Amazon Cognito và giao diện web).
* Viết Chương 4 (kiến trúc, triển khai, vận hành) của báo cáo nhóm.
* Review các PR trước khi release và deploy bản `v1.0.0` từ nhánh `production`.

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **Màn đăng ký trên web và Chương 4**<br>+ Họp team project: Chốt kết quả đánh giá và mở tài khoản cho người chấm<br>+ Nhận phần việc mở tự đăng ký; PR web thêm cờ build bật màn đăng ký của Cognito (mặc định tắt), kèm test; merge trong ngày<br>+ So SHA-256 các file trong image ingest đang chạy trên ECR với commit dùng cho tập test, đọc layer qua API của ECR nên không cần Docker (#88)<br>+ Viết bản nháp Chương 4 báo cáo nhóm và slide sơ đồ kiến trúc | 16/11/2026 | 16/11/2026 | [PR #132](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/132)<br>[PR #134](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/134)<br>[Cognito: đăng ký người dùng](https://docs.aws.amazon.com/cognito/latest/developerguide/signing-up-users-in-your-app.html) |
| 3 | **Sửa review Chương 4, thử đóng gói Lambda**<br>+ Sửa Chương 4 và slide theo góp ý review của nhóm, merge PR #134<br>+ Nhận quy trình release của nhóm: code vào `developer`, bản nộp đi qua PR release lên `production` và gắn tag<br>+ Thử đóng gói cùng một hàm Lambda dạng zip và dạng container image để so sánh | 17/11/2026 | 17/11/2026 | [PR #134](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/134)<br>[Lambda deployment packages](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-package.html) |
| 4 | **Review tài liệu**<br>+ Review PR #139 (sửa cách gọi trong tài liệu báo cáo cuối kỳ) và PR #140 (README mới), đối chiếu số liệu với code | 18/11/2026 | 18/11/2026 | [PR #139](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/139)<br>[PR #140](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/140) |
| 5 | **Review PR CDK `CpawsAuth`**<br>+ Review PR #141 bật tự đăng ký trên user pool: chạy test hạ tầng, so template synth trước và sau thay đổi<br>+ Chạy `cdk diff` với AWS thật: chỉ 3 thuộc tính của user pool đổi, không có Replacement<br>+ Đối chiếu tài liệu CloudFormation: cả 3 thuộc tính đều cập nhật tại chỗ; approve, PR được merge | 19/11/2026 | 19/11/2026 | [PR #141](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/141)<br>[AWS::Cognito::UserPool](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-cognito-userpool.html)<br>[cdk diff](https://docs.aws.amazon.com/cdk/v2/guide/ref-cli-cmd-diff.html) |
| 6 | **Review bộ tin tuần, thử nghiệm `cdk destroy`**<br>+ Review PR #142 (bộ tin tuần mới cho chatbot): chạy test, so template synth, chỉ gói code của Lambda chat thay đổi<br>+ Thử nghiệm `cdk destroy` trong AWS CloudShell trên tài khoản cá nhân, xem bucket và log group nào còn sót; dọn sạch tài khoản sau khi thử | 20/11/2026 | 20/11/2026 | [PR #142](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/142)<br>[AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html) |
| 7 | **Review giao diện mới**<br>+ Review PR #143 phần API và CDK: tham số lấy lịch sử giá 2 năm, quyền IAM đọc file lịch sử giá trên S3, script xuất lịch sử giá; approve<br>+ Lên thứ tự deploy sau khi nhóm release | 21/11/2026 | 21/11/2026 | [PR #143](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/143) |
| CN | **Deploy `v1.0.0` từ nhánh `production`**<br>+ `cdk diff` cả 5 stack: chỉ `CpawsAuth` và `CpawsApi` thay đổi, đúng như đã review<br>+ Deploy `CpawsAuth` (mở tự đăng ký) rồi `CpawsApi`; xuất lịch sử giá 2 năm của 4 tài sản lên S3<br>+ Build web từ `production`, chạy test, upload lên AWS Amplify<br>+ Kiểm sau deploy: trang giới thiệu không gọi API, các trang cần đăng nhập chuyển về trang đăng nhập, giao diện sáng/tối và trên điện thoại | 22/11/2026 | 22/11/2026 | [cdk deploy](https://docs.aws.amazon.com/cdk/v2/guide/ref-cli-cmd-deploy.html)<br>[Amplify: deploy thủ công](https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html) |

### Kết quả đạt được tuần 10

* Web có màn đăng ký và nhập mã xác minh email. User pool mở tự đăng ký mà không bị tạo lại, các tài khoản cũ vẫn giữ nguyên.
* Chương 4 của báo cáo nhóm và slide sơ đồ kiến trúc được merge.
* Bản `v1.0.0` chạy trên AWS, đúng code của nhánh `production`; web có thêm trang lịch sử giá 2 năm.

### Khó khăn và cách giải quyết

* Sợ thay đổi cấu hình Cognito làm CloudFormation tạo lại user pool. Khi đó toàn bộ tài khoản bị mất và web phải build lại với Pool ID mới. Nhóm thống nhất chỉ đổi các thuộc tính sửa được tại chỗ. Trước khi approve, mình kiểm `cdk diff` không có Replacement và đọc tài liệu CloudFormation của từng thuộc tính.
* Cờ bật màn đăng ký trên web không chặn được ai: client ID nằm công khai trong bundle, nên khi user pool đã mở thì ai cũng gọi được API đăng ký. Vì vậy việc mở hoặc đóng tự đăng ký phải làm ở stack `CpawsAuth` trước, cờ web chỉ để ẩn hoặc hiện giao diện.
* Khi so hash image ingest, 8 file bị lệch dù nội dung giống nhau. Nguyên nhân là thư mục làm việc trên Windows vẫn dùng xuống dòng CRLF, dù repo quy định LF. So lại sau khi đổi CRLF thành LF thì khớp hết. Mình ghi lại để lần build image sau chuẩn hóa thư mục làm việc trước.
* `cdk diff` báo không xác định được tài khoản AWS. Nguyên nhân là phiên `aws login` đã hết hạn; đăng nhập lại rồi chạy lại là được.
