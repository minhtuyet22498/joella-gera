# Ôn từ hay sai — Giải pháp kỹ thuật (SA/Dev)

> Viết cho: người review và người đọc lại code sau này.

## Cách làm đề xuất

Tái sử dụng luồng thẻ có sẵn trong `hsk-ai-tutor.html`:
- `wrongWords()` lọc các thẻ đã học có `wrong >= 1`, sắp giảm dần theo `wrong`, lấy tối đa 10.
- `startWrong()` tạo phiên mới với hàng đợi đó, dùng đúng cấu trúc `sess` của `startSess()`, rồi gọi `render()`.
- `wrongHtml()` vẽ nút ở trang Học: có thẻ sai thì hiện "Ôn N từ hay sai", không có thì nút vô hiệu "Chưa có từ hay sai".

Thay đổi chỉ nằm trong `hsk-ai-tutor.html`, khoảng 20 dòng.

### Phương án thay thế

1. **Thêm tham số `list` cho `startSess(extra, list)`.** Bị loại: phải sửa chữ ký hàm đang được dùng ở nhiều nơi. Tạo `startWrong()` riêng gọn hơn, không ảnh hưởng luồng cũ.
2. **Thêm tab riêng "Ôn sai".** Bị loại: tăng số tab trong thanh điều hướng vốn đã có 6 tab, trong khi đây chỉ là một phần của việc học hằng ngày.

## Dữ liệu

Không thêm trường mới. Dùng `S.cards[id].wrong` đã có, được tăng ở `rate(0)`.

## Phụ thuộc và rủi ro

| Rủi ro | Xử lý |
|---|---|
| Không có thẻ sai | `wrongHtml()` trả về nút vô hiệu, `startWrong()` có kiểm tra và báo bằng toast |
| `S.cards[id]` không tồn tại | `wrongWords()` lọc `S.cards[w.id] &&` trước khi đọc `wrong` |
| Phiên ôn làm đổi lịch ôn | Chủ ý: dùng `rate()` như mọi lượt học; đã ghi trong spec AC1.3 |
| Không có mạng | Không ảnh hưởng, không gọi mạng |

## Kế hoạch test (dựa trên AC)

| Test | AC | Cách kiểm tra |
|---|---|---|
| T1 | AC1.2 | Không có thẻ sai → nút vô hiệu, nhãn "Chưa có từ hay sai" |
| T2 | AC1.1 | Có 4 thẻ sai → nhãn "Ôn 4 từ hay sai", bấm vào, `sess.q.length` đúng |
| T3 | AC1.1 | Thẻ đầu tiên là thẻ có `wrong` cao nhất |
| T4 | AC1.3 | Chấm "Nhớ rồi" trong phiên → XP tăng 3 |
| T5 | AC1.4 | Bấm Dừng → `sess` là null, trang Học hiện |
| T6 | AC1.5 | Sau phiên, `wrong` của thẻ không đổi |

Kiểm tra độc lập được giao cho QC (sub-agent riêng), không dùng bộ test này.

## Kết quả tự kiểm

- Cú pháp và chạy thử headless Chrome: 8/8 kiểm tra đạt (T1–T6 và kiểm tra không có lỗi JavaScript).
- Hồi quy: 6 tab HSK chạy không lỗi JavaScript.
- Git: thay đổi chưa commit; nhánh `dev/on-tu-hay-sai` chưa tạo (xem `trang-thai.md`).
