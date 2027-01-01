# 01 — Networking & HTTP cho Backend Engineer

> Mục tiêu: Hiểu hành trình thật của một request trước khi nó kịp chạm tới dòng code đầu tiên trong Controller.

> [Đọc miễn phí P01 · Đường đi của request](https://www.patreon.com/posts/155821288) · [Free HTTP lesson in Vietnamese](https://www.patreon.com/posts/155821288)

## 1. HTTP/1.1 vs HTTP/2 và tác động đến kết nối

- **HTTP/1.1:** Trình duyệt thường giới hạn khoảng 6 kết nối TCP đồng thời cho mỗi domain. Dễ bị head-of-line blocking ở tầng ứng dụng.
- **HTTP/2:** Ghép nhiều stream request/response song song trên một kết nối TCP bền vững. Giảm chi phí bắt tay TCP/TLS và tối ưu SSE.
- **Lưu ý Production:** Vì HTTP/2 tái sử dụng 1 kết nối TCP, **Load Balancer tầng L4** có thể dồn toàn bộ lưu lượng vào 1 pod mới mở. Khi dùng **gRPC** hoặc HTTP/2 nội bộ lâu dài, cần L7 Load Balancing hoặc client-side balancing.

## 2. Keep-Alive Timeout lệch tầng — nguồn gốc lỗi 502 âm thầm

- Nếu **Reverse Proxy / Load Balancer** giữ `keepalive_timeout` dài hơn Backend (ví dụ ALB `60s`, Node.js mặc định trước đây `5s`), Proxy có thể tái sử dụng đúng kết nối TCP mà Backend vừa đóng → trả lỗi **502 Bad Gateway** ngẫu nhiên dưới tải thấp lẫn tải cao.
- **Quy tắc thực dụng:** luôn đặt timeout của Backend **lớn hơn** Idle Timeout của Load Balancer/Proxy đứng ngay trước nó.

## 3. Reverse Proxy vs CDN

| Lớp | Vị trí | Nhiệm vụ chính | Ví dụ |
|---|---|---|---|
| **CDN** | Biên Internet (Edge, gần người dùng) | Cache file tĩnh, kết thúc TLS gần user, lọc bot/DDoS, giảm băng thông origin | Cloudflare, CloudFront |
| **Reverse Proxy / Ingress** | Ngay trước cụm ứng dụng | Cân bằng tải nội bộ, health check, routing theo path/header, giới hạn kết nối, zero-downtime deploy | Nginx, Envoy, Traefik, AWS ALB |

Hai lớp này bổ trợ nhau chứ không thay thế nhau.

## 4. Chọn giao thức Realtime: Polling vs SSE vs WebSocket

| Giao thức | Chiều truyền | Phù hợp khi | Trade-off cần canh |
|---|---|---|---|
| **Short Polling** | Client hỏi định kỳ | Trạng thái đơn hàng 5–10s trong vài phút | Tốn request rỗng nếu chu kỳ quá ngắn |
| **Server-Sent Events (SSE)** | Server → Client trên HTTP chuẩn | Stream phản hồi AI, tiến trình job, thông báo thanh toán | Nên bật HTTP/2; vẫn tốn file descriptor giữ kết nối mở |
| **WebSocket** | Hai chiều full-duplex | Chat đông người, cộng tác realtime, game | Phức tạp hơn qua proxy/firewall, phải tự lo reconnect và đồng bộ state giữa nhiều pod |

## 5. REST/JSON vs gRPC/Protobuf

- **Đừng chuyển sang gRPC chỉ vì nghĩ JSON chậm:** nếu request mất 850ms trong đó 780ms là DB/I/O ngoài, cắt serialize từ 8ms xuống 2ms hầu như không đổi trải nghiệm cuối.
- **Giá trị mạnh nhất của gRPC:** hợp đồng chặt chẽ (`Contract-First` bằng `.proto`), sinh client đa ngôn ngữ, tiết kiệm băng thông nội bộ lưu lượng cao và streaming HTTP/2.
- **Mô hình cân bằng phổ biến:** REST/JSON ở biên ngoài (Public API, BFF Web/Mobile); gRPC cho các tuyến giao tiếp nội bộ đông đúc hoặc đa ngôn ngữ.

## Checklist tự kiểm

- [ ] Biết rõ giá trị `keepalive_timeout` và `idle_timeout` giữa LB → Reverse Proxy → App server.
- [ ] Phân biệt được lỗi kết nối ở tầng TLS, L4, L7 hay application timeout.
- [ ] Chọn đúng SSE / Polling / WebSocket theo chiều dữ liệu thật sự cần thiết.

---

**Thử thay đổi một thông số.** Proxy mất 40 ms và SQL mất 20 ms. Nếu chờ kết nối 950 ms, tổng thời gian là 1.010 ms. Giảm thời gian chờ xuống 300 ms thì còn 360 ms. [Thử giữ nguyên tải](https://techcraft-official.github.io/cases/connection-pool/vi/?utm_source=github&utm_medium=referral&utm_campaign=production-cases) · [Try the same workload](https://techcraft-official.github.io/cases/connection-pool/en/?utm_source=github&utm_medium=referral&utm_campaign=production-cases)

> **Đi sâu hơn từ chủ đề này (TechCraft):** Tài liệu này tóm gọn bản đồ từng hop mạng và điểm nghẽn thường gặp; bản chuyên sâu mổ xẻ trọn vẹn request lifecycle, TCP/TLS, keep-alive và hành vi dưới tải thật.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
