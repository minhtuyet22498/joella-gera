# Giai đoạn 1 — BA: spec

**Tính năng:** `today-song-lyric` · **File:** `today-song.html` · **Nguồn đầu vào:** [01-ba-nhu-cau.md](01-ba-nhu-cau.md)

## Mục tiêu và chỉ số

- **Mục tiêu:** người học tiếng Anh có một danh sách bài hát tiếng Anh có lời, chọn nhanh, nghe và hát theo để luyện nói.
- **Chỉ số (đo được):**
  - Switch chuyển được hai chế độ; trạng thái đang chọn hiển thị rõ (`aria-pressed`).
  - Trong chế độ Lyric songs, danh sách không chứa bài không phải tiếng Anh (theo nhãn đã duyệt).
  - Với mỗi lựa chọn Top N, số bài hiển thị bằng N nếu có đủ, hoặc bằng số bài có sẵn kèm thông báo.

## Quy tắc nghiệp vụ

- **R1.** Chế độ mặc định khi mở trang là "Nhạc hôm nay" (hành vi hiện tại, không đổi).
- **R2.** Chế độ "Lyric songs" dùng danh sách con gồm các bài có nhãn tiếng Anh (nhóm Mỹ và Anh, đã bỏ trùng), giữ thứ tự xếp hạng.
- **R3.** Lựa chọn Top N có N ∈ {10, 20, 30, 50, 100}. Nếu số bài có sẵn `S` < N, lựa chọn N bị khóa và hiện nhãn "Hiện có S bài tiếng Anh". Lựa chọn còn lại vẫn dùng được. Mặc định khi mở chế độ là Top 10.
- **R4.** Trong chế độ Lyric songs, "Về bài hôm nay" chọn bài theo `ngày mod N` trên danh sách đã chọn Top N; "Gen bài khác" chọn ngẫu nhiên không lặp trong vòng, như hiện tại, trên danh sách đã chọn Top N.
- **R5.** Đổi Top N làm reset vòng ngẫu nhiên.
- **R6.** Mỗi bài có liên kết "▶ Nghe trên YouTube" (như hiện tại) và liên kết "📝 Xem lời" mở kết quả tìm kiếm `<tên bài> <nghệ sĩ> lyrics` trên YouTube, mở tab mới.
- **R7.** Trang không lưu hay hiển thị toàn bộ lời bài hát.
- **R8.** Nhãn "Mùa lễ" gắn cho bài nhạc Giáng sinh; nhãn "Không phải tiếng Anh" gắn cho bài cần kiểm tra lại. Nhãn chỉ hiển thị, không loại bài khỏi danh sách.
- **R9.** Chế độ được nhớ trong phiên (không lưu lâu dài) — đề xuất mặc định, để người duyệt xác nhận.

## User stories và Acceptance Criteria

### US1 — Chuyển chế độ
*Là người học, tôi muốn chuyển giữa "Nhạc hôm nay" và "Lyric songs" bằng một switch, để chọn đúng loại bài luyện.*

- **AC1.1.** Given trang đang ở chế độ mặc định, When tôi bấm switch "Lyric songs", Then switch chuyển sang trạng thái "Lyric songs" (`aria-pressed="true"`) và danh sách Top N được hiển thị.
- **AC1.2.** Given đang ở chế độ Lyric songs, When tôi bấm switch "Nhạc hôm nay", Then quay lại danh sách 120 bài hiện tại và hành vi cũ không đổi.
- **AC1.3.** Given tôi mở trang lần đầu, Then chế độ "Nhạc hôm nay" được chọn mặc định.

### US2 — Chọn Top N
*Là người học, tôi muốn chọn Top 10/20/30/50/100 bài tiếng Anh, để chọn độ dài danh sách phù hợp.*

- **AC2.1.** Given chế độ Lyric songs, When tôi chọn Top 20, Then danh sách có đúng 20 bài theo thứ tự xếp hạng.
- **AC2.2.** Given hiện có 43 bài tiếng Anh, When tôi chọn Top 50, Then lựa chọn Top 50 bị khóa và hiện "Hiện có 43 bài tiếng Anh"; không thay đổi danh sách.
- **AC2.3.** Given tôi chọn Top N khác với Top N đang dùng, Then vòng ngẫu nhiên được reset và hiện "Còn N / N bài chưa lặp" theo N mới.

### US3 — Nghe và xem lời
*Là người học, tôi muốn nghe và xem lời của từng bài, để hát theo.*

- **AC3.1.** Given một bài đang hiện, When tôi bấm "▶ Nghe trên YouTube", Then mở tab mới tới kết quả tìm kiếm `tên bài + nghệ sĩ` và trang hiện tại không đổi.
- **AC3.2.** Given một bài đang hiện, When tôi bấm "📝 Xem lời", Then mở tab mới tới kết quả tìm kiếm `tên bài nghệ sĩ lyrics`.
- **AC3.3.** Given bài có chứa ký tự đặc biệt (ví dụ "Stop The Wedding!", "Do I Wanna Know?"), When tôi bấm một trong hai nút, Then đường dẫn được mã hóa đúng và không lỗi.

### US4 — Gen bài trong danh sách đã chọn
*Là người học, tôi muốn gen bài khác và về bài hôm nay trong danh sách đã chọn, để luyện nhiều bài.*

- **AC4.1.** Given chế độ Lyric songs với Top 10, When tôi bấm "Gen bài khác" 10 lần, Then mỗi lần hiện một bài khác nhau trong 10 bài, không lặp trong vòng.
- **AC4.2.** Given chế độ Lyric songs, When tôi bấm "Về bài hôm nay", Then bài hiện ra là bài theo ngày trong danh sách Top N đã chọn (cùng ngày cho cùng bài).
- **AC4.3.** Given chế độ Lyric songs với Top N có S < N, Then chỉ dùng S bài có sẵn (không hiện bài trống).

### US5 — Nhãn bài
*Là người học, tôi muốn thấy bài là nhạc mùa lễ hoặc không phải tiếng Anh, để tự quyết định có luyện bài đó hay không.*

- **AC5.1.** Given bài nhạc Giáng sinh trong danh sách, Then thẻ bài hiển thị nhãn "Mùa lễ".
- **AC5.2.** Given bài được đánh dấu "Không phải tiếng Anh", Then thẻ hiển thị nhãn đó và bài vẫn nằm trong danh sách.

## Trường hợp biên

- Chọn Top N khi danh sách có ít bài hơn N: xem R3.
- Bấm switch nhanh liên tiếp: trạng thái cuối cùng phải đúng với nút đang được chọn.
- Không có kết nối mạng: nút YouTube vẫn mở tab, lỗi tải là của trình duyệt (không xử lý trong MVP).
- Dữ liệu rỗng (không có bài nào tiếng Anh): hiện thông báo "Chưa có bài tiếng Anh" thay vì danh sách trống.

## Ngoài phạm vi

- Chấm phát âm bằng giọng nói.
- Hiển thị lời bài hát đầy đủ trên trang.
- Bản dịch lời, từ vựng, quiz.
- Tài khoản người dùng, lưu tiến độ, analytics.
- Tự động cập nhật bảng xếp hạng.
- Bổ sung danh sách để đủ Top 50/100 (chờ nguồn, xem câu hỏi mở 1).

## Câu hỏi mở (có đề xuất mặc định)

1. **Nguồn để đủ Top 50 và Top 100?** Mặc định: chưa làm; khóa lựa chọn theo R3. Cần người quyết nguồn (bảng xếp hạng tiếng Anh khác, hoặc danh sách biên soạn).
2. **Thứ tự nhóm có phải thứ hạng?** Mặc định: đúng; người dùng xác nhận.
3. **Nhãn "Không phải tiếng Anh" áp cho những bài nào?** Mặc định: chỉ "BbY WOW" (KAROL G) cho đến khi kiểm tra lại.
4. **Có hiện nhãn "Mùa lễ" khi ngoài mùa lễ không?** Mặc định: có, luôn hiện nhãn.
5. **Nhớ chế độ giữa các lần mở trang?** Mặc định: không nhớ (luôn mở "Nhạc hôm nay"), đúng R1.
6. **Ngưỡng "tối đa 2 bài mỗi nghệ sĩ trong Top 20"** có áp dụng không? Mặc định: không áp dụng trong MVP, chỉ là đề xuất trong 01.

## Tự review (BA)

- [x] Mỗi story có ít nhất 2 AC, có đường đúng và đường biên/lỗi (US1: 3 AC; US2: 3; US3: 3; US4: 3; US5: 2 — đường biên có ở AC2.2, AC4.3).
- [x] AC đều quan sát được (trạng thái switch, số bài, mở tab mới, nhãn hiển thị).
- [x] Mỗi câu hỏi mở có đề xuất mặc định.
- [x] Không có từ mơ hồ không đo được.
- [x] Ngoài phạm vi được ghi rõ.
