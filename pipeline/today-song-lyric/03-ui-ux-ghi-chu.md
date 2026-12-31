# Giai đoạn 2 — UI/UX: ghi chú và đối chiếu

**Đầu vào:** [02-ba-spec.md](02-ba-spec.md) · **Prototype:** [03-ui-ux.html](03-ui-ux.html)

## Bảng đối chiếu AC → màn hình

| AC | Màn hình / thành phần trong prototype |
|---|---|
| AC1.1 | Màn 1 → bấm "Lyric songs" → Màn 2 (switch `aria-pressed`) |
| AC1.2 | Màn 2 → bấm "Nhạc hôm nay" → Màn 1 |
| AC1.3 | Màn 1 là trạng thái mặc định |
| AC2.1 | Màn 2, chip Top 10/20/30 (đang chọn Top 10) |
| AC2.2 | Màn 2, chip Top 50 và Top 100 bị khóa, nhãn "Hiện có 43 bài tiếng Anh" |
| AC2.3 | Màn 2, dòng "Còn 9 / 10 bài chưa lặp" (cập nhật theo N mới) |
| AC3.1 | Màn 2, nút "▶ Nghe trên YouTube" |
| AC3.2 | Màn 2, nút "📝 Xem lời (tìm trên YouTube)" |
| AC3.3 | Không thể hiện bằng prototype tĩnh; ghi cho Dev (mã hóa URL) |
| AC4.1 | Màn 2, nút "🔀 Gen bài khác" và dòng đếm vòng |
| AC4.2 | Màn 2, nút "📅 Về bài hôm nay" |
| AC4.3 | Chưa có màn; dùng cùng nhãn "Hiện có S bài" ở chip; Dev xử lý không hiện bài trống |
| AC5.1 | Màn 3, nhãn "Mùa lễ" |
| AC5.2 | Chưa có màn riêng; cùng kiểu nhãn với "Mùa lễ" (màu khác) |

**Chưa có màn:** trạng thái trống (Màn 4 là trạng thái dự phòng cho trường hợp không có bài tiếng Anh; AC không yêu cầu, giữ lại để tham khảo).

## Quyết định thiết kế

1. **Switch hai nút, không đổi trang.** Giữ một màn duy nhất, người học chuyển chế độ bằng một chạm. Lý do: trang hiện tại đã đơn giản; thêm trang mới làm tăng số bước.
2. **Chip Top N khóa thay vì ẩn.** Người học thấy có Top 50/100 nhưng chưa dùng được và biết lý do (hiện có 43 bài). Lý do: ẩn lựa chọn sẽ khiến người dùng nghĩ đây là lỗi.
3. **Nút "Xem lời" là tìm kiếm, không phải lời trên trang.** Lời bài hát có bản quyền (xem spec R7). Nút này đặt cạnh nút nghe để luyện hát và đọc theo.
4. **Nhãn chỉ hiển thị.** "Mùa lễ" và "Không phải tiếng Anh" không xóa bài khỏi danh sách; người học tự chọn. Lý do: quyết định loại bài là của người duyệt (câu hỏi mở 3).
5. **Giữ nguyên bố cục thẻ và nút đã có** (cùng màu, khoảng cách, nút "Gen bài khác" và "Về bài hôm nay"), để trang cũ và trang mới giống nhau.

## Kiểm tra cơ bản

- **Tương phản:** chữ trắng trên nút lilac (#9689CB) và nút xanh lá (#9FC6A6) — cần kiểm tra bằng công cụ đo; nút xanh lá có độ tương phản thấp với chữ trắng. **Rủi ro, đề xuất:** đổi chữ nút "▶ Nghe trên YouTube" sang màu tối hơn, hoặc dùng nền sage-deep (#7FAE88) như trang hiện tại đang dùng cho nút link. Chưa sửa, ghi cho Dev.
- **Vùng bấm:** switch, chip và nút đều có `min-height: 44px`.
- **Không có thao tác không thể hoàn tác:** tất cả thao tác là mở tab mới hoặc chọn lại.
- **Nhãn chữ:** nhãn tiếng Việt, tên bài và nghệ sĩ giữ nguyên tiếng Anh.

## Chuỗi văn bản (copy)

| Vị trí | Chuỗi |
|---|---|
| Switch | Nhạc hôm nay / Lyric songs |
| Chip | Top 10 / Top 20 / Top 30 / Top 50 / Top 100 |
| Chip bị khóa (hint) | Hiện có {S} bài tiếng Anh |
| Đếm vòng | Còn {x} / {N} bài chưa lặp trong vòng random này. |
| Nút nghe | ▶ Nghe trên YouTube |
| Nút xem lời | 📝 Xem lời (tìm trên YouTube) |
| Nút gen | 🔀 Gen bài khác |
| Nút hôm nay | 📅 Về bài hôm nay |
| Nhãn | Mùa lễ · Không phải tiếng Anh |
| Trống | Chưa có bài tiếng Anh trong danh sách. |

## Phạm vi và việc thêm

- Prototype không có JavaScript; các trạng thái được vẽ tĩnh. Chưa mở bằng headless Chrome trong giai đoạn này (không có công cụ kiểm tra tự động được gọi). Việc này chuyển cho QC kiểm tra trên trang thật.
- Không thêm tính năng ngoài spec. Phần "Xem lời" là đề xuất nằm trong spec R6.

## Tự review (UI/UX)

- [x] Mọi AC có màn hình hoặc ghi chú tương ứng; AC3.3, AC4.3, AC5.2 ghi rõ là chưa có màn riêng.
- [x] Có trạng thái trống (Màn 4), trạng thái khóa (chip), trạng thái đang chọn.
- [ ] Mở bằng headless Chrome không lỗi JavaScript — **chưa làm** (prototype không có JS; QC kiểm tra trang thật).
- [x] Không thêm tính năng ngoài spec (đã ghi các phần đề xuất).
- [!] Độ tương phản nút xanh lá với chữ trắng: rủi ro, đã ghi cho Dev.
