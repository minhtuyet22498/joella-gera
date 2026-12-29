# Joella Insight — Bộ chuẩn thiết kế

> Áp dụng cho trang chính và tất cả app. Mỗi app vẫn là một file HTML duy nhất, nên các giá trị dưới đây được khai báo lại trong `:root` của từng app.

## Font

| Vai trò | Font | Ghi chú |
|---|---|---|
| Tiêu đề, giao diện, nội dung | **Nunito** (400, 500, 600, 700, 800) | Hỗ trợ đầy đủ tiếng Việt, kiểu tròn mềm, khớp linh vật |
| Chữ Hán | Noto Serif SC (500, 700) | Chỉ dùng ở HSK AI Tutor |
| Mã, số liệu kỹ thuật | `ui-monospace, Menlo, Consolas, monospace` | Dùng hạn chế |

## Màu

| Token | Giá trị | Dùng cho |
|---|---|---|
| `--bg` | `#F4F3F0` | Nền trang (ban ngày) |
| `--surface` | `#FFFFFF` | Thẻ, ô nhập |
| `--ink` | `#2B2724` | Chữ chính |
| `--ink-soft` | `#6B665D` | Chữ phụ, mô tả |
| `--line` | `#E3DFD6` | Viền |
| `--primary` | `#B4530F` | Nút chính, liên kết, trạng thái đang chọn |
| `--primary-soft` | `#FBE6D6` | Nền nhấn nhẹ |
| `--success` | `#2E7D5B` | Đúng, hoàn thành |
| `--danger` | `#A3261F` | Lỗi, xóa, quá hạn |
| `--warn` | `#8A5A00` | Cảnh báo nhẹ |

Chế độ ban đêm: nền `#161A20`, thẻ `#1E242D`, chữ `#EDEAE4`, viền `#2E3540`. Không đặt hoa nền ở chế độ ban đêm.

## Hình và nền

- **Linh vật:** mèo Pusheen (`icons/mascot.svg`), đặt ở đầu trang chính và đầu các app.
- **Icon app:** cùng đầu mèo Pusheen, kèm đạo cụ riêng của từng app (`icons/<tên-app>.svg`).
- **Nền hoa hướng dương:** `icons/deco.svg`, lặp 240 px, dùng ban ngày; ban đêm không dùng.

## Hình dạng và khoảng cách

- Bo góc thẻ 14–18 px, nút 12 px, nhãn và chip dạng viên (999 px).
- Không đổ bóng nặng; dùng viền `--line` 1 px.
- Vùng bấm tối thiểu 44 px.

## Quy tắc

1. Chỉ dùng token, không viết mã màu cứng trong giao diện mới.
2. Một màu nhấn duy nhất (`--primary`) cho hành động chính trong mọi app.
3. Chữ trên nền tối luôn trắng hoặc `#FFFFFF`; kiểm tra tương phản tối thiểu 4.5:1 cho chữ thường.
4. Mỗi app giữ tên, icon và đạo cụ riêng để dễ phân biệt.
