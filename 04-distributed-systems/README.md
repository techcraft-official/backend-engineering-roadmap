# 04 — Distributed Systems & Messaging

> Mục tiêu: Thiết kế hệ thống chịu được mạng chập chờn, message gửi trùng và lỗi từng phần mà không rơi vào độ phức tạp phân tán quá sớm.

## 1. Modular Monolith vs Microservices

- Bắt đầu bằng **Modular Monolith** với ranh giới domain rõ ràng, schema tách kỷ luật và giao tiếp qua interface nội bộ.
- Chỉ cân nhắc tách Microservices khi thực sự có ít nhất một lực đẩy rõ rệt: cô lập tải/tài nguyên khác biệt hẳn (ví dụ GPU worker), yêu cầu tuân thủ bảo mật tách rời, hoặc đội ngũ đủ lớn cần triển khai độc lập.
- Nếu ranh giới domain chưa ổn định, tách service sớm chỉ tạo ra **Distributed Monolith**.

## 2. Sync API vs Async Queue · Kafka vs RabbitMQ/SQS

- **Sync (HTTP/gRPC):** khi user cần kết quả ngay (đăng nhập, kiểm tra tồn kho, tính báo giá).
- **Async Queue (`202 Accepted`):** cho tác vụ chậm, phụ trợ hoặc tải giật cục (gửi email, xuất PDF, xử lý webhook).
- **RabbitMQ / SQS:** gọn cho task queue, ack từng job riêng, retry/DLQ linh hoạt.
- **Kafka:** phù hợp khi cần event log bền vững, thông lượng rất lớn và nhiều consumer độc lập cần đọc lại (replay) lịch sử.

## 3. Dual Write & Transactional Outbox Pattern

- Lưu đơn hàng vào DB rồi gọi `kafka.publish()` trực tiếp ngoài transaction → nếu mạng rớt ở giữa, **DB có đơn nhưng Queue không có sự kiện** (hoặc ngược lại).
- **Transactional Outbox:** ghi bản ghi nghiệp vụ và bản ghi sự kiện vào bảng `outbox` trong **cùng 1 DB Transaction**; một relay/CDC worker đọc bảng `outbox` và đẩy sang broker với cơ chế retry **at-least-once**.
- Vì có thể gửi lặp, **Consumer bắt buộc phải Idempotent**.

## 4. Idempotency Key (chống double-charge / webhook trùng)

- Mọi API tạo thanh toán hoặc nhận webhook phải chấp nhận **callback gửi lặp** là chuyện bình thường.
- Không chặn trùng chỉ bằng RAM cục bộ (`Map`) hay chỉ bằng kiểm tra `if (paid)` không khóa.
- Chốt an toàn ở tầng lưu trữ bằng **UNIQUE constraint** trên `(provider, event_id)` hoặc `idempotency_key` kết hợp state machine chuyển trạng thái nguyên tử (`atomic conditional update`).

## 5. Retry Storm & Exponential Backoff + Full Jitter

- Khi dịch vụ downstream vừa chớm quá tải, nếu mọi client đều retry ngay `3` lần cùng lúc, tải lập tức nhân `4×` và biến chậm nhẹ thành sập toàn diện.
- **Quy tắc an toàn:** `Exponential Backoff + Full Jitter`, giới hạn **Retry Budget**, đặt deadline tổng và **chỉ retry lỗi tạm thời** (`503`, network timeout) trên thao tác đã có Idempotency.

## 6. Dead-Letter Queue (DLQ) & Poison Pill

- Một bản tin lỗi định dạng mà consumer cứ NACK đẩy lại đầu hàng đợi sẽ chặn cứng toàn bộ partition.
- Tách rạch ròi **Transient Error** (retry có giới hạn) và **Permanent Error** (chuyển thẳng sang **DLQ**).
- Mỗi bản tin trong DLQ phải lưu kèm mã lỗi, stack trace, phiên bản consumer, gắn cảnh báo vận hành và có công cụ **Replay Idempotent** sau khi sửa bug.

## 7. Rate Limiting: Fixed Window vs Token Bucket vs Sliding Window

- **Fixed Window** dễ bị burst gấp `2×` ở biên phút (giây `0:59` nhận `100` req + giây `1:01` nhận `100` req).
- Chọn **Token Bucket** khi muốn cho phép burst ngắn có kiểm soát; chọn **Sliding Window** trên Redis khi cần giữ giới hạn biên chặt chẽ hơn.

---

> **Thử trên TechCraft Hub** · [Đo độ dài hàng đợi](https://techcraft-official.github.io/playgrounds/queue/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=backend_04) · **EN** [Model queue growth](https://techcraft-official.github.io/playgrounds/queue/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=backend_04)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Mục này điểm lại các khái niệm nền của hệ thống phân tán; bản trọn bộ đào sâu lỗi một phần, idempotency, hàng đợi bất đồng bộ và thiết kế chịu lỗi Production.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Payment System (Udemy)](https://dub.sh/payment-udemy) · [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
