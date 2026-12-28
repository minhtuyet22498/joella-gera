# Ghi chú nhanh — Spec

> Viết cho: UI/UX và SA/Dev. Mọi AC kiểm chứng được bằng thao tác trên trình duyệt.

## Mục tiêu và chỉ số thành công

| Chỉ số | Ngưỡng |
|---|---|
| Tạo một ghi chú (từ lúc mở trang) | Tối đa 2 thao tác: gõ, Enter |
| Tìm kiếm có kết quả khi gõ | Lọc xong trong 300 ms với 1000 ghi chú |
| Ghi chú còn sau khi tải lại trang | 100% (trừ khi trình duyệt chặn lưu trữ) |

## Quy tắc nghiệp vụ

- Nội dung ghi chú: tối đa **500 ký tự**. Vượt thì không lưu và báo lỗi.
- Ghi chú rỗng hoặc chỉ có khoảng trắng: không lưu.
- Nhãn: chuỗi bắt đầu bằng `#`, gồm chữ, số, gạch dưới. Chuyển thành chữ thường. Tối đa 10 nhãn mỗi ghi chú.
- Sắp xếp: mới nhất lên đầu, theo thời gian tạo.
- Thời gian hiển thị: ngày và giờ theo giờ máy người dùng.
- Tìm kiếm: không phân biệt hoa thường và không phân biệt dấu (ví dụ "ban" khớp "bàn"). Khớp trên nội dung ghi chú.
- Lưu trữ: localStorage, khóa `ghi-chu-nhanh-v1`. Dữ liệu hỏng thì coi như trống, không làm trang lỗi.

## User story và Acceptance Criteria

### US1 — Tạo ghi chú nhanh

Là người dùng, tôi muốn gõ và lưu một ghi chú ngay, để không mất ý nghĩ.

- **AC1.1 (đường đúng):** Given trang đã mở, When tôi gõ "Mua pin AA" rồi nhấn Enter, Then ghi chú "Mua pin AA" xuất hiện ở đầu danh sách, ô nhập được xóa trống và giữ con trỏ.
- **AC1.2 (rỗng):** Given ô nhập có khoảng trắng, When tôi nhấn Enter, Then không tạo ghi chú nào và ô nhập không bị xóa.
- **AC1.3 (quá dài):** Given tôi dán 501 ký tự, When nhấn Enter, Then không lưu và hiện thông báo "Tối đa 500 ký tự".

### US2 — Nhãn bằng #

Là người dùng, tôi muốn gắn nhãn trong nội dung, để nhóm các ghi chú cùng chủ đề.

- **AC2.1 (đường đúng):** Given tôi lưu "Mua pin #Việc #gấp", Then ghi chú hiện nội dung giữ nguyên, và hai nhãn "#việc" và "#gấp" hiện dưới ghi chú (xem Q1).
- **AC2.2 (lọc):** Given có ghi chú có nhãn "#công-việc", When tôi bấm nhãn đó, Then chỉ hiện ghi chú có nhãn đó, và có nút "Bỏ lọc".
- **AC2.3 (giới hạn):** Given ghi chú có 11 nhãn, When lưu, Then chỉ giữ 10 nhãn đầu và báo "Chỉ giữ 10 nhãn đầu".

### US3 — Tìm kiếm

Là người dùng, tôi muốn gõ vài chữ là lọc được, để tìm lại ghi chú cũ.

- **AC3.1 (lọc khi gõ):** Given có 3 ghi chú, trong đó 1 chứa "bàn", When tôi gõ "ban" vào ô tìm, Then chỉ hiện ghi chú chứa "bàn".
- **AC3.2 (không có kết quả):** Given không ghi chú nào khớp, Then hiện "Không có ghi chú nào khớp" và không hiện danh sách trống.
- **AC3.3 (xóa tìm kiếm):** Given đang có từ khóa tìm, When tôi bấm nút xóa (×) trong ô tìm, Then danh sách trở lại đầy đủ.

### US4 — Sửa và xóa

Là người dùng, tôi muốn sửa hoặc xóa ghi chú sai, để danh sách luôn đúng.

- **AC4.1 (sửa):** Given ghi chú "Mua pin AA", When tôi bấm vào ghi chú, sửa thành "Mua pin AAA" và lưu, Then nội dung mới hiện ra và thời gian tạo không đổi.
- **AC4.2 (hủy sửa):** Given đang sửa, When tôi bấm "Hủy", Then nội dung cũ được giữ.
- **AC4.3 (xóa có xác nhận):** Given ghi chú tồn tại, When tôi bấm "Xóa" rồi xác nhận, Then ghi chú biến mất. Khi bấm "Xóa" mà không xác nhận, ghi chú vẫn còn.

### US5 — Lưu giữ và lỗi lưu trữ

Là người dùng, tôi muốn ghi chú còn đó khi tải lại trang, để không mất dữ liệu.

- **AC5.1 (tải lại):** Given đã có 2 ghi chú, When tải lại trang, Then vẫn thấy đủ 2 ghi chú theo đúng thứ tự.
- **AC5.2 (dữ liệu hỏng):** Given localStorage chứa chuỗi không phải JSON, When mở trang, Then trang vẫn mở, danh sách trống, không có lỗi JavaScript.
- **AC5.3 (không lưu được):** Given trình duyệt chặn localStorage, When tạo ghi chú, Then hiện thông báo "Không lưu được trên trình duyệt này" và ghi chú vẫn hiển thị đến khi tải lại.

## Ngoài phạm vi

Đồng bộ đám mây, tài khoản, nhắc việc, ảnh, định dạng chữ, thư mục lồng nhau, xuất file, chia sẻ, chỉnh sửa nhiều ghi chú cùng lúc, hoàn tác sau khi xóa.

## Câu hỏi còn mở

| Mã | Câu hỏi | Đề xuất mặc định |
|---|---|---|
| Q1 | Nhãn có giữ lại ký tự `#` trong nội dung hiển thị không? | Giữ nguyên nội dung, hiện nhãn như chip riêng bên dưới. |
| Q2 | Có cần ghi chú "ghim lên đầu" không? | Không làm lần này. |
| Q3 | Nhấn Enter có xuống dòng không? | Enter lưu. Shift+Enter xuống dòng. |
| Q4 | Có xác nhận khi xóa không? | Có, một bước xác nhận. |
