# Ghi chú nhanh — Ghi chú thiết kế (UI/UX)

> Viết cho: SA/Dev (để code đúng prototype) và người dùng (để duyệt giao diện).

## Đối chiếu AC → màn hình

Prototype `03-ui-ux.html` có thanh chọn trạng thái ở trên cùng. Chọn từng trạng thái để xem.

| AC | Trạng thái trong prototype | Ghi chú |
|---|---|---|
| AC1.1 Tạo ghi chú bằng Enter | "Có ghi chú" (ô nhập ở đầu trang) | Enter lưu, ô nhập trống và giữ con trỏ. |
| AC1.2 Rỗng không lưu | "Có ghi chú" | Không có thông báo riêng; ô nhập không bị xóa. |
| AC1.3 Quá 500 ký tự | "Lỗi / quá dài" | Bộ đếm đổi màu đỏ khi vượt, thông báo hiện dưới ô nhập. |
| AC2.1 Nhãn bằng # | "Có ghi chú" | Nội dung giữ nguyên, nhãn hiện thành chip nhỏ bên dưới. |
| AC2.2 Lọc theo nhãn | "Lọc theo nhãn" | Dải nhãn bấm được, có dòng "Đang lọc… Bỏ lọc". |
| AC2.3 Tối đa 10 nhãn | Không có trạng thái riêng | Thông báo "Chỉ giữ 10 nhãn đầu" dùng cùng kiểu với thông báo lỗi. Xem câu hỏi Q5. |
| AC3.1 Tìm khi gõ | "Có ghi chú" (ô tìm ở giữa trang) | Lọc tức thì, không cần nút tìm. |
| AC3.2 Không có kết quả | "Tìm không ra" | Hiện "Không có ghi chú nào khớp", không hiện danh sách trống. |
| AC3.3 Xóa từ tìm | "Có ghi chú" | Nút × nằm trong ô tìm, chỉ hiện khi có chữ. |
| AC4.1 Sửa | "Đang sửa" | Ô sửa thay thế ghi chú, có Hủy và Lưu sửa. |
| AC4.2 Hủy sửa | "Đang sửa" | Hủy giữ nội dung cũ. |
| AC4.3 Xóa có xác nhận | "Xác nhận xóa" | Hộp xác nhận dưới ghi chú. "Giữ lại" là nút mặc định, không phải "Xóa". |
| AC5.1 Tải lại vẫn còn | Không có trạng thái riêng | Hành vi lưu trữ, không có màn hình. |
| AC5.2 Dữ liệu hỏng | "Trống" | Trang mở ra như danh sách trống. |
| AC5.3 Không lưu được | "Có ghi chú" (thông báo màu cam) | Thông báo nằm dưới ô nhập, không chặn thao tác. |

## Quyết định thiết kế

1. **Ô nhập ở đầu trang, luôn sẵn sàng.** Mục tiêu là ghi trong hai thao tác. Không có nút "Thêm mới" riêng.
2. **Enter là lưu, Shift+Enter xuống dòng.** Khớp câu hỏi Q3 trong spec.
3. **Nhãn giữ nguyên trong nội dung và hiện thêm thành chip.** Người dùng thấy đúng điều đã gõ, và chip giúp lọc nhanh. Khớp Q1.
4. **Xóa dùng xác nhận hai bước, nút mặc định là "Giữ lại".** Vì không có hoàn tác, nút an toàn phải là nút mặc định.
5. **Sửa ghi chú ngay tại chỗ.** Không mở trang khác, để giảm số bước.
6. **Không có thanh điều hướng, không có menu.** Trang chỉ có một việc.

## Kiểm tra cơ bản

- **Tương phản:** chữ chính `#23211D` trên nền trắng và nền `#F6F5F2` đều đạt chuẩn. Nút chính là chữ trắng trên `#B4530F`, đạt chuẩn chữ thường (tỉ lệ 5.02). Chữ phụ `#6B675F` đạt 5.63 trên nền trắng và 5.16 trên nền `#F6F5F2`. Tất cả đều trên 4.5 (chuẩn WCAG AA cho chữ thường).
- **Vùng bấm:** nút chính 48 px, nút phụ và nút "Bỏ lọc" tối thiểu 44 px, nút × 44 px. Chip nhãn 32 px cao, là điểm yếu nhỏ; cần kiểm tra trên điện thoại thật.
- **Thao tác không hoàn tác:** chỉ có xóa, và đã có xác nhận.
- **Mobile trước:** bố cục một cột, rộng tối đa 460 px.

## Chuỗi văn bản

| Vị trí | Văn bản |
|---|---|
| Ô nhập (gợi ý) | Ghi nhanh… (Enter để lưu, Shift+Enter xuống dòng) |
| Nút lưu | Lưu |
| Bộ đếm | 0 / 500 |
| Vượt độ dài | Tối đa 500 ký tự. Rút ngắn nội dung rồi lưu lại. |
| Không lưu được | Không lưu được trên trình duyệt này. Ghi chú vẫn hiện đến khi tải lại trang. |
| Ô tìm | Tìm trong ghi chú… |
| Lọc đang bật | Đang lọc: #nhãn · Bỏ lọc |
| Danh sách trống | Chưa có ghi chú nào. / Gõ ý đầu tiên ở ô phía trên, rồi nhấn Enter. |
| Tìm không ra | Không có ghi chú nào khớp. |
| Xác nhận xóa | Xóa ghi chú này? Không hoàn tác được. · Giữ lại / Xóa |
| Vượt 10 nhãn (đề xuất) | Chỉ giữ 10 nhãn đầu. |

## Câu hỏi mới phát sinh từ thiết kế

- **Q5:** AC2.3 (tối đa 10 nhãn) chưa có màn hình riêng. Đề xuất mặc định: hiện thông báo ngắn dưới ô nhập, cùng kiểu với thông báo lỗi. SA/Dev làm theo đề xuất này.

## Phần chưa làm trong prototype

- Prototype dùng dữ liệu mẫu và thanh chọn trạng thái chỉ để xem. Không lưu, không có logic thật. Logic thật do SA/Dev làm ở giai đoạn 3.
- Trạng thái "đang sửa" và "xác nhận xóa" hiện ở vị trí cố định trên ghi chú đầu tiên. Bản chính có thể đặt ở ghi chú được chọn.

## Tự review (UI/UX)

- [x] Mọi AC có màn hình hoặc ghi rõ "không có trạng thái riêng" (AC2.3, AC5.1 có lý do).
- [x] Có đủ trạng thái trống, lỗi, và thành công (lưu được, không lưu được, tìm không ra).
- [x] Prototype mở được trong Chrome, không lỗi JavaScript (đã kiểm tra cả 7 trạng thái).
- [x] Không thêm tính năng ngoài spec. Thanh chọn trạng thái là công cụ xem, không phải tính năng.
