# Backend Interview Scenarios

[English](README.en.md)

Luyện trả lời trong 90 giây rồi mở tiêu chí tự chấm.

Tự cộng một điểm cho mỗi phần có trong câu trả lời của bạn. Nêu giả thuyết, chỉ ra phép đo và đề xuất cách kiểm chứng. Tối đa 3 điểm mỗi câu.

## 01 · p99 tốt nhưng khách vẫn chờ. Bạn đo gì?

<details><summary>Xem gợi ý</summary>

Đếm số lượt vượt ngưỡng theo endpoint. Tìm trace một lượt chậm và tách thời gian chờ pool khỏi thời gian chạy SQL. Giải thích vì sao trung bình có thể che khuất sự cố.

</details>

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/devops-exercises/vi/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)

## 02 · Thanh toán timeout, có gửi lại ngay?

<details><summary>Xem gợi ý</summary>

Phân biệt kết quả chưa biết và thất bại. Tra cứu giao dịch bằng cùng mã, dùng khóa idempotency và từ chối payload khác. Kiểm thử mất phản hồi sau commit.

</details>

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/system-design-101/vi/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)
[Học tiếp trên Udemy · Payment System](https://dub.sh/payment-udemy)

## 03 · Cache hết hạn cùng lúc, thêm Redis có đủ?

<details><summary>Xem gợi ý</summary>

Phân biệt nhiều khóa với một khóa nóng. Đo số lượt về nguồn. Rải thời hạn cho nhiều khóa và gộp lần nạp cùng khóa. Kiểm tra cả khi nạp lỗi.

</details>

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/awesome-redis/vi/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)

## 04 · Hàng đợi tăng, cần thêm bao nhiêu worker?

<details><summary>Xem gợi ý</summary>

Tính tốc độ đến và xử lý theo giây. Cần dư năng lực để dọn tồn. Kiểm tra giới hạn database và đo tuổi việc cũ nhất trước khi tăng worker.

</details>

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/awesome-scalability/vi/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)

## 05 · Deploy làm rớt request ở đâu?

<details><summary>Xem gợi ý</summary>

Đối chiếu thời điểm rút khỏi định tuyến, SIGTERM, commit và phản hồi theo request ID. Thử một request dài hơn thời gian chờ tắt.

</details>

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/nodebestpractices/vi/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)

## 06 · Một truy vấn nhanh hôm qua, hôm nay chậm. Bắt đầu ở đâu?

<details><summary>Xem gợi ý</summary>

So sánh tham số và lượng dữ liệu, kế hoạch cũ và mới, số dòng dự đoán và thực tế. Kiểm tra thời gian chờ khóa trước khi đề xuất index.

</details>

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/awesome-mysql/vi/?utm_source=github&utm_medium=referral&utm_campaign=backend-interview-scenarios)

---

[Góp ý bằng một ví dụ có thể tái hiện](https://github.com/techcraft-official/backend-engineering-roadmap/issues/new) · [Lưu repo bằng Star](https://github.com/techcraft-official/backend-engineering-roadmap)
