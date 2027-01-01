# Backend Engineering & Internals Roadmap (Tiếng Việt)

> Lộ trình 5 giai đoạn giúp Software Engineer chuyển từ *"biết viết API chạy được"* sang **hiểu bản chất bên dưới**, **đánh giá đúng trade-off** và **tự tin xử lý hệ thống Production**.

**Ví dụ thực tế** · Pool có 20 kết nối, mỗi request giữ một kết nối 100 ms. Trần lý thuyết của pool là 200 request/giây. Nếu nhận 300 request/giây liên tục, hàng đợi sẽ tăng dù CPU còn rảnh.

**Example** · With 20 connections held for 100 ms each, the pool caps throughput at 200 requests/s. At 300 requests/s, the queue grows even with idle CPU.

[Thử mô phỏng](https://techcraft-official.github.io/playgrounds/connection-pool/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=backend-engineering-roadmap) · [Try the simulation](https://techcraft-official.github.io/playgrounds/connection-pool/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=backend-engineering-roadmap)

Triết lý biên tập của **TechCraft**:
- **Truth > Virality** — Không đơn giản hóa sai bản chất.
- **Understanding > Memorization** — Hiểu cơ chế để suy luận, không học vẹt.
- **Decision Making > Definitions** — Biết khi nào chọn A, khi nào chọn B và cái giá đi kèm.
- **Production > Theory** — Luôn bắt đầu từ hành vi thực tế khi có tải và sự cố.

---

> **Một request đi qua những đâu trước khi chạm database?**
> [Đọc ví dụ miễn phí](./01-networking-http/README.md) · [Học tiếp với Backend Internals trên Dev Insider](https://www.patreon.com/collection/2114789)
>
> [Thử trực tiếp · Tính số kết nối tối thiểu](https://techcraft-official.github.io/playgrounds/connection-pool/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons)
>
> [English · Size a connection pool for 100 requests](https://techcraft-official.github.io/playgrounds/connection-pool/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons)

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

## Tài nguyên đào sâu từ TechCraft

> *Roadmap này là bản đồ tổng quan 5 giai đoạn để biết mình cần học gì theo thứ tự. Để đi sâu cơ chế bên dưới, bài tập Production và phân tích trade-off đầy đủ:*

- **TechCraft Dev Insider (Patreon):** [Đọc miễn phí bài đầu](https://www.patreon.com/posts/155821288?collection=2114789) · [Backend Internals](https://www.patreon.com/collection/2114789) · [Database Internals](https://www.patreon.com/collection/2115129) · [Production Database Design](https://www.patreon.com/collection/2489303) · [Database Optimization](https://www.patreon.com/collection/2555584)
- **Khóa học video trên Udemy:** [Backend Engineering chuẩn Production](https://dub.sh/backend-udemy) · [Database Internals](https://dub.sh/database-udemy) · [Production Database Design](https://dub.sh/db-design-udemy) · [Payment System · Thiết kế hệ thống thanh toán](https://dub.sh/payment-udemy)

---

Giấy phép: [MIT](./LICENSE) · Bảo trì bởi **TechCraft** (`Engineering Education Platform`).
