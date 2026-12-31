# Trạng thái pipeline — today-song-lyric

**Nhánh:** `dev/today-song-lyric` (chưa push) · **File đổi:** `today-song.html`

| Giai đoạn | Trạng thái | Vòng | Ghi chú |
|---|---|---|---|
| 1. BA (nhu cầu + spec) | PASS (tự review) | 1 | 43 bài tiếng Anh, thiếu cho Top 50/100; bản quyền lời bài hát |
| 2. UI/UX (prototype + ghi chú) | PASS (tự review) | 1 | Chưa mở headless (prototype không có JS) |
| 3. SA/Dev (code + kiểm tra) | PASS (tự test) | 1 | Headless Chrome: không lỗi JS, các AC tự động đạt |
| 4. QC | PASS sau sửa | 2 | Vòng 1: FAIL do R3 (Top N không reset). Đã sửa, chạy lại 14/14 |

## Câu hỏi mở (chờ người dùng)

1. Nguồn để đủ Top 50 và Top 100 tiếng Anh (hiện 43 bài).
2. Thứ tự trong nhóm có đúng là thứ hạng không.
3. Nhãn "Không phải tiếng Anh" áp cho những bài nào (hiện chỉ BbY WOW).
4. Nhớ chế độ giữa các lần mở trang (mặc định: không).
5. Ngưỡng tối đa 2 bài mỗi nghệ sĩ trong Top 20 (mặc định: không áp dụng).

## Ghi nhận QC cần BA xác nhận

- G1: một bài mỗi lần thay vì danh sách (đúng với code/prototype).
- G3: nhãn Mùa lễ / Không phải tiếng Anh chỉ ở Lyric songs.
- G7: chuỗi "Chưa có bài tiếng Anh" chưa có trong code.

## Việc chưa làm

- Merge vào `main` và push: chờ người dùng đồng ý.
- Độ tương phản nút xanh lá với chữ trắng: đề xuất sửa ở việc sau.
