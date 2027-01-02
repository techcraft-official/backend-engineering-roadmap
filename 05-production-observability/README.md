# 05 — Production Observability & Operations

> Mục tiêu: Rút ngắn thời gian khoanh vùng sự cố (MTTR) bằng dữ liệu rõ ràng thay vì đọc log cảm tính.

## 1. Structured Logging: 4 trường cốt lõi & nguyên tắc cấm PII

Thay vì log chuỗi tự do (`"Error processing order"`), hãy xuất log JSON nhất quán với 4 nhóm trường:
1. **`trace_id` / `correlation_id`:** xuyên suốt từ API Gateway đến service con và worker nền.
2. **`business_entity_id`:** định danh nghiệp vụ an toàn (`order_id`, `job_id`, `payment_id`).
3. **`duration_ms` & `dependency_name`:** chỉ ra ngay chặng nào chậm.
4. **`error_code` & `classification`:** tách lỗi nghiệp vụ/input (`4xx`) với lỗi hạ tầng cần cảnh báo (`5xx`).

**Quy tắc bảo mật bắt buộc:** tuyệt đối không ghi token, password, số thẻ, cookie hoặc PII nhạy cảm vào log — bật redaction ở tầng logger dùng chung.

## 2. Average vs p50 / p95 / p99

- Một dịch vụ có **99%** request mất `10ms` và **1%** request mất `1.500ms` vẫn có trung bình (`avg`) rất đẹp (~`25ms`), nhưng 1 trong 100 khách hàng đang gặp trải nghiệm rất tệ.
- Theo dõi **p95**, **p99** và phân biệt rõ lỗi **Coordinated Omission** khi chạy load test.

## 3. Distributed Tracing: Bóc tách độ trễ theo chặng

Khi API chậm nhưng câu SQL nhanh, luôn đo đủ 5 đoạn:
- `queue_wait_ms` (xếp hàng ở LB/Thread Pool/Event Loop)
- `pool_acquire_ms` (chờ mượn connection từ Pool)
- `db_exec_ms` (thời gian DB thực thi câu SQL)
- `external_call_ms` (gọi đối tác/Redis/Queue)
- `serialize_ms` + `network_rtt_ms`

## 4. Graceful Shutdown 4 bước trên Kubernetes

1. `preStop` hook chờ `5–10s` để Ingress/LB kịp gỡ IP pod khỏi định tuyến.
2. Ngừng nhận kết nối mới nhưng để request đang bay (*in-flight*) chạy xong.
3. Chỉ đóng DB Pool, Redis và dừng commit Kafka sau khi handler kết thúc.
4. Đặt `terminationGracePeriodSeconds` lớn hơn `preStop + max_request_duration`.

## 5. Ước lượng Capacity nhanh (Back-of-the-Envelope)

1. Quy đổi traffic ngày sang **Peak QPS** (đừng chia đều `86.400s`; nhân thêm hệ số giờ cao điểm).
2. Tách rõ **Read QPS** và **Write QPS** (2.000 write chạm row nóng rất khác 2.000 read qua cache).
3. Tính dung lượng phình dữ liệu theo năm (row size × rows/day × 365 + index overhead).
4. Đối chiếu giới hạn kết nối DB, IOPS đĩa và rate limit của API đối tác.

## 6. Blameless Post-mortem

- Xem mẫu chuẩn 1 trang tại [`production-incident-handbook/templates/blameless-postmortem-1page.md`](https://github.com/techcraft-official/production-incident-handbook/blob/main/templates/blameless-postmortem-1page.md).

---

> **Thử trên TechCraft Hub** · [Tìm nguyên nhân API timeout](https://techcraft-official.github.io/cases/connection-pool/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=backend_05) · **EN** [Investigate an API timeout](https://techcraft-official.github.io/cases/connection-pool/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=backend_05)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Khung trên giúp định hình những gì cần đo; nội dung chuyên sâu đi vào distributed tracing, tail latency p95/p99, graceful shutdown và quy trình vận hành thực chiến.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
