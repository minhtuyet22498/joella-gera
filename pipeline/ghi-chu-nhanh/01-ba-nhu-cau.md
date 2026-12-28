# Ghi chú nhanh — Nhu cầu và phạm vi

> Viết cho: người phát triển và chính người dùng (bạn), để hiểu vì sao làm tính năng này và làm đến đâu.

## Nhu cầu

- **Ai dùng:** bạn (người dùng cá nhân), chủ yếu trên điện thoại, đôi khi trên laptop.
- **Đang gặp gì:** có ý nghĩ, việc cần nhớ, hoặc chữ muốn tra lại xuất hiện giữa lúc đang làm việc khác. Mở app ghi chú nặng hoặc chat với chính mình thì mất thời gian, và ghi xong khó tìm lại.
- **Làm việc đó bây giờ bằng cách nào:** ghi vào app ghi chú mặc định của điện thoại, nhắn cho chính mình, hoặc giấy. Cách nào cũng khó tìm lại khi cần.
- **Điều khiến bỏ cuộc:** phải chọn thư mục, đặt tiêu đề, hoặc chờ app tải và đăng nhập.

## Đối thủ và khoảng trống

- **Đối thủ / sản phẩm tương tự:** chưa xác minh. Việc tìm đối thủ qua web bị chặn trong phiên làm việc này, nên mục này chưa có nguồn. Cần làm lại khi có quyền tìm kiếm.
- **Khoảng trống giả định (chưa kiểm chứng):** nhiều app ghi chú nặng về tính năng (thư mục, đồng bộ đám mây, tài khoản). Một công cụ chỉ làm đúng việc "ghi nhanh, tìm lại được" có thể đáng dùng hơn cho nhu cầu này.

## Đề xuất phạm vi MVP

Một trang web tĩnh, một file HTML, như các app khác trong repo:
- Ô nhập ở đầu trang, Enter là lưu.
- Ghi chú lưu trên trình duyệt (localStorage), không có tài khoản.
- Nhãn bằng `#từ-khóa` trong nội dung.
- Ô tìm kiếm lọc ngay khi gõ.
- Sửa và xóa ghi chú.

## Ngoài MVP (không làm lần này)

Đồng bộ đám mây, tài khoản, nhắc việc, ảnh và định dạng chữ, thư mục lồng nhau, xuất file, chia sẻ.

## Tự review (BA)

- [x] Mọi story có ít nhất 2 AC và AC kiểm chứng được (xem `02-ba-spec.md`).
- [ ] Có ít nhất một đối thủ hoặc giải pháp tương tự, kèm nguồn. **Chưa đạt:** tìm kiếm web bị chặn, không có nguồn.
- [x] Mỗi câu hỏi mở có đề xuất mặc định (xem `02-ba-spec.md`).
- [x] Không có từ mơ hồ không đo được (các ngưỡng đã ghi số).
- [x] Ngoài phạm vi được ghi rõ.

**Trạng thái BA:** có một mục chưa đạt (nguồn đối thủ). Các mục còn lại đạt.
