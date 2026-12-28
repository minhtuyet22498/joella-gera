# Ôn từ hay sai — Spec

> Viết cho: UI/UX và SA/Dev. Mọi AC kiểm chứng được bằng thao tác trên trình duyệt.

## Mục tiêu và chỉ số thành công

| Chỉ số | Ngưỡng |
|---|---|
| Vào được phiên ôn từ hay sai | Tối đa 1 thao tác từ trang Học |
| Số thẻ trong phiên | Tối đa 10, sắp theo số lần sai giảm dần |
| Không làm hỏng dữ liệu hiện có | Lịch ôn và XP của thẻ vẫn tính như lượt học thường |

## Quy tắc nghiệp vụ

- "Từ hay sai" là thẻ đã có trong `S.cards` và có `wrong >= 1`.
- Sắp xếp theo `wrong` giảm dần. Nếu bằng nhau, giữ thứ tự trong `WORDS`.
- Phiên ôn từ hay sai không tính vào giới hạn thẻ mới mỗi ngày (`newLog`).
- Chấm điểm dùng đúng hàm `rate` hiện có: cùng XP, cùng lịch ôn.
- Số lần sai không bị đặt lại khi hoàn thành phiên.

## User story và Acceptance Criteria

### US1 — Ôn nhanh từ hay sai

Là người học, tôi muốn ôn ngay các từ tôi hay quên, để sửa điểm yếu mà không phải chờ lịch ôn.

- **AC1.1 (đường đúng):** Given có ít nhất 1 thẻ đã học có `wrong >= 1`, When tôi bấm "Ôn N từ hay sai" ở trang Học, Then phiên bắt đầu với N thẻ (N ≤ 10), thẻ đầu tiên là thẻ có số lần sai cao nhất.
- **AC1.2 (không có thẻ sai):** Given không có thẻ nào có `wrong >= 1`, Then nút hiện "Chưa có từ hay sai" và không bấm được.
- **AC1.3 (chấm điểm như thường):** Given đang trong phiên ôn, When tôi chấm "Nhớ rồi", Then XP tăng đúng như lượt học thường và thẻ có lịch ôn mới.
- **AC1.4 (thoát):** Given đang trong phiên ôn, When tôi bấm "Dừng", Then quay về trang Học và phiên kết thúc.
- **AC1.5 (không đặt lại số sai):** Given hoàn thành phiên ôn, Then `wrong` của các thẻ không đổi do chính phiên đó (trừ khi chấm "Chưa nhớ" thì tăng thêm 1 như bình thường).

## Ngoài phạm vi

Thống kê theo tuần, chọn số lượng thẻ, lọc theo bài học, đặt lại số lần sai, đồng bộ giữa máy.

## Câu hỏi còn mở

| Mã | Câu hỏi | Đề xuất mặc định |
|---|---|---|
| Q1 | Có cho chọn số thẻ (5/10/20) không? | Không, cố định 10 cho lần này. |
| Q2 | Nếu có ít hơn 10 thẻ sai, có lấy thêm thẻ đúng không? | Không, chỉ lấy thẻ thực sự sai. |
| Q3 | Nút nằm ở đâu trên trang Học? | Dưới phần "Hôm nay học gì?", trong cùng khung. |
