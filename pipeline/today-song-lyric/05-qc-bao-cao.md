# Giai đoạn 4 — QC: báo cáo kiểm thử

**Tính năng:** `today-song-lyric` · **File kiểm:** `today-song.html` (nhánh `dev/today-song-lyric`)
**Đầu vào:** spec [02-ba-spec.md](02-ba-spec.md) · prototype [03-ui-ux.html](03-ui-ux.html) · kế hoạch test mục 5 của [04-sa-dev-giai-phap.md](04-sa-dev-giai-phap.md)
**Phương pháp:** Chrome headless (`--headless=new --virtual-time-budget=8000 --dump-dom`) trên bản sao của trang trong scratchpad, có chèn script kiểm tra cuối body. Script gọi `el.click()` trên nút thật, đọc trạng thái DOM và biến toàn cục (`ENGLISH`, `SONGS`, `topN`, `lyricMode`). Kết quả JSON ghi vào `data-result` trên body. Bộ test: `C:\Users\DHA-TuyetPhan\AppData\Local\Temp\claude\s\901001335144\scratchpad\qc\tests.js` (ghép bằng `build.js`, trang `page\test.html`).
**Số liệu thực tế đo được:** `SONGS` = 120 bài; số bài tiếng Anh sau khi lọc Mỹ/Anh và bỏ trùng `S` = **43** (khớp ví dụ trong AC2.2).

## 1. Kết quả theo AC

| AC | Kết quả | Phương pháp | Bằng chứng |
|---|---|---|---|
| AC1.1 | PASS | Tự động (DOM) | Bấm "Lyric songs": `aria-pressed` lyric=true, today=false; chip Top 10 hiện và pressed; bài hiện thuộc Top 10 (`the end of the world`) |
| AC1.2 | PASS | Tự động (DOM) | Từ Lyric bấm "Nhạc hôm nay": today=true, lyric=false, chip ẩn; Gen 1 lần → hint `Còn 119 / 120 bài…` (pool đúng 120) |
| AC1.3 | PASS | Tự động (DOM, thay cho "kiểm tra bằng mắt" trong kế hoạch) | Lúc tải: today pressed=true, lyric=false, topBox ẩn, `lyricMode=false`, songCard ẩn |
| AC2.1 | PASS | Tự động (DOM) | Top 20 → 20 lần Gen: distinct=20, ngoài Top 20 = 0, hint cuối `Còn 0 / 20…`. Thứ tự gốc: `Choosin' Texas / the cure / Stop The Wedding!`. **Lưu ý diễn giải:** xem mục 4, ghi chú G1 |
| AC2.2 | PASS | Tự động (DOM) | S=43; chip 50 và 100 `disabled=true`; bấm chip khóa không đổi topN (vẫn 20); topHint = `Hiện có 43 bài tiếng Anh. Top lớn hơn chưa mở.` |
| AC2.3 | PASS | Tự động (DOM) | Top 20, Gen 3 lần (hint `Còn 17 / 20…`) → chọn Top 30: hint `Còn 30 / 30…`, Top 30 pressed |
| AC3.1 | PASS | Tự động (thuộc tính link) | `href` = `https://www.youtube.com/results?search_query=Be%20Her%20Ella%20Langley`, giải mã đúng `tên + nghệ sĩ`; `target=_blank`, `rel=noopener`. Không bấm thật (headless không mở tab), nên "trang hiện tại không đổi" không kiểm được trực tiếp, xem mục 3 |
| AC3.2 | PASS | Tự động (thuộc tính link) | Giải mã: `Be Her Ella Langley lyrics`; `target=_blank` |
| AC3.3 | PASS | Tự động, cả 120 bài | Mọi bài giải mã đúng href YouTube và href Lyric: lỗi 0/120. Ví dụ: `Stop%20The%20Wedding!%20Ashe%20lyrics`; `Do%20I%20Wanna%20Know%3F%20Arctic%20Monkeys` (dấu `?` → `%3F`) |
| AC4.1 | PASS | Tự động (DOM) | Top 10, Gen 10 lần: distinct=10/10, ngoài Top 10 = 0, hint cuối `Còn 0 / 10…` |
| AC4.2 | PASS | Tự động (DOM) | Top 10, "Về bài hôm nay": bài = `ENGLISH[8]` (đúng công thức `ngày mod N`); bấm lần 2 cho cùng bài; dateTag `Hôm nay · 31/12/2026` |
| AC4.3 | PASS | Tự động (DOM), đặt `topN=100` bằng state vì UI khóa | S=43, Gen 48 lần: vòng đầu distinct=43/43, tất cả thuộc ENGLISH, không có `undefined`/`NaN`/`null` |
| AC5.1 | PASS | Tự động (DOM), Lyric Top 30 | "Last Christmas" (vị trí 12, trong Top 30) xuất hiện qua Gen: nhãn `Mùa lễ` (span `.tag-season`) |
| AC5.2 | PASS | Tự động (DOM), Lyric Top 30 | "BbY WOW" (vị trí 21, trong Top 30) xuất hiện qua Gen: nhãn `Không phải tiếng Anh`; bài vẫn nằm trong danh sách (không bị loại). Xem G3 về chế độ Nhạc hôm nay |

**Tổng: 14/14 AC PASS, 0 AC FAIL.**

## 2. Trường hợp biên ngoài kế hoạch

| # | Trường hợp | Kết quả | Bằng chứng |
|---|---|---|---|
| E01 | Chip Top N khi đang ở Nhạc hôm nay | PASS (chip ẩn) — có ghi nhận G2 | `topBox` ẩn. Khi bấm chip ẩn bằng lập trình, topN đổi thành 20 và hint `Còn 20 / 20…` hiện dưới thẻ Nhạc hôm nay (pool thực là 120). Người dùng không bấm được phần tử ẩn nên không ảnh hưởng thực tế |
| E02 | Bấm nhanh luân phiên switch (5 lần, kết thúc ở mỗi chế độ) | PASS | Kết thúc Lyric: lyric pressed=true, today=false, chip hiện, bài thuộc Top N. Kết thúc Today: today pressed=true, lyric=false, chip ẩn |
| E03 | Top 10, Gen 25 lần (vượt vòng 10) | PASS | Lỗi 0; mọi bài thuộc Top 10; hint luôn đúng định dạng `Còn k / 10…`; không `undefined` |
| E04 | "Về bài hôm nay" rồi đổi Top 10 → Top 30 | PASS | Bài = `ENGLISH[28]` đúng ngày mod 30; hint `Còn 30 / 30…` |
| E05 | Vào lại Lyric sau khi đã chọn Top 30 | **FAIL** (đối chiếu R3, xem mục 5) | Top 30 → Nhạc hôm nay → Lyric: Top 10 pressed=false, Top 30 pressed=true, topN=30 |
| E06 | Top N > S (topN=100, S=43) với "Về bài hôm nay" và Gen | PASS | Các bài đều thuộc 43 bài tiếng Anh, không `undefined`, không bài trống |
| E07 | Lỗi JavaScript khi tải và thao tác | PASS | `window` error listener (capture): 0 lỗi JS; `exception` = none. Chrome in ra vài dòng ERROR về registry (`external_registry_loader_win`) là nhiễu của trình duyệt, không phải lỗi trang |

## 3. Không kiểm được (và lý do)

- **Giọng đọc / phát âm:** không thuộc phạm vi MVP (spec: "Chấm phát âm bằng giọng nói" ngoài phạm vi). Không có chức năng đọc để kiểm.
- **Mở tab YouTube thật:** headless không mở tab. AC3.1/AC3.2 chỉ kiểm được `href`, `target="_blank"`, `rel="noopener"` và giải mã query. "Trang hiện tại không đổi" cần kiểm trên trình duyệt thật.
- **Độ tương phản (ghi nhận, không phải AC):** tính theo WCAG từ mã màu trong CSS: chữ trắng trên nút đang chọn `#B4A7E0` (switch "Nhạc hôm nay"/"Lyric songs") = **2.20:1**; chip đang chọn `#9689CB` = **3.12:1**. Cả hai dưới 4.5:1 cho chữ 14px. Chữ phụ `#938DA3` trên nền trắng = 3.19:1. Spec không đặt tiêu chí tương phản nên không tính là FAIL, nhưng cần người duyệt quyết.
- **Hiển thị trên điện thoại thật, cỡ chữ, bố cục:** chỉ kiểm bằng DOM, không chụp màn hình thiết bị thật. Chip có `min-height:44px` trong CSS, nhưng chưa đo trên thiết bị.
- **Bố cục "danh sách":** không kiểm bằng mắt (xem G1).
- **Trình đọc màn hình:** chưa kiểm. Lưu ý cấu trúc `<a><button>` lồng nhau (xem G4).
- **Mạng yếu / không có mạng:** ngoài phạm vi MVP theo spec; không kiểm.

## 4. Ghi chú (không phải FAIL AC, cần BA/Dev xác nhận)

- **G1 — "danh sách" trong AC1.1 và AC2.1:** spec viết "danh sách Top N được hiển thị" và "danh sách có đúng 20 bài". Code (và prototype `03-ui-ux.html`, ghi "Top 10 chọn, có một bài đang hiện") chỉ hiện **một bài mỗi lần**, còn "Gen bài khác" chọn ngẫu nhiên trong Top N. Không có chế độ xem cả danh sách. QC đánh PASS theo cách kế hoạch test đã định, nhưng BA cần xác nhận đây là ý đồ hay cần thêm màn hình danh sách.
- **G2 — chip ẩn vẫn đổi topN khi bấm bằng lập trình:** handler của chip không kiểm tra `lyricMode`. Người dùng không bấm được nên mức độ thấp. Hint `Còn 20 / 20…` hiện dưới thẻ Nhạc hôm nay là sai nghĩa.
- **G3 — nhãn chỉ hiện ở Lyric songs:** OBS-today-label: ở Nhạc hôm nay, "Last Christmas" và "BbY WOW" hiển thị **không có nhãn**. AC5.1 viết "Given bài nhạc Giáng sinh trong danh sách"; nếu đọc theo nghĩa rộng (mọi chế độ), đây là chưa đạt. QC theo kế hoạch test (Lyric Top 30) nên PASS. Cần BA chốt.
- **G4 — HTML:** `<a>` bọc `<button>` là nội dung tương tác lồng nhau (không hợp lệ theo HTML). Trình duyệt vẫn mở link, nhưng có thể gây lỗi với trình đọc màn hình và bàn phím. Nên đổi thành `<a class="...">` có style nút.
- **G5 — nhãn nút:** spec R6 ghi "📝 Xem lời", code ghi "📝 Xem lời (tìm trên YouTube)". Không ảnh hưởng chức năng.
- **G6 — ký tự `!` không được mã hóa:** `encodeURIComponent` giữ nguyên `!`, nên `Stop%20The%20Wedding!%20Ashe`. URL vẫn hợp lệ và YouTube vẫn tìm đúng; ghi nhận, không phải lỗi.
- **G7 — thông báo "Chưa có bài tiếng Anh" không có trong code** (grep không thấy chuỗi này). Spec "Trường hợp biên" yêu cầu khi dữ liệu rỗng. Dữ liệu hiện tại có 43 bài nên không kích hoạt được, nhưng nhánh này chưa được cài.

## 5. Lệch quy tắc R3 (không phải AC, nhưng R3 ghi rõ)

- **R3:** "Mặc định khi mở chế độ là Top 10."
- **Kết quả:** code giữ topN giữa các lần vào chế độ Lyric (E05: chọn Top 30, quay về Nhạc hôm nay, vào lại Lyric → Top 30 vẫn được chọn).
- **Cách đọc QC đã dùng:** "khi mở chế độ" = mỗi lần chuyển vào Lyric songs. Nếu BA chốt cách đọc khác ("chỉ lần đầu mở trang") thì E05 là PASS.
- **Bước tái hiện:** mở trang → bấm "Lyric songs" → bấm chip "Top 30" → bấm "Nhạc hôm nay" → bấm "Lyric songs" → chip Top 10 không được chọn, Top 30 vẫn pressed.

## 6. Kết luận QC

- **AC:** 14 PASS / 0 FAIL.
- **Quy tắc R3 (vào lại Lyric → Top 10):** FAIL theo cách đọc của QC. Cần Dev sửa hoặc BA xác nhận cách đọc.
- **Lỗi JavaScript:** không có.
- **Kết luận giai đoạn QC: FAIL (có điều kiện).** Lý do: một quy tắc R3 không đạt. Nếu BA xác nhận cách đọc "chỉ lần đầu mở trang" thì kết luận là **PASS**. Các ghi nhận G1–G7 nên được BA/Dev xem trước khi merge, nhưng không chặn.

## 7. Tự review (QC)

- [x] Mỗi AC đã có PASS/FAIL kèm bằng chứng DOM hoặc thuộc tính.
- [x] AC không kiểm được tự động đã ghi rõ phương pháp (AC1.3 kiểm bằng DOM; AC3.1 và AC3.2 kiểm bằng thuộc tính link).
- [x] Có ≥3 trường hợp biên ngoài kế hoạch (E01–E06).
- [x] Có mục "Không kiểm được" với lý do.
- [x] Đã kiểm lỗi JavaScript khi tải trang (E07).
- [x] Với mỗi FAIL có bước tái hiện (mục 5).
- [x] Không sửa `today-song.html` và không sửa code. Chỉ tạo báo cáo này và file test tạm trong scratchpad.
- [x] Không đọc phần kết luận của Dev trong `04-sa-dev-giai-phap.md` (chỉ đọc mục 5).
- [ ] Đã kiểm trên thiết bị di động thật (không làm được trong môi trường này).
- [ ] Đã kiểm bằng trình đọc màn hình (không làm được trong môi trường này).

## Chạy lại sau khi sửa (vòng 2)

Sửa theo lỗi E05 / R3 và G2:
- Vào lại chế độ Lyric songs luôn reset Top N về 10 (R3 đọc là "mỗi lần mở chế độ").
- Chip Top N bị bỏ qua khi đang ở chế độ Nhạc hôm nay (G2).
- Sửa lỗi trong bộ test (không phải lỗi sản phẩm): AC5.2 chạy sau AC5.1 nên vòng ngẫu nhiên còn dư; thêm bước chọn lại Top 30 trước AC5.2.

Kết quả chạy lại: **14/14 AC PASS, 0 lỗi JavaScript**, các trường hợp biên E01–E07 PASS.

Còn ghi nhận, chưa sửa: G1 (một bài mỗi lần thay vì danh sách), G3 (nhãn chỉ ở Lyric songs), G4 (`<a>` bọc `<button>`, đã có sẵn ở trang này từ trước), G7 (chuỗi "Chưa có bài tiếng Anh" chưa có trong code), độ tương phản nút (dưới 4.5:1).

**Kết luận QC (vòng 2): PASS.** Chờ BA xác nhận G1, G3, G7.
