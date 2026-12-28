# Ôn từ hay sai — Nhu cầu và phạm vi

> Viết cho: người phát triển và người dùng (bạn), để hiểu vì sao làm và làm đến đâu.

## Nhu cầu

- **Ai dùng:** người học HSK1 dùng app HSK AI Tutor trên điện thoại hoặc laptop (chủ yếu bạn).
- **Đang gặp gì:** khi học thẻ, một số từ liên tục bị chấm "Chưa nhớ" nhưng chúng nằm rải rác trong lịch ôn, nên khó ôn tập trung vào đúng các từ đó.
- **Làm việc đó bây giờ bằng cách nào:** chờ lịch ôn tự đưa các thẻ đến hạn, hoặc vào tab Thi thử để làm đề (tab này ưu tiên từ hay sai nhưng là một bài thi, không phải ôn nhanh).
- **Điều khiến bỏ cuộc:** phải tìm từ sai bằng tay, hoặc đợi đến khi thẻ quay lại theo lịch.

## Đối thủ và khoảng trống

- **Đối thủ / sản phẩm tương tự:** chưa xác minh. Tìm kiếm web bị chặn trong phiên này, nên chưa có nguồn.
- **Khoảng trống (suy ra từ app hiện tại, chưa đối chiếu thị trường):** app đã đếm số lần sai của từng thẻ, nhưng chưa có lối vào trực tiếp để ôn các thẻ đó.

## Đề xuất phạm vi MVP

- Một nút ở trang Học: "Ôn N từ hay sai", N tối đa 10.
- Nút ôn chạy đúng luồng thẻ hiện có (lật, chấm Chưa nhớ / Hơi khó / Nhớ rồi).
- Nếu không có thẻ nào từng bị sai, nút hiện trạng thái vô hiệu.

## Ngoài MVP

Thống kê theo tuần, chọn số lượng thẻ, lọc theo bài học, đặt lại số lần sai, đồng bộ giữa máy.

## Tự review (BA)

- [x] Mọi story có ít nhất 2 AC và AC kiểm chứng được (xem `02-ba-spec.md`).
- [ ] Có ít nhất một đối thủ hoặc giải pháp tương tự, kèm nguồn. **Chưa đạt:** tìm kiếm web bị chặn.
- [x] Mỗi câu hỏi mở có đề xuất mặc định.
- [x] Không có từ mơ hồ không đo được.
- [x] Ngoài phạm vi được ghi rõ.

**Trạng thái BA:** một mục chưa đạt (nguồn đối thủ), các mục còn lại đạt.
