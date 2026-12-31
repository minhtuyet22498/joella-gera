# Giai đoạn 3 — SA/Dev: giải pháp

**Đầu vào:** [02-ba-spec.md](02-ba-spec.md), [03-ui-ux-ghi-chu.md](03-ui-ux-ghi-chu.md)
**Nhánh:** `dev/today-song-lyric` (từ `main`) · **File đổi:** `today-song.html` (duy nhất)

## 1. Cách làm đề xuất

Thêm vào trang hiện tại, không tách file, không thêm thư viện:

- **Danh sách tiếng Anh** tính lúc tải trang từ `SONGS`: lấy các bài có nhãn bắt đầu bằng "Mỹ" hoặc "Anh", bỏ trùng (cùng tên + nghệ sĩ), giữ thứ tự. Kết quả: 43 bài.
- **Chế độ** là một biến `lyricMode`. `currentPool()` trả về `SONGS` (chế độ cũ) hoặc `ENGLISH` cắt theo `topN` (chế độ Lyric songs).
- **Hàm dùng chung** `showToday()` và `showNextShuffle()` làm việc trên `currentPool()`, nên hành vi "Về bài hôm nay" và "Gen bài khác" giữ nguyên, chỉ đổi danh sách.
- **Switch và chip** là hai nhóm nút có `aria-pressed`. Chip 50/100 bị `disabled` khi số bài tiếng Anh chưa đủ.
- **Nhãn** "Mùa lễ" (danh sách tên cố định) và "Không phải tiếng Anh" (BbY WOW) chỉ hiện trong chế độ Lyric songs.
- **Nút "📝 Xem lời"** mở tìm kiếm YouTube `tên + nghệ sĩ + lyrics`, không lưu lời.

### Phương án thay thế (không chọn)

1. **Tách thành trang `today-song-lyric.html` riêng.** Không chọn: trùng nhiều code (render thẻ, nút), và người dùng muốn chuyển bằng switch trong cùng trang.
2. **Lưu danh sách tiếng Anh thành mảng riêng viết tay.** Không chọn: dễ lệch với `SONGS` khi cập nhật bảng xếp hạng. Lấy từ `SONGS` tự động tốt hơn.

## 2. Dữ liệu

- Không có dữ liệu mới được lưu. Không có bộ nhớ trình duyệt (BA R9: không nhớ chế độ).
- Danh sách mùa lễ và danh sách không-tiếng-Anh là hai tập hợp cố định trong code, cần cập nhật tay khi bổ sung bài.

## 3. Phụ thuộc và rủi ro

- Không có thư viện mới. Không gọi API.
- Liên kết YouTube phụ thuộc dịch vụ bên ngoài như trước đây; nếu mất mạng, chỉ mở tab lỗi (đã ngoài phạm vi MVP).
- **Rủi ro đã biết:** Top 50 và Top 100 chưa có dữ liệu đủ (43 bài). Chip bị khóa, đúng AC2.2. Không cần sửa code khi bổ sung dữ liệu: `ENGLISH` tự tính lại nếu thêm bài vào `SONGS` với nhãn "Mỹ"/"Anh".
- **Rủi ro độ tương phản** nút xanh lá với chữ trắng (ghi ở giai đoạn 2): không sửa trong giai đoạn này vì nút "Nghe trên YouTube" giữ nguyên như trang cũ. Đề xuất đưa vào việc sau.

## 4. Khác biệt so với prototype

| Mục | Prototype | Code | Ghi chú |
|---|---|---|---|
| Hiển thị nhãn "Không phải tiếng Anh" | Có | Có | Giống |
| Nút "Xem lời" | Có | Có | Giống |
| Trạng thái trống (Màn 4) | Có | Chưa | Không có trường hợp này vì danh sách luôn có 43 bài; chờ tới khi danh sách rỗng mới cần |
| Khóa chip khi thiếu bài | Có | Có | Giống |
| Đếm vòng sau khi đổi Top N | Hiện "Còn N / N" | Hiện "Còn N / N" | Giống |

## 5. Kế hoạch test (theo AC)

| AC | Cách test | Tự động? |
|---|---|---|
| AC1.1 | Mở trang, bấm switch "Lyric songs" → switch pressed, chip hiện | Có (test headless) |
| AC1.2 | Từ Lyric songs bấm "Nhạc hôm nay" → quay về, chip ẩn | Có |
| AC1.3 | Tải trang → "Nhạc hôm nay" pressed mặc định | Chưa (kiểm tra bằng mắt) |
| AC2.1 | Chọn Top 20 → gen 20 lần, 20 bài khác nhau | Có |
| AC2.2 | Chip 50/100 disabled, hint có "Hiện có 43 bài tiếng Anh" | Có |
| AC2.3 | Đổi Top N → hint "Còn N / N" | Có |
| AC3.1 | Nút "▶ Nghe trên YouTube" có href tìm kiếm | Chưa (QC kiểm tra) |
| AC3.2 | Nút "Xem lời" có href chứa "lyrics" | Có |
| AC3.3 | Bài có dấu "!" và "?" mở link đúng | Chưa (QC) |
| AC4.1 | Top 10, gen 10 lần → 10 bài khác nhau | Có |
| AC4.2 | "Về bài hôm nay" trong danh sách Top N | Chưa (QC) |
| AC4.3 | Top N > S → chỉ hiện bài có sẵn | Có (chip khóa) |
| AC5.1 | Chế độ Lyric, Top 30 có "Last Christmas" → nhãn "Mùa lễ" | Chưa (QC) |
| AC5.2 | BbY WOW → nhãn "Không phải tiếng Anh" | Chưa (QC) |

Test tự động: script headless Chrome đọc trang, bấm các nút và so kết quả (không đưa vào repo).

## 6. Kiểm tra giai đoạn 3

- Cú pháp JavaScript: `new Function(...)` cho cả hai khối script — **OK**.
- Chạy thử headless Chrome: không lỗi JavaScript; các kiểm tra AC1.1, AC1.2, AC2.1, AC2.2, AC2.3, AC3.2, AC4.1, AC4.3 — **đạt**.
- Không có bí mật trong code (không có khóa API).
- Không đụng file ngoài `today-song.html` và thư mục `pipeline/today-song-lyric/`.

## Tự review (SA/Dev)

- [x] Mỗi AC có ít nhất một test trong kế hoạch.
- [x] Không có lỗi cú pháp hoặc lỗi JavaScript khi chạy thử.
- [x] Đúng prototype ở các chỗ quan trọng; khác biệt được ghi.
- [x] Không có bí mật trong code.
- [x] Không sửa file ngoài phạm vi.
