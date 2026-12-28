# Ôn từ hay sai — Ghi chú thiết kế (UI/UX)

> Viết cho: SA/Dev và người dùng (để duyệt vị trí nút).

## Đối chiếu AC → màn hình

| AC | Màn hình | Ghi chú |
|---|---|---|
| AC1.1 Bắt đầu phiên | Trang Học, khung "Hôm nay học gì?", nút "Ôn N từ hay sai" | Nút nằm ngay dưới nút "Bắt đầu học", cùng khung. |
| AC1.2 Không có thẻ sai | Cùng nút, trạng thái vô hiệu "Chưa có từ hay sai" | Vô hiệu chứ không ẩn, để người dùng biết tính năng có tồn tại. |
| AC1.3 Chấm điểm | Màn thẻ hiện có (Chưa nhớ / Hơi khó / Nhớ rồi) | Không đổi giao diện thẻ. |
| AC1.4 Dừng | Nút "Dừng" hiện có ở đầu phiên | Không đổi. |
| AC1.5 Không đặt lại số sai | Không có màn hình | Hành vi dữ liệu. |

## Quyết định thiết kế

1. **Dùng lại giao diện thẻ hiện có.** Không tạo màn hình mới, để người học không phải học cách dùng lại.
2. **Nút ở trang Học, không ở tab riêng.** Tính năng này là một phần của việc học hằng ngày.
3. **Trạng thái vô hiệu thay vì ẩn nút.** Người học thấy nút và hiểu rằng chưa có từ sai.
4. **Số thẻ cố định 10.** Đơn giản, đủ cho một phiên ngắn.

## Chuỗi văn bản

| Vị trí | Văn bản |
|---|---|
| Nút khi có thẻ sai | Ôn N từ hay sai |
| Nút khi không có thẻ sai | Chưa có từ hay sai |
| Thông báo (nếu bấm lúc không có thẻ) | Chưa có từ nào hay sai. |

## Kiểm tra cơ bản

- Nút dùng cùng kiểu `btn ghost` của app, chiều cao và vùng bấm như các nút khác (đã kiểm tra trong CSS hiện có).
- Không có thao tác không thể hoàn tác: phiên ôn chỉ thêm lượt chấm như lượt học thường.

## Tự review (UI/UX)

- [x] Mọi AC có màn hình hoặc ghi rõ không có màn hình (AC1.5).
- [x] Có trạng thái có thẻ sai, không có thẻ sai.
- [x] Không thêm tính năng ngoài spec.
- [x] Prototype `03-ui-ux.html` có hai trạng thái nút (có thẻ sai / không có thẻ sai). Nút thật trong app được kiểm tra ở giai đoạn QC.
