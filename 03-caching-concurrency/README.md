# 03 — Caching & Concurrency

> Mục tiêu: Dùng cache và khóa đúng chỗ để tăng thông lượng mà không làm rò rỉ dữ liệu, sập dây chuyền hay trừ tiền sai.

## 1. Cache-Aside vs Write-Through

- **Cache-Aside (Lazy Load):** App đọc cache → miss mới đọc DB rồi ghi ngược vào cache. Phổ biến và linh hoạt nhất, nhưng phải tính tới invalidation race condition và cold cache.
- **Write-Through:** App ghi đồng thời qua tầng cache và DB. Dữ liệu đọc luôn mới hơn nhưng kéo độ trễ ghi lên và tốn cache cho dữ liệu hiếm khi đọc.
- **Lưu ý bối cảnh:** không có mô hình đúng cho mọi trường hợp; chọn dựa trên tỷ lệ đọc/ghi và mức độ chấp nhận dữ liệu trễ (staleness).

## 2. Cache Stampede & Redis Failover

- **Cache Stampede (Thundering Herd):** 1 hot key hết hạn đúng giờ cao điểm → hàng nghìn request cùng cache miss và đập thẳng vào DB.
  - **Giải pháp:** Single-Flight / Mutex Lock cho 1 request tái tạo cache, **TTL Jitter** tránh hết hạn đồng loạt, hoặc làm mới nền trước hạn.
- **Bẫy fallback thẳng xuống DB khi Redis chết:** đoạn `try { redis.get() } catch { return db.query() }` không giới hạn tải sẽ đẩy 100% traffic xuống DB gấp hàng chục lần, đồng thời timeout Redis `5–10s` làm treo sạch thread pool.
  - **Giải pháp:** timeout ngắn (`100–300ms`), Circuit Breaker, Bulkhead giới hạn concurrency xuống DB và Degraded Mode rõ ràng.

## 3. Cache Key Isolation (ngăn lộ dữ liệu chéo user/tenant)

- Lỗi nghiêm trọng hay gặp: đặt key `profile:settings` hoặc `orders:list` mà quên `tenant_id`, `user_id`, `role` hoặc `locale` → user A đọc nhầm dữ liệu nhạy cảm của user B.
- **Nguyên tắc:** chuẩn hóa quy tắc sinh key tập trung (`{env}:{tenant}:{entity}:{id}:{variant}`), không ghép chuỗi rời rạc ở từng handler.

## 4. Pessimistic Lock vs Optimistic Lock

- **Pessimistic Lock (`SELECT ... FOR UPDATE`):** giữ khóa ngay lúc đọc. Hợp khi xung đột ghi cao (ví dụ Flash Sale 1 món cuối, ví tiền). Cần canh thời gian giữ transaction ngắn và sắp thứ tự khóa nhất quán để tránh Deadlock (`40P01`).
- **Optimistic Lock (cột `version` / `updated_at`):** đọc tự do, lúc ghi kiểm tra `WHERE id = ? AND version = ?`. Hợp khi xung đột thấp (chỉnh sửa hồ sơ, CMS). Khi `rows_affected == 0` cần báo xung đột hoặc retry có kiểm soát.

## 5. Connection Pool Oversizing & PgBouncer

- **Sai lầm phổ biến:** thấy lỗi `connection pool exhausted` liền tăng pool từ `20` lên `200`.
- Trên PostgreSQL, mỗi connection là một OS process riêng. `10 pod × 50 pool = 500` kết nối hoạt động cùng lúc gây tranh chấp CPU, context switching và lock wait làm p99 còn tệ hơn.
- **Hướng đúng:** giữ pool ứng dụng gọn, rút ngắn thời gian giữ transaction (tuyệt đối không gọi API ngoài bên trong transaction), và đặt **PgBouncer** (`transaction pooling`) phía trước khi số pod tăng cao.

---

> **Thử trên TechCraft Hub** · [Gộp lượt đọc khi cache hết hạn](https://techcraft-official.github.io/playgrounds/stampede/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=backend_03) · **EN** [Coalesce cache misses](https://techcraft-official.github.io/playgrounds/stampede/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=backend_03)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Đây là bản đồ mental model về cache và đồng thời; phần chuyên sâu phân tích kỹ cache stampede, locking, connection pool và cách kiểm soát tải thực tế.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
