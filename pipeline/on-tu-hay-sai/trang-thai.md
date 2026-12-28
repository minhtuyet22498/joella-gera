# Ôn từ hay sai — Trạng thái quy trình

| Giai đoạn | Trạng thái | Ghi chú |
|---|---|---|
| 1. BA — nhu cầu và spec | Đạt một phần | Spec và AC đầy đủ. Thiếu nguồn đối thủ: tìm kiếm web bị chặn, chưa xác minh. |
| 2. UI/UX — prototype | Đạt | `03-ui-ux.html` (hai trạng thái nút), `03-ui-ux-ghi-chu.md`. |
| 3. SA/Dev — giải pháp và code | Đạt | `hsk-ai-tutor.html` đã sửa (chưa commit). Kiểm tra tự động 8/8 đạt; 6 tab HSK không lỗi. |
| 4. QC — kiểm thử độc lập | Đạt sau 1 vòng gửi lại | QC (sub-agent riêng): 35/36 PASS. 1 FAIL mức thấp, xem `05-qc-bao-cao.md`. |

## Vòng gửi lại

- **Vòng 1 (QC → SA/Dev):** EDGE-8b — dữ liệu `cards` có mục `null` làm trang Học trắng. Nguyên nhân là hàm `mastered()` có sẵn từ trước, không do tính năng mới.
  - Đã sửa: `c => c && c.box >= 3`.
  - Kiểm tra lại: trường hợp `null` mở được trang; 8/8 kiểm tra tính năng đạt; tab HSK không lỗi.

## Ghi chú cho BA (không phải lỗi)

- Khi bấm "Chưa nhớ", thẻ được xếp lại hàng đợi nên tổng số lượt trong phiên có thể vượt 10 (ví dụ 12). Spec chỉ giới hạn số thẻ lúc bắt đầu, nên đạt AC. Nếu muốn giới hạn tổng lượt, cần bạn quyết định.

## Việc còn lại

- Commit: chưa commit. Nhánh `dev/on-tu-hay-sai` chưa tạo (lệnh tạo nhánh bị chặn ở lần trước).
- Tạo nhánh `dev/on-tu-hay-sai` và commit (cần cho phép tạo nhánh trước; lần trước việc này bị chặn).
- Không push và không merge vào `main` nếu chưa có xác nhận của bạn.
