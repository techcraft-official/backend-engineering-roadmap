# Kiểm tra trước khi đưa dịch vụ lên production

[English](./production-readiness.en.md)

Sao chép phiếu cho mỗi lần thử. Ghi phiên bản, môi trường, ngày và người kiểm tra. Chỉ đánh dấu sau khi lưu bằng chứng.

- [ ] Phát hành phiên bản nào, ai trực và ai được quyết định dừng?
- [ ] Chọn một hành trình quan trọng. Ghi độ trễ p95, tỷ lệ lỗi và tải bình thường trước khi thay đổi.
- [ ] Đặt ngưỡng dừng và khoảng quan sát cho bản canary. So với nhóm đối chứng có tải tương đương.
- [ ] Thử timeout của từng dịch vụ phụ thuộc trong staging. Kiểm tra giới hạn retry, hàng đợi và thông báo lỗi cho người dùng.
- [ ] Khôi phục phiên bản cũ trên staging với schema mới. Đo thời gian phục hồi và xác nhận dữ liệu đã ghi vẫn đọc được.
- [ ] Kiểm tra cảnh báo tới đúng người trực và gắn runbook với dashboard.

## Kết quả

- Bằng chứng ___
- Rủi ro còn lại ___
- Việc tiếp theo ___ · Người phụ trách ___ · Hạn ___
