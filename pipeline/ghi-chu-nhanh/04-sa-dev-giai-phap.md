# Ghi chú nhanh — Giải pháp kỹ thuật (SA/Dev)

> Viết cho: người code và người review. Mô tả cách làm, dữ liệu, rủi ro và kế hoạch test.

## Cách làm đề xuất

Một file HTML duy nhất `ghi-chu-nhanh.html` ở gốc repo, cùng kiểu với các app khác: JavaScript thuần, CSS trong file, không thư viện ngoài, không cần mạng.

**Lý do:** spec không có đồng bộ hay tài khoản, nên không cần máy chủ. File tĩnh chạy được trên GitHub Pages như các app khác.

### Phương án thay thế

1. **Dùng framework (React/Vue) có build.** Bị loại: thêm bước build và phụ thuộc, không cần thiết cho một trang.
2. **Lưu trong IndexedDB.** Bị loại cho lần này: localStorage đủ cho 1000 ghi chú (vài trăm KB), API đơn giản hơn. Nếu sau này vượt giới hạn ~5 MB, chuyển sang IndexedDB.

## Dữ liệu

- **Khóa:** `ghi-chu-nhanh-v1` trong localStorage.
- **Cấu trúc một ghi chú:**
  ```json
  { "id": "n1719…", "text": "Mua pin AA #việc", "tags": ["việc"], "created": 1719000000000, "updated": 1719000000000 }
  ```
- **Danh sách:** mảng các ghi chú, sắp theo `created` giảm dần khi hiển thị.
- **Đọc:** `JSON.parse` trong try/catch. Dữ liệu không phải mảng, hoặc phần tử thiếu `id`/`text`, bị bỏ qua. Không làm trang lỗi (AC5.2).
- **Ghi:** `localStorage.setItem` trong try/catch. Nếu lỗi, giữ danh sách trong bộ nhớ và hiện thông báo (AC5.3).

## Quy tắc xử lý

- **Nhãn:** regex `/#([\p{L}\p{N}_-]+)/gu` trên nội dung. Chuyển thành chữ thường, bỏ trùng, giữ tối đa 10 nhãn đầu. Nếu vượt 10, hiện "Chỉ giữ 10 nhãn đầu" (Q5).
- **Tìm kiếm:** chuẩn hóa `text.normalize('NFD').replace(/\p{M}/gu, '').toLowerCase()` ở cả từ khóa và nội dung, rồi kiểm tra `includes`. Nhờ vậy "ban" khớp "bàn".
- **Lọc theo nhãn:** chỉ giữ ghi chú có nhãn đã chọn. Chỉ chọn một nhãn tại một thời điểm, để đơn giản.
- **Kết hợp tìm và lọc:** đều áp dụng cùng lúc (AND).
- **Độ dài:** `text.trim()` trước khi kiểm tra. Rỗng thì không lưu. Trên 500 ký tự thì báo lỗi, không lưu.
- **Hiển thị:** mọi nội dung đi qua `textContent` hoặc hàm escape, không dùng `innerHTML` với dữ liệu người dùng.
- **Hiệu năng:** lọc tuyến tính trên mảng trong bộ nhớ. 1000 ghi chú vẫn dưới 300 ms (kiểm tra trong QC).

## Phụ thuộc và rủi ro

| Rủi ro | Xử lý |
|---|---|
| Trình duyệt chặn localStorage (chế độ riêng tư) | try/catch, thông báo, vẫn dùng được trong phiên |
| Dữ liệu localStorage hỏng | Coi như trống, không ghi đè cho đến khi người dùng lưu ghi chú mới |
| Mất mạng | Không ảnh hưởng, app không gọi mạng |
| Nhiều tab cùng mở | Không xử lý đồng thời; ghi đè theo tab cuối cùng. Ghi nhận là giới hạn đã biết |

## Kế hoạch test (dựa trên AC)

| Test | AC | Cách kiểm tra |
|---|---|---|
| T1 | AC1.1 | Gõ "Mua pin AA", Enter → ghi chú đầu danh sách, ô nhập trống, con trỏ ở ô nhập |
| T2 | AC1.2 | Gõ khoảng trắng, Enter → không tạo ghi chú, ô nhập không đổi |
| T3 | AC1.3 | Dán 501 ký tự, Enter → không lưu, thông báo "Tối đa 500 ký tự" |
| T4 | AC2.1 | Lưu "Mua pin #Việc #gấp" → nội dung giữ nguyên, chip "#việc" và "#gấp" |
| T5 | AC2.2 | Bấm chip nhãn → chỉ ghi chú có nhãn đó; "Bỏ lọc" trả lại đầy đủ |
| T6 | AC2.3 | Lưu ghi chú 11 nhãn → còn 10 nhãn, thông báo |
| T7 | AC3.1 | Tìm "ban" khớp ghi chú chứa "bàn" |
| T8 | AC3.2 | Tìm chuỗi không có → "Không có ghi chú nào khớp" |
| T9 | AC3.3 | Bấm × → danh sách đầy đủ, ô tìm trống |
| T10 | AC4.1 | Sửa "Mua pin AA" → "Mua pin AAA", `created` không đổi |
| T11 | AC4.2 | Sửa rồi Hủy → nội dung cũ |
| T12 | AC4.3 | Bấm Xóa, rồi "Giữ lại" → còn; bấm Xóa, rồi Xóa → mất |
| T13 | AC5.1 | Lưu 2 ghi chú, tải lại → đủ 2, đúng thứ tự |
| T14 | AC5.2 | Đặt localStorage thành chuỗi hỏng, tải lại → trang mở, không lỗi JS |
| T15 | AC5.3 | Giả lập `setItem` ném lỗi → thông báo, ghi chú vẫn hiện |
| E1 | biên | Danh sách rỗng, tìm trên danh sách rỗng |
| E2 | biên | Ký tự đặc biệt `<b>x</b>` → hiện nguyên văn, không thành HTML |
| E3 | biên | Nhãn trùng `#a #A` → một nhãn |
| E4 | biên | 1000 ghi chú, gõ tìm → phản hồi nhanh |

## Tự chạy kiểm tra (trước khi giao QC)

- Cú pháp JavaScript: `node --check` trên phần script.
- Headless Chrome: mở trang, chạy T1–T15 bằng script, bắt lỗi JavaScript.
- Kết quả ghi ở mục "Kết quả tự kiểm" cuối file này.

## Kết quả tự kiểm

_Điền sau khi chạy._
