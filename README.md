# Backend Engineering & Internals Roadmap (Tiếng Việt)

> Lộ trình 5 giai đoạn giúp Software Engineer chuyển từ *"biết viết API chạy được"* sang **hiểu bản chất bên dưới**, **đánh giá đúng trade-off** và **tự tin xử lý hệ thống Production**.

**Ví dụ thực tế** · Một request đi qua proxy và ứng dụng rồi chờ kết nối trước khi chạy SQL. Với 20 kết nối và mỗi request giữ một kết nối 100 ms, trần lý thuyết là 200 request/giây. Nếu nhận 300 request/giây, hàng đợi có thể tăng dù CPU còn rảnh.

**Example** · A request passes through the proxy and application, then waits for a connection before running SQL. With 20 connections held for 100 ms each, the theoretical ceiling is 200 requests/s. At 300 requests/s, the queue can grow even with idle CPU.

[Phân tích sự cố](https://techcraft-official.github.io/cases/connection-pool/vi/?utm_source=github&utm_medium=referral&utm_campaign=production-cases&utm_content=backend-engineering-roadmap) · [Explore the case](https://techcraft-official.github.io/cases/connection-pool/en/?utm_source=github&utm_medium=referral&utm_campaign=production-cases&utm_content=backend-engineering-roadmap)

[Thử mô phỏng](https://techcraft-official.github.io/playgrounds/connection-pool/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=backend-engineering-roadmap) · [Try the simulation](https://techcraft-official.github.io/playgrounds/connection-pool/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=backend-engineering-roadmap)

Triết lý biên tập của **TechCraft**:
- **Truth > Virality** — Không đơn giản hóa sai bản chất.
- **Understanding > Memorization** — Hiểu cơ chế để suy luận, không học vẹt.
- **Decision Making > Definitions** — Biết khi nào chọn A, khi nào chọn B và cái giá đi kèm.
- **Production > Theory** — Luôn bắt đầu từ hành vi thực tế khi có tải và sự cố.

---

> **Một request đi qua những đâu trước khi chạm database?**
> [Đọc ví dụ miễn phí](./01-networking-http/README.md)

**[Backend Interview Scenarios](backend-interview-scenarios/README.md)** · [English](backend-interview-scenarios/README.en.md)
Luyện trả lời trong 90 giây rồi mở tiêu chí tự chấm.

## Mẫu thực hành miễn phí · Free templates

- [Kiểm tra trước khi đưa dịch vụ lên production](./templates/production-readiness.md) · [Production readiness review](./templates/production-readiness.en.md)

## Bản đồ 5 giai đoạn

```mermaid
flowchart LR
  S1["01. Networking & HTTP"] --> S2["02. Database Internals"]
  S2 --> S3["03. Caching & Concurrency"]
  S3 --> S4["04. Distributed Systems"]
  S4 --> S5["05. Observability & Ops"]
```

| Giai đoạn | Chủ đề trọng tâm | Mental Model cốt lõi |
|---|---|---|
| **[01. Networking & HTTP](./01-networking-http/README.md)** | HTTP/1.1 vs HTTP/2, TCP/TLS, Keep-Alive, Reverse Proxy vs CDN, WebSocket vs SSE vs Polling, gRPC (L4 vs L7) | Mỗi hop mạng có độ trễ, timeout và giới hạn kết nối riêng |
| **[02. Database Internals](./02-database-internals/README.md)** | Page/Storage, B-Tree vs GIN vs Expression Index, MVCC & Autovacuum, WAL & Checkpoint, Isolation Levels, Zero-Downtime Migration, Partitioning vs Sharding, Read Replica Lag | Database bảo vệ tính đúng đắn qua Snapshot, Lock và ghi tuần tự WAL |
| **[03. Caching & Concurrency](./03-caching-concurrency/README.md)** | Cache-Aside vs Write-Through, Cache Stampede, Cache Key Isolation, Redis Failover, Pessimistic vs Optimistic Lock, Connection Pool & PgBouncer | Cache giảm tải đọc nhưng đưa thêm bài toán nhất quán và điểm lỗi mới |
| **[04. Distributed Systems](./04-distributed-systems/README.md)** | Modular Monolith vs Microservices, Sync vs Async Queue, Kafka vs RabbitMQ/SQS, Dual Write & Outbox, Idempotency Key, Retry Storm + Jitter, DLQ & Poison Pill, Rate Limiting | Mạng không đáng tin cậy — thiết kế luôn phải tính đến gọi lặp và lỗi một phần |
| **[05. Production Observability](./05-production-observability/README.md)** | Structured Log & PII Redaction, p50/p95/p99, Distributed Tracing, Graceful Shutdown (K8s), Capacity Estimation, Blameless Post-mortem | Không đo được từng chặng thì chỉ đang đoán mò |

---

## Cách học hiệu quả với lộ trình này

1. **Đừng đọc để thuộc khái niệm.** Với mỗi chủ đề, luôn tự trả lời 3 câu hỏi:
   - *Cơ chế này sinh ra để giải quyết vấn đề cụ thể nào?*
   - *Trong điều kiện nào nó phản tác dụng hoặc không cần dùng?*
   - *Khi nó gặp lỗi trên Production, mình xem metric/log nào đầu tiên?*
2. **Đối chiếu trực tiếp với hệ thống đang làm.** Lấy 1 endpoint thật trong dự án để lần theo request từ CDN → Reverse Proxy → App → Connection Pool → DB.
3. **Kết hợp với hệ sinh thái 5 repository anh em của TechCraft:**
   - [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook) — `8` playbook chẩn đoán sự cố Production & mẫu Blameless Post-mortem 1 trang.
   - [`database-internals`](https://github.com/techcraft-official/database-internals) — Cơ chế B+Tree, MVCC, WAL, Isolation Levels, `EXPLAIN` & Zero-Downtime Migration.
   - [`system-design-visualized`](https://github.com/techcraft-official/system-design-visualized) — `8` sơ đồ System Design (Mermaid) kèm phân tích trade-off.
   - [`distributed-systems-patterns`](https://github.com/techcraft-official/distributed-systems-patterns) — `6` pattern chịu lỗi hệ thống phân tán chuẩn Production.
   - [`engineering-cheatsheets`](https://github.com/techcraft-official/engineering-cheatsheets) — `6` cheat sheet tra cứu nhanh hằng ngày.

---

## Tự kiểm chứng · Reproduce the result

Pool · Sau lỗi SQL, trả kết nối trong finally giúp số kết nối rảnh từ 0 lên 1.

Pool · Available connections after an error, 0 → 1.

[Chạy 6 lab bằng Python](https://github.com/techcraft-official/production-incident-handbook/tree/main/production-failure-labs) · [Run the six labs](https://github.com/techcraft-official/production-incident-handbook/blob/main/production-failure-labs/README.en.md)

Trong thư mục `production-failure-labs` · From the lab directory

```sh
python -X utf8 labs.py pool --lang vi
python -X utf8 labs.py pool --lang en
```

Kết quả mô phỏng · Simulated results, not production benchmarks.

## Học tiếp · Further study

Khi API chậm, kiểm tra thời gian chờ kết nối trước khi tăng pool. *Check connection wait time before expanding the pool.*

- [Dev Insider · Backend Internals (VI)](https://www.patreon.com/collection/2114789)
- [Udemy · Backend Engineering (VI)](https://dub.sh/backend-udemy)

<details>
<summary>Khám phá tài liệu khác · More resources</summary>

- [Dev Insider · Đọc miễn phí bài đầu](https://www.patreon.com/posts/155821288?collection=2114789)
- [Dev Insider · Database Internals](https://www.patreon.com/collection/2115129)
- [Dev Insider · Production Database Design](https://www.patreon.com/collection/2489303)
- [Dev Insider · Database Optimization](https://www.patreon.com/collection/2555584)
- [Udemy · Database Internals](https://dub.sh/database-udemy)
- [Udemy · Production Database Design](https://dub.sh/db-design-udemy)
- [Udemy · Payment System · Thiết kế hệ thống thanh toán](https://dub.sh/payment-udemy)

</details>


---

Giấy phép: [MIT](./LICENSE) · Bảo trì bởi **TechCraft** (`Engineering Education Platform`).
