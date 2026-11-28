---
title: "Sự kiện 3: Fireside Chat với Dr. Werner Vogels"
date: 2026-11-03
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

Buổi trò chuyện cộng đồng với Dr. Werner Vogels, CTO của Amazon, do AWS First Cloud AI Journey và Amazon tổ chức.

### Mục Đích Của Sự Kiện

- Nghe Dr. Werner Vogels chia sẻ kinh nghiệm xây dựng và vận hành hệ thống ở quy mô toàn cầu.
- Trao đổi về tương lai của cloud, AI và nghề kỹ sư phần mềm khi AI viết code ngày càng nhiều.
- Hỏi đáp trực tiếp và kết nối với sinh viên, kỹ sư trong cộng đồng.

### Danh Sách Diễn Giả

- **Dr. Werner Vogels** – Vice President & Chief Technology Officer, Amazon

### Nội Dung Nổi Bật

#### Từ một sự cố tới DynamoDB

- Vào ngày mua sắm cao điểm, cụm cơ sở dữ liệu quan hệ của Amazon bị quá tải, dữ liệu khách hàng ngừng hoạt động cả ngày.
- Khi phân tích lại, nhóm thấy khoảng 70% truy vấn chỉ là dạng key-value (ví dụ lấy giỏ hàng theo ID), 20% chỉ dùng một bảng, và chỉ 10% thật sự cần database quan hệ.
- Từ đó Amazon tự xây kho key-value phân tán, nền tảng của Dynamo và DynamoDB.

#### Bốn thói quen vận hành

- Đo độ trễ ở mức P99.9, không dừng ở trung vị, vì trung vị bỏ qua trải nghiệm của một nửa người dùng.
- Thiết kế theo nguyên tắc "everything fails all the time": hệ thống vẫn chạy khi mất một hai data center.
- Tổ chức GameDay: chủ động ngắt data center thật để kiểm tra chuyển đổi dự phòng tự động.
- Mô hình trả theo mức dùng: khách hàng không bị ràng buộc hợp đồng dài, nên nhà cung cấp phải phục vụ tốt mỗi ngày.

#### "Renaissance Developer"

- Kỹ sư sẽ không bị AI thay thế nếu chịu thay đổi, với 5 phẩm chất: tò mò và học liên tục, tư duy hệ thống, tinh thần làm chủ (ownership), kiến thức hình chữ T, và kỹ năng giao tiếp.
- Ví dụ cho giao tiếp: giải thích được cho phía kinh doanh vì sao 99,99% uptime tốn hơn nhiều so với 99%.

#### AI là chất xúc tác, con người vẫn là cốt lõi

- AI rút ngắn thời gian làm prototype từ vài tuần xuống vài giờ.
- Nhưng ông ví AI như một trình biên dịch ngôn ngữ tự nhiên chưa chính xác: code sinh ra vẫn cần người kiểm tra về bảo mật, trường hợp biên và hiệu năng.

### Những Gì Học Được

#### Chọn database theo cách dữ liệu được truy vấn

- Chọn database theo cách dữ liệu thật sự được truy vấn, không chọn theo thói quen. Phần lớn truy vấn đơn giản thì kho key-value như DynamoDB vừa rẻ vừa dễ mở rộng hơn database quan hệ.

#### Giám sát bằng percentile cao

- Chỉ số trung bình hay trung vị có thể che đi những người dùng đang gặp trải nghiệm tệ nhất. Khi giám sát hệ thống nên nhìn cả percentile cao.

#### Thiết kế để chịu lỗi

- Độ tin cậy không đến từ việc mong hệ thống không hỏng, mà từ việc thiết kế để chịu được lỗi và thường xuyên tập dượt tình huống lỗi.

#### Trách nhiệm với code do AI viết

- AI giúp viết code nhanh hơn, nhưng người kỹ sư vẫn chịu trách nhiệm về code đó. Kỹ năng hiểu hệ thống, đọc lại và kiểm tra code càng quan trọng hơn.

### Một số hình ảnh khi tham gia sự kiện

![Ảnh chụp cùng nhóm tại sự kiện Fireside Chat](/images/4-EventParticipated/4.3-Event3/checkin.jpg)

*Hình 1: Chụp cùng nhóm tại sự kiện, tầng 26 Bitexco Financial Tower, 02/10/2026.* 

![Poster sự kiện Fireside Chat with Dr. Werner](/images/4-EventParticipated/4.3-Event3/poster.png)

*Hình 2: Poster sự kiện Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam.*

> Tổng thể, buổi chia sẻ giúp mình nhìn việc thiết kế hệ thống qua kinh nghiệm thực tế của Amazon: chọn công cụ theo bài toán, đo đúng chỉ số, chuẩn bị cho lỗi, và vẫn giữ trách nhiệm của người kỹ sư khi dùng AI.
