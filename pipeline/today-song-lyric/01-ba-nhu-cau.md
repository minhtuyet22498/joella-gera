# Giai đoạn 1 — BA: nhu cầu và phân tích

**Tính năng:** `today-song-lyric` — chế độ "Lyric songs" trong trang Today's Song (`today-song.html`).

## 1. Bối cảnh

Trang Today's Song hiện chỉ có một danh sách: bảng xếp hạng Spotify 4 nhóm (Mỹ, Anh, Việt Nam, Trung), 120 bài, bấm để tìm trên YouTube. Người dùng muốn một chế độ thứ hai, tập trung vào **luyện nói tiếng Anh qua bài hát có lời tiếng Anh**: nghe, hát theo, rồi nói lại (impro).

Giữ nguyên chế độ hiện tại. Thêm một switch để chuyển sang chế độ "Lyric songs".

## 2. Người dùng và nhu cầu

- **Ai:** người học tiếng Anh tự học, đã có nền tảng cơ bản đến trung cấp, muốn luyện nói và phát âm bằng nhạc thay vì bài tập khô khan (chính chủ trang là người dùng đầu tiên).
- **Đang làm gì:** tự tìm bài hát yêu thích trên Spotify/YouTube, bật lyric video, hát theo mà không biết bài nào phù hợp để luyện.
- **Điều khiến họ bỏ cuộc:** bài quá nhanh, từ vựng khó, slang và tiếng lóng (UK drill, rap), hoặc không có lời để đọc theo.
- **Nhu cầu cụ thể:** một danh sách ngắn, sắp sẵn, để chọn nhanh một bài mỗi ngày; biết bài đó có lời tiếng Anh; mở được lời và nghe ngay.

## 3. Đối thủ và giải pháp tương tự

| Sản phẩm | Cách giải quyết | Điểm mạnh | Điểm yếu / khoảng trống |
|---|---|---|---|
| [Songlyo: Learn English](https://apps.apple.com/us/app/id6758891458) (iOS) | 500+ bài dành cho người học; luyện phát âm bằng cách đọc lại câu trong bài, chấm từng từ | Có chấm phát âm, nhiều bài | Chỉ iOS, nội dung thương mại, cần cài app |
| [Singit: Learn English](https://apps.apple.com/app/id1550593137) | Bám theo lời, có huấn luyện viên nói AI, dịch từng từ, quiz | Phản hồi tức thì | Nhiều tính năng, nặng với nhu cầu đơn giản |
| [Shadowing Player Plus](https://apps.apple.com/pw/app/shadowing-player-plus/id1517665613) | Phát và ghi âm đúng từng đoạn muốn luyện | Luyện có mục tiêu | Không có bảng bài hát |
| [FluentU — learn English karaoke](https://fluentu.com/blog/english/learn-english-karaoke) | Gợi ý các trang karaoke như Sing King, Sing Snap | Miễn phí, đơn giản | Chỉ là bài viết gợi ý, không có danh sách có chọn lọc |
| [SLIONS (ACM MM 2018)](https://smcnus.comp.nus.edu.sg/archive/pdf/2017-2018/2018_ACMMM18_PaperID1029.pdf) | Hệ thống karaoke có chấm phát âm | Có nghiên cứu | Mẫu 15 người, kết quả sơ bộ |

**Kết luận về khoảng trống:** đa số giải pháp là app riêng có chấm điểm bằng giọng nói. Trang của chúng ta không chấm điểm, nhưng có lợi thế là danh sách bài thật theo bảng xếp hạng, nhẹ (không cài app), và nối thẳng tới YouTube để nghe. Khoảng trống đề xuất: **danh sách bài hát có lời tiếng Anh, có chọn Top N, dễ mở lời và nghe ngay, không cần cài app.** Chấm phát âm nằm ngoài phạm vi MVP.

Lưu ý nguồn: các mô tả app lấy từ trang listing của app, là quảng cáo, chưa xác minh hiệu quả. Nghiên cứu SLIONS có mẫu nhỏ.

## 4. Dữ liệu hiện có (đã kiểm tra trong repo)

- 120 bài = 4 nhóm × 30 bài, thứ tự trong mỗi nhóm được hiểu là thứ hạng (xác nhận cần, xem câu hỏi mở).
- Nhóm **Mỹ** và **Anh** là tiếng Anh; nhóm Việt Nam và Trung thì không.
- Sau khi bỏ trùng (cùng tên + cùng nghệ sĩ) còn **43 bài tiếng Anh duy nhất**.

**Phát hiện quan trọng:** dữ liệu hiện chỉ có 43 bài tiếng Anh, nên **không đủ cho Top 50 và Top 100**. Cần quyết định nguồn bổ sung (xem câu hỏi mở số 1).

Trong 43 bài có khoảng 8 bài nhạc Giáng sinh (ví dụ Last Christmas, Jingle Bell Rock, Fairytale of New York). Một số bài là rap/drill UK nhiều slang (Shotta's., Raindance), không phù hợp để hát theo cho người mới. "BbY WOW" của KAROL G chủ yếu là tiếng Tây Ban Nha, cần kiểm tra lại.

## 5. Tiêu chí chọn bài "dễ hát và phù hợp luyện nói" (đề xuất)

Để BA và người dùng duyệt, không tự quyết:

1. Lời chủ yếu tiếng Anh (không phải tiếng khác).
2. Tốc độ vừa phải, ít slang và tiếng lóng.
3. Có lời công khai để đọc theo (lyric video hoặc trang lời chính thức).
4. Không lặp quá mức trong danh sách (mỗi nghệ sĩ tối đa 2 bài trong Top 20) — đề xuất, cần duyệt.
5. Tránh mùa vụ quá rõ ngoài mùa (nhạc Giáng sinh) — đề xuất, cần duyệt.

Hiện tại dữ liệu không có thông tin tốc độ, độ khó từ vựng hay độ phù hợp giọng hát. Các tiêu chí 1 và 3 kiểm tra được; tiêu chí 2 cần người duyệt đánh giá thủ công.

## 6. Bản quyền và lời bài hát

- Trang **không lưu hay hiển thị toàn bộ lời bài hát** (lời là nội dung có bản quyền).
- Chỉ đưa liên kết tìm kiếm lời và nghe trên YouTube, theo cùng cách trang hiện tại đang làm.
- Nếu muốn hiện lời ngay trên trang, cần nguồn lời có giấy phép — chưa xác minh, để câu hỏi mở.

## 7. Phạm vi MVP đề xuất

- Switch hai chế độ: "Nhạc hôm nay" (giữ nguyên) và "Lyric songs".
- Trong "Lyric songs": chọn Top 10 / 20 / 30 / 50 / 100; nút gen bài khác và về bài hôm nay giữ hành vi như hiện tại, áp dụng trên danh sách đã chọn.
- Mỗi bài có nút nghe/xem lời trên YouTube (như hiện tại) và nút xem lời (tìm kiếm "lyrics").

**Ngoài phạm vi:** chấm phát âm bằng giọng nói, hiển thị lời đầy đủ trên trang, bản dịch, tài khoản người dùng, lưu tiến độ.

## 8. Chỉ số thành công

- Người dùng chuyển sang chế độ Lyric songs ít nhất một lần mỗi phiên (đo bằng nút bấm nếu có analytics; hiện trang không có analytics, nên chỉ kiểm tra được bằng QC và phản hồi người dùng).
- Trong chế độ này, mỗi lần mở danh sách hiển thị đúng số bài đã chọn hoặc số bài có sẵn kèm thông báo.

## Câu hỏi mở (đề xuất mặc định)

1. **Nguồn để có Top 50 và Top 100 tiếng Anh?** Đề xuất mặc định: giai đoạn này chỉ dùng 43 bài hiện có; lựa chọn 50/100 bị khóa và hiện "Hiện có 43 bài tiếng Anh" cho đến khi bổ sung danh sách.
2. **Thứ tự trong nhóm có đúng là thứ hạng không?** Đề xuất mặc định: giả định đúng (dữ liệu được tạo từ bảng xếp hạng Spotify); người dùng xác nhận.
3. **Có loại bài Giáng sinh và bài không phải tiếng Anh khỏi danh sách "dễ hát" không?** Đề xuất mặc định: giữ nguyên, nhưng gắn nhãn "Mùa lễ" và "Không phải tiếng Anh" để người dùng tự chọn; không tự xóa.
4. **Có hiện lời đầy đủ trên trang không?** Đề xuất mặc định: không. Chỉ liên kết tìm lời.
5. **Có cần đánh giá độ khó từ vựng cho từng bài?** Đề xuất mặc định: chưa làm trong MVP.

## Tự review (BA)

- [x] Có đối thủ/giải pháp tương tự kèm nguồn.
- [x] Nêu rõ người dùng, nhu cầu, điều khiến họ bỏ cuộc.
- [x] Đã kiểm tra dữ liệu thực tế trong repo, nêu rõ con số 43 bài và thiếu cho Top 50/100.
- [x] Nêu rõ vấn đề bản quyền lời bài hát.
- [x] Mỗi câu hỏi mở có đề xuất mặc định.
- [x] Ngoài phạm vi được ghi rõ.
