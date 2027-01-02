# 02 — Database Internals (PostgreSQL / MySQL)

> Mục tiêu: Hiểu cách Database lưu trang dữ liệu, quản lý phiên bản dòng (MVCC), ghi WAL và khóa giao dịch để tối ưu đúng nguyên nhân gốc.

## 1. Index: B-Tree, Expression Index và GIN

- **B-Tree Index** mạnh cho giá trị đơn có thứ tự (`=`, `<`, `>`, `BETWEEN`, `ORDER BY`).
  - **Composite Index `(a, b)`:** tuân theo quy tắc `Equality → Sort → Range` (cột lọc bằng đứng trước cột lọc khoảng).
  - **Bẫy hàm bọc cột (non-SARGable):** `WHERE LOWER(email) = ...` hoặc `WHERE DATE(created_at) = ...` làm B-Tree chuẩn bị bỏ qua. Khắc phục bằng **Expression Index** (`ON users (LOWER(email))`) hoặc chuẩn hóa dữ liệu từ tầng ghi.
- **Partial Index:** rất hiệu quả khi 95% bảng có cùng một giá trị (ví dụ `WHERE status = 'PENDING'`).
- **GIN (Generalized Inverted Index):** dành cho `JSONB`, mảng `tags[]`, Full-Text Search. Đổi lại tốc độ ghi nặng hơn và cần theo dõi `VACUUM`.

## 2. MVCC, Dead Tuples & Table Bloat (PostgreSQL)

- `DELETE` và `UPDATE` không ghi đè hay xóa vật lý ngay dòng cũ vì các transaction đang mở có thể vẫn cần đọc snapshot trước đó.
- Dòng cũ trở thành **Dead Tuple** cho đến khi **Autovacuum** đánh dấu vùng trống để tái sử dụng nội bộ (thường không tự trả ngay dung lượng về OS).
- **Cần theo dõi:** `n_dead_tup` trong `pg_stat_user_tables` và đặt `idle_in_transaction_session_timeout` để phiên đọc bị quên không chặn dọn dẹp.
- **Tránh `VACUUM FULL` giờ cao điểm** vì giữ `AccessExclusiveLock` chặn cả đọc lẫn ghi; dùng `pg_repack` hoặc `DROP PARTITION`.

## 3. WAL & Checkpoint I/O Spikes

- Khi `COMMIT`, DB ghi tuần tự vào nhật ký **WAL** trước và đánh dấu trang bẩn (**Dirty Pages**) trong bộ nhớ.
- Định kỳ (`checkpoint_timeout`) hoặc khi đầy `max_wal_size`, DB xả toàn bộ Dirty Pages xuống đĩa.
- Nếu `max_wal_size` quá nhỏ → `requested checkpoint` diễn ra dày đặc, kéo theo `full_page_writes` gây sóng Disk I/O hình răng cưa.
- **Điều chỉnh có ý thức:** tăng `max_wal_size` và giữ `checkpoint_completion_target` gần `0.9` — tính kèm trade-off dung lượng WAL dự phòng và thời gian recovery khi mất điện đột ngột.

## 4. Transaction Isolation Levels & Race Conditions

| Mức Isolation | Mặc định ở | Hành vi snapshot | Rủi ro cần lưu ý |
|---|---|---|---|
| **READ COMMITTED** | PostgreSQL | Mỗi câu SQL chụp 1 snapshot mới nhất đã commit | 2 câu `SELECT` trong cùng transaction có thể lệch số; **Lost Update** |
| **REPEATABLE READ** | MySQL InnoDB | Cả transaction dùng chung 1 snapshot từ câu đọc đầu | PostgreSQL báo lỗi `40001` khi 2 tx sửa cùng dòng (cần retry); vẫn dính **Write Skew** |
| **SERIALIZABLE** | — | Tương đương chạy tuần tự | Tốn chi phí retry cao hơn dưới xung đột dày |

- Chặn **Lost Update** (trừ số dư ví, tồn kho): `SELECT ... FOR UPDATE`, atomic `UPDATE ... WHERE balance >= amount`, hoặc Optimistic Lock (`version`) kèm `CHECK (balance >= 0)`.

## 5. Zero-Downtime Migration (`Expand → Backfill → Validate`)

1. Thêm cột `NULLABLE` (tránh gãy pod cũ trong Rolling Deploy).
2. Deploy code mới + backfill theo batch `1.000–5.000` dòng có throttle theo replica lag.
3. Thêm `CHECK (col IS NOT NULL) NOT VALID`.
4. Chạy `VALIDATE CONSTRAINT` nền ở mức lock nhẹ.

## 6. Partitioning vs Sharding & Read Replica Lag

- **Partitioning:** chia bảng lớn trên **cùng 1 máy chủ** (giữ ACID, JOIN, xóa lịch sử bằng `DROP PARTITION`). Nhớ lọc kèm Partition Key để đạt **Partition Pruning**.
- **Sharding:** chia ra **nhiều máy chủ** khi chạm trần ghi/RAM/CPU 1 máy — đánh đổi mất ACID xuyên shard, không JOIN tự nhiên, phải lo routing và hot shard.
- **Read Replica Lag (`Read-Your-Own-Writes`):** định tuyến các lượt đọc ngay sau ghi của chính user về Primary (hoặc dùng cửa sổ sticky `5–10s`, hay đối chiếu `LSN`/`GTID`).

---

> **Thử trên TechCraft Hub** · [Ước lượng chi phí đọc index](https://techcraft-official.github.io/playgrounds/index-scan/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=backend_02) · **EN** [Estimate index read cost](https://techcraft-official.github.io/playgrounds/index-scan/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=backend_02)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Trang này phác thảo khung kiến thức Database cốt lõi theo thứ tự học; bản đầy đủ đi sâu cấu trúc page/B+Tree, MVCC, WAL và bài toán thiết kế DB chịu tải Production.
> - **Đọc chuyên sâu:** [Database Internals (Dev Insider)](https://www.patreon.com/collection/2115129)
> - **Xem giáo trình và học phí:** [Database Internals (Udemy)](https://dub.sh/database-udemy)
