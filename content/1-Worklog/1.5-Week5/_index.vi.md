---
title: "Worklog tuần 5"
date: 2026-11-03
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

* Tuần 1 trong 7 tuần xây dựng CPAWS (12/10–29/11).
* Viết và deploy stack CDK đầu tiên: Amazon S3 làm data lake và Amazon ECR chứa container image.
* Đưa Lambda thu thập giá (ingest) chạy từ container image lên AWS.

### Các công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------ |
| 2 | **Mở đầu tuần xây dựng**<br>+ Theo dõi PR đầu tiên (pipeline ingest) và PR CI của nhóm được merge<br>+ Học cách đọc và review một pull request | 12/10/2026 | 12/10/2026 | [PR #1](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/1)<br>[PR #3](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/3) |
| 3–4 | **Chuẩn bị stack hạ tầng đầu tiên**<br>+ Họp team project: Tiến hành viết proposal, xác định problem statement, các main flow của web app<br>+ Đọc quy tắc chi phí và kiến trúc tham chiếu của nhóm (region `ap-southeast-1`, tag, không NAT Gateway)<br>+ Thiết kế stack `CpawsData`: bucket S3 và repo ECR | 13/10/2026 | 14/10/2026 | [FCJ Lab 000038](https://000038.awsfcaj.com/)<br>[AWS CDK Developer Guide](https://docs.aws.amazon.com/cdk/v2/guide/home.html) |
| 5 | **Stack `CpawsData` (S3 + ECR)**<br>+ `cdk init`, viết stack bằng Python, `cdk synth` rồi `cdk diff`<br>+ Đăng nhập bằng IAM user do nhóm cấp, deploy thành công<br>+ Bucket: versioning, chặn truy cập không qua HTTPS; ECR: lifecycle giữ 5 image<br>+ Mở PR #5, sửa lỗi CI (`ruff` EXE001)<br>+ Cài Docker Desktop, build và push image ingest lên ECR | 15/10/2026 | 15/10/2026 | [PR #5](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/5)<br>[FCJ Lab 000038](https://000038.awsfcaj.com/)<br>[FCJ Lab 000015](https://000015.awsfcaj.com/) |
| 6 | **Lambda ingest từ container image**<br>+ Lambda chạy từ image trong ECR<br>+ IAM role riêng cho Lambda theo nguyên tắc least privilege<br>+ Log group giữ 30 ngày, gắn tag `Project`, `Owner`, `Env` cho tài nguyên | 16/10/2026 | 16/10/2026 | [PR #7](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/7)<br>[FCJ Lab 000022](https://000022.awsfcaj.com/)<br>[FCJ Lab 000044](https://000044.awsfcaj.com/) |
| 7 | **Sửa theo review**<br>+ ECR: `DESTROY` ở môi trường dev, `RETAIN` ở prod<br>+ Dùng image ingest build từ base image đã ghim digest<br>+ Cập nhật tài liệu bàn giao, merge PR #9 | 17/10/2026 | 17/10/2026 | [PR #7](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/7)<br>[PR #9](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/9) |
| CN | **Deploy Lambda ingest**<br>+ Merge PR #7, deploy<br>+ Gọi thử với `dry_run`, rồi chạy thật lần đầu<br>+ Kiểm file chất lượng dữ liệu và dòng `REPORT` trong CloudWatch Logs | 18/10/2026 | 18/10/2026 | [PR #7](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting/pull/7)<br>[FCJ Lab 000008](https://000008.awsfcaj.com/) |

### Kết quả đạt được tuần 5

* Deploy được stack CDK đầu tiên (`CpawsData`) và PR đầu tiên được merge.
* Lambda ingest chạy từ container image trên ECR, ghi dữ liệu giá vào S3, có log trên CloudWatch.
* Nắm quy trình làm việc với hạ tầng: `synth` → `diff` → `deploy`, rồi `diff` lại để chắc không còn thay đổi.

### Khó khăn và cách giải quyết

* `cdk synth` báo `ModuleNotFoundError` vì file stack đặt sai thư mục. Chuyển file vào đúng `infra/stacks/` thì chạy được.
* Dự án dùng hai virtual environment cùng tên `.venv` (một cho code, một cho CDK). Bật nhầm thì `cdk` báo thiếu `aws_cdk`, còn `ruff` thì báo không tìm thấy lệnh. Từ đó luôn `deactivate` trước khi bật venv khác.
* `docker login` vào ECR trên Windows báo lỗi lưu credential (token ECR quá dài so với chỗ lưu mặc định). Dùng một file cấu hình Docker tạm, chỉ có hiệu lực trong cửa sổ PowerShell đang mở, nên không ảnh hưởng cấu hình gốc.
* Lần chạy lạnh đầu tiên của Lambda ingest bị timeout ở giai đoạn init (giới hạn 10 giây, image nặng do có pandas). Lambda tự init lại nên lượt chạy vẫn thành công; ghi lại để theo dõi ở các lượt sau.
