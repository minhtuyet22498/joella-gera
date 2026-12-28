# QC báo cáo — Ôn từ hay sai

- Spec: `pipeline/on-tu-hay-sai/02-ba-spec.md`
- App kiểm: `hsk-ai-tutor.html` (chỉ đọc, không sửa file nào trong repo)
- Cách test: puppeteer-core + Chrome headless (`--no-sandbox`), mở bằng `file:///`, ghi `localStorage['hsk-ai-tutor-v1']` để tạo dữ liệu, thao tác bằng click và phím thật. Mỗi kịch bản được tải lại trang sau khi ghi dữ liệu.
- Script test (ở scratchpad, không nằm trong repo): `C:\Users\DHA-TuyetPhan\AppData\Local\Temp\claude\s\022174142269\scratchpad\qc-wrong.js`
- Kết quả: **36 kiểm tra — 35 PASS, 1 FAIL**. Lỗi duy nhất (EDGE-8b) do code có sẵn, không phải phần tính năng mới.

## 1. Bảng kết quả

### Acceptance Criteria

| Mã | Nội dung | Kết quả | Bằng chứng (giá trị đo được) |
|---|---|---|---|
| AC1.1a | Nút hiện đúng số thẻ sai, bấm được | PASS | Nút "Ôn 3 từ hay sai", `disabled=false` (có 3 thẻ wrong ≥1) |
| AC1.1b | Phiên có đúng N thẻ, thẻ đầu là thẻ sai nhiều nhất | PASS | wrong: W5=1, W2=3, W9=2 → `sess.q` = [W2, W9, W5] |
| AC1.1c | Bộ đếm phiên | PASS | Hiển thị "1/3" |
| AC1.1d | Nút nằm trong cùng khung với "Hôm nay học gì?" (Q3) | PASS | `closest('section.panel')` chứa h1 "Hôm nay học gì?" |
| AC1.1e | Phiên ôn không cộng vào newLog | PASS | `newLog={}` sau khi bắt đầu phiên |
| AC1.2a | Không có thẻ sai: nút "Chưa có từ hay sai", disabled | PASS | Text đúng, `disabled=true` |
| AC1.2b | Bấm nút disabled không mở phiên | PASS | `sess=null` |
| AC1.3a | Nhớ rồi trong phiên ôn: XP +3 | PASS | XP 0 → 3 |
| AC1.3b | Nhớ rồi: box 2→3, due = hôm nay+4, wrong giữ nguyên | PASS | `{box:3, due:t+4, wrong:1}`, t=20815 |
| AC1.3c | Kết thúc phiên 1 thẻ | PASS | "1 lượt thẻ, +3 XP" |
| AC1.3d | So với lượt học thường cùng thẻ (đối chiếu) | PASS | Cùng XP +3, box 3, due +4, wrong 1 |
| AC1.3e | Hơi khó trong phiên ôn: XP +2, box giữ 2, due +2 | PASS | `{box:2, due:t+2, wrong:1}`, XP +2 |
| AC1.4a | Dừng: phiên kết thúc, về trang Học | PASS | `sess=null`, tab=learn, #view có "Hôm nay học gì?" |
| AC1.4b | Dừng không đổi XP và wrong | PASS | XP=0, wrong=1 và 2 như ban đầu |
| AC1.4c | Sau Dừng, nút còn và bấm lại được | PASS | "Ôn 2 từ hay sai", `disabled=false` |
| AC1.5a | Nhớ rồi cả phiên: wrong không đổi | PASS | W9=5, W2=2 trước và sau |
| AC1.5b | Kết thúc phiên 2 thẻ: +6 XP, lịch ôn mới | PASS | "2 lượt thẻ, +6 XP"; due > hôm nay cho cả hai |

### Trường hợp biên (tự thêm)

| Mã | Nội dung | Kết quả | Bằng chứng |
|---|---|---|---|
| EDGE-1 | 13 thẻ sai: nút và phiên chỉ lấy 10 | PASS | Nút "Ôn 10 từ hay sai"; phiên len=10, là wrong 13..4 (bỏ wrong 1,2,3) |
| EDGE-2 | Cùng số lần sai: giữ thứ tự WORDS | PASS | wrong: W90=5; W40,W10,W25=2; W60=1 → [W90, W10, W25, W40, W60] |
| EDGE-3 | Thẻ wrong=0 và thẻ lạ (id không có trong WORDS) không được tính | PASS | Nút disabled "Chưa có từ hay sai" |
| EDGE-4a–e | "Chưa nhớ" trong phiên ôn | PASS | Lần 1: wrong 2→3, thẻ được xếp lại cuối hàng đợi, XP +1, box=0, due=hôm nay. Thẻ thứ 2: wrong 1→2, cũng vào hàng đợi (len 4). Bấm "Chưa nhớ" lần nữa trên thẻ đã xếp lại: wrong tăng (4) nhưng không thêm vào hàng đợi (len vẫn 4). Kết thúc: wrong A=4, B=3, +4 XP, "4 lượt thẻ, +4 XP" |
| EDGE-5 | Phiên ôn không tăng hạn mức thẻ mới | PASS | newLog[hôm nay] = 2 trước và sau |
| EDGE-6a | Phím 1 trước khi lật không chấm | PASS | sess.i vẫn 0 |
| EDGE-6b | Phím 3 sau khi lật = Nhớ rồi | PASS | XP +3, wrong giữ 1 |
| EDGE-7a–c | Tải lại trang: nút còn, wrong được lưu, thứ tự phiên đúng | PASS | Nút "Ôn 2 từ hay sai"; wrong W9 = 6 sau "Chưa nhớ" trước khi reload; phiên mới [W9, W2] |
| EDGE-8a | localStorage là JSON hỏng | PASS | Trang Học vẫn render; nút "Chưa có từ hay sai" disabled; không có lỗi JS |
| EDGE-8b | Mục thẻ là `null` trong `cards` (`{"cards":{"好":null}}`) | **FAIL** | Trang Học trắng (`#view` rỗng), không có nút. Lỗi: `Cannot read properties of null (reading 'box')` tại dòng 623 |

### FAIL — EDGE-8b (mức thấp, nguyên nhân ở code có sẵn)

- Các bước tái hiện:
  1. Mở app, bảo đảm có một từ trong WORDS (ví dụ `好`).
  2. Trong console, đặt `localStorage.setItem('hsk-ai-tutor-v1', JSON.stringify({cards:{'好': null}}))`.
  3. Tải lại trang.
  4. Kết quả: `#view` rỗng, không hiện trang Học. Pageerror: `Cannot read properties of null (reading 'box')` tại dòng 623.
- Nguyên nhân: dòng 623 `const mastered=()=>Object.values(S.cards).filter(c=>c.box>=3).length;` có sẵn trong HEAD (`git show HEAD:hsk-ai-tutor.html`), không do thay đổi của tính năng này. Hàm `wrongWords()` mới (dòng 730) xử lý `null` đúng (`S.cards[w.id]&&...`).
- Mức độ: thấp. Chỉ xảy ra khi dữ liệu localStorage bị sửa tay sai cấu trúc. Dữ liệu bình thường không gặp lỗi này.

## 2. Trường hợp biên đã thử

Ngoài AC, đã thử 11 nhóm biên: hơn 10 thẻ sai (chỉ lấy 10); cùng số lần sai (giữ thứ tự WORDS); không có thẻ / thẻ wrong=0 / thẻ lạ; "Chưa nhớ" trong phiên ôn (xếp lại hàng đợi một lần, số sai tăng đúng, không tăng hàng đợi lần hai); "Hơi khó" trong phiên ôn; Dừng giữa phiên; phím 1/3 trước và sau khi lật; hạn mức thẻ mới (newLog) khi phiên ôn; tải lại trang; localStorage JSON hỏng; thẻ `null`.

Lỗi JS (pageerror/console error) được ghi suốt quá trình. Ngoài EDGE-8b, không có lỗi JS nào trong các luồng tính năng.

## 3. Những gì không kiểm được và lý do

- Giọng đọc (`speakSeq`, khi lật thẻ): chỉ xác nhận không có lỗi JS trong headless. Không nghe được giọng thật.
- Micro/luyện nói: không thuộc phạm vi tính năng này.
- So sánh giao diện với prototype `03-ui-ux.html`: chưa so sánh thị giác. Chỉ kiểm vị trí nút qua DOM (Q3). Chưa kiểm bố cục trên màn hình hẹp hay mobile.
- Chưa đo thời gian thao tác (chỉ tiêu "tối đa 1 thao tác" được kiểm bằng cách: nút nằm ở trang Học và bấm một lần là vào phiên).

## 4. Ghi chú (không tính là FAIL)

- Phiên có thể vượt 10 thẻ hiển thị: khi "Chưa nhớ" thì thẻ được xếp lại vào hàng đợi (hành vi giống lượt học thường). Ví dụ 10 thẻ, bấm "Chưa nhớ" 2 lần thì bộ đếm là x/12. AC1.1 chỉ yêu cầu số thẻ khi bắt đầu ≤ 10, nên đạt. Nếu muốn giới hạn tổng số lượt trong phiên, đây là quyết định sản phẩm cần BA xác nhận.
- `load()` khi JSON hỏng sẽ trả về trạng thái mới. Lần `save()` kế tiếp sẽ ghi đè dữ liệu hỏng trong localStorage. Hành vi có sẵn, không liên quan tính năng này.

## 5. Kết luận

**Có FAIL (1/36).** Toàn bộ AC1.1 – AC1.5 đều PASS. Lỗi duy nhất (EDGE-8b) là trường hợp localStorage bị sửa tay, nguyên nhân ở `mastered()` có sẵn, không phải tính năng "Ôn từ hay sai". Tính năng mới không có lỗi JS trong các luồng kiểm.
