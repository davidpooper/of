# Review kỹ thuật `company.html` (task C4)

- **Người soát:** Chung (Dev backend)
- **Ngày:** 09/12/2026
- **Đối tượng:** `company.html` (212 dòng, nhánh `yc/1-xay-dung-1-trang-html-gioi-thieu-ve-cong`, commit `54b9540`)
- **Đối chiếu với:** `docs/company-intro/noi-dung.md` (chữ, bảng màu A, NF1–NF9, C1–C12) và `docs/office-intro/data.json` (số liệu)
- **Phạm vi:** chỉ soát và báo cáo. Không sửa `company.html`, `office.html` hay file nào trong `docs/` ngoài file này.

## 0. Giới hạn của lần soát này (đọc trước)

Phiên làm việc của Chung **không có quyền chạy shell**: lệnh terminal bị từ chối (chế độ "don't ask"). Vì vậy:

- **Chưa chạy được** `wc -c`, `git diff main --stat`, `git diff main -- office.html` và trình duyệt headless.
- Hai lệnh `grep` được chạy lại bằng công cụ tìm kiếm ripgrep của IDE, **cùng biểu thức chính quy**. Kết quả ở mục 6.
- Các mục cần trình duyệt (C1 phần console, C4 phần tab Network, C5 hiển thị thực tế, C10 bấm link, NF8) được chấm theo **phân tích tĩnh mã nguồn**. Mục nào chỉ trình duyệt mới xác nhận được thì ghi **Chưa kiểm được**, không ghi Đạt.

## 1. Đối chiếu chữ với `noi-dung.md` (C2, C3)

Cách kiểm: lấy 20 câu/cụm chữ trên trang làm một biểu thức grep, chạy trên **cả hai** file. Kết quả: `noi-dung.md` khớp đủ 20/20, `company.html` cũng khớp 20/20 dòng. Như vậy hai file giống nhau từng byte ở các câu này, gồm dấu `–` (U+2013), dấu `·`, dấu ngoặc kép thẳng `"` và dấu câu cuối câu.

| Vị trí | Dòng `company.html` | Khớp `noi-dung.md` |
|---|---|---|
| `<title>` "Vibe – Giới thiệu công ty" | 6 | dòng 22 ✔ |
| meta description | 7 | dòng 23 ✔ |
| Hero: chữ "V" trang trí, `h1` "Vibe", câu giới thiệu | 152–154 | mục 1 ✔ (không có nút, đúng spec) |
| Về chúng tôi, 3 đoạn | 160–163 | dòng 42, 44, 46 ✔ |
| Sứ mệnh "Làm giàu cho khách hàng, làm giàu cho chính mình." | 168 | dòng 59 ✔ |
| Câu dẫn + 4 thẻ (tiêu đề và nội dung, đúng thứ tự) | 172–190 | dòng 70, 75–78 ✔ |
| Đội ngũ: con số, 3 vai trò, câu dẫn, nhãn link, dòng ngày | 195–204 | dòng 85–92 ✔ |
| Footer | 209 | dòng 105 ✔ |

- **Số section:** `header.hero` → 4 `section` trong `main` (Về chúng tôi, Sứ mệnh, Chúng tôi làm gì, Đội ngũ) → `footer` = **6**, đúng thứ tự. **Không có section Liên hệ.**
- **"Vibe"** xuất hiện ở `<title>`, `h1` và footer. **"Văn phòng Agent"** chỉ có ở dòng 163 (câu giải thích) và 202 (câu dẫn), đúng C3.
- Không có tên khách hàng, số liệu kinh doanh hay thành tích.

## 2. Đối chiếu số liệu với `data.json` (C12)

| Trên trang | `data.json` | Kết quả |
|---|---|---|
| "3 thành viên đang làm việc" (dòng 196) | `status: "active"`: anna, chung, soi = 3. Annie là `retired` | ✔ |
| Anna – BA Lead | `nickname: "Anna"`, `role: "BA Lead"` | ✔ |
| Chung – Dev backend | `nickname: "Chung"`, `role: "Dev backend"` (chữ b thường) | ✔ |
| Sói – Dev Frontend | `nickname: "Sói"`, `role: "Dev Frontend"` (chữ F hoa) | ✔ |
| 09/12/2026 (dòng 204, 209) | `updatedAt: "2026-12-09"` | ✔ |

Grep `engine|autonomy|skills|Annie|hiredAt|<script|<link|src=` trên `company.html`: **không có kết quả**. Trang không đọc `data.json` lúc chạy (không có JS).

## 3. Màu và tương phản (C6, NF4, NF5)

### 3.1. Biến CSS so với bảng A

| Vai trò | Biến | Sáng (dòng 11–18) | Tối (dòng 24–30) | Bảng A |
|---|---|---|---|---|
| Nền trang | `--page` | `#f4f3ed` | `#151d19` | ✔ ✔ |
| Bề mặt | `--surface` | `#fffefa` | `#1e2923` | ✔ ✔ |
| Chữ chính | `--ink` | `#1b2723` | `#f0f2e8` | ✔ ✔ |
| Chữ phụ | `--muted` | `#495951` | `#becbc1` | ✔ ✔ |
| Viền | `--border` | `#c3ccc3` | `#52675a` | ✔ ✔ |
| Nhấn | `--accent` | `#205946` | `#b5e7ca` | ✔ ✔ |
| Nền hero | `--hero` | `#17382f` | `#203f34` | ✔ ✔ |
| Chữ hero | `--hero-ink` | `#f8f6ec` | không định nghĩa lại → `#f8f6ec` | ✔ ✔ |

Dark mode dùng `@media (prefers-color-scheme: dark)` (dòng 21) và có khai báo `color-scheme` cho cả hai chế độ (dòng 10, 23). Giá trị trùng với `office.html` dòng 10–31. Tên biến khác (`--page`/`--paper`, `--border`/`--line`) nhưng không ảnh hưởng gì.

### 3.2. Tương phản tự tính lại (công thức WCAG 2.x, độ chói tương đối sRGB)

Độ chói (L) tính được. Sáng: page 0,8945 · surface 0,9905 · ink 0,0181 · muted 0,0916 · accent 0,0790 · hero 0,0322 · hero-ink 0,9193. Tối: page 0,0111 · surface 0,0198 · ink 0,8786 · muted 0,5751 · accent 0,7124 · hero 0,0411.

| Cặp chữ / nền | Dùng ở | Sáng | Tối |
|---|---|---|---|
| `--ink` / `--page` | thân trang | 13,88:1 | 15,20:1 |
| `--ink` / `--surface` | tiêu đề thẻ | 15,29:1 | 13,30:1 |
| `--muted` / `--page` | `.updated`, footer | **6,67:1** (thấp nhất) | 10,23:1 |
| `--muted` / `--surface` | nội dung thẻ `.steps p` | 7,35:1 | **8,95:1** (thấp nhất) |
| `--accent` / `--page` | link, `.team-count` | 7,32:1 | 12,48:1 |
| `--accent` / `--surface` | câu sứ mệnh, số thứ tự thẻ | 8,07:1 | 10,92:1 |
| `--hero-ink` / `--hero` | chữ hero | 11,80:1 | 10,64:1 |

- Tất cả các cặp đều trên 4,5:1, nên đạt **WCAG AA**. Thực tế đạt cả AAA (7:1), trừ `--muted` trên `--page` ở chế độ sáng.
- **Mức thấp nhất ở chế độ sáng 6,67:1 khớp với số Sói báo.**
- **Ở chế độ tối Chung tính được mức thấp nhất là 8,95:1** (`--muted` trên `--surface`), còn Sói báo 8,69:1. Lệch nhỏ và vẫn theo hướng an toàn nên không phải lỗi. Có thể Sói tính một cặp khác hoặc làm tròn khác.
- Chữ "V" trang trí (`opacity: .07`, `aria-hidden`) không tính tương phản vì không phải nội dung.

## 4. HTML và ngữ nghĩa (C9, NF5)

- ✔ `<!doctype html>`, `<html lang="vi">`, `meta charset="utf-8"`, `meta viewport` (dòng 1–5).
- ✔ Có `header` (150), `main` (158), 4 `section` (159, 166, 171, 194) và `footer` (208).
- ✔ Thứ tự heading: `h1` "Vibe" → 4 `h2` → 4 `h3` chỉ nằm trong section "Chúng tôi làm gì". Không bỏ cấp nào.
- ✔ Chữ "V" có `aria-hidden="true"` (dòng 152). Trình đọc màn hình chỉ đọc "Vibe" từ `h1`.
- ✔ Theo đọc mã thì không thấy thẻ nào sai cú pháp hay lồng sai (`h3`/`p` trong `li` của `ol` là hợp lệ). **Chưa chạy được trình kiểm tra HTML** (W3C validator chạy offline cũng cần shell).
- ✔ Link `a` có màu cho mọi trạng thái (gồm `:visited`) và có `:focus-visible` rõ ràng (dòng 135).

**`<h3 display:inline>` trong `<li>` có `list-style-position: inside` (dòng 113, 123–124):**
- Không gây lỗi đánh số. `ol` vẫn tự đánh 1–4, marker nằm cùng dòng với tiêu đề ("1. Phân tích yêu cầu"), còn `p` là khối nên xuống dòng bình thường.
- Có hai điểm nhỏ về hiển thị, cần nhìn bằng trình duyệt mới chắc chắn (xem gợi ý G1):
  - Marker theo cỡ chữ của `li` (1rem), còn `h3` cỡ 1,125rem, nên số hơi nhỏ hơn tiêu đề.
  - Khi tiêu đề dài bị xuống dòng (ví dụ "Kiểm thử và nghiệm thu" ở bố cục 2 cột hẹp, khoảng 641–700px), dòng thứ hai bắt đầu sát lề trái của thẻ, thụt dưới số thứ tự chứ không thẳng hàng với chữ. Đây là chuyện thẩm mỹ, không phải lỗi.

## 5. Responsive (C5, NF3), theo phân tích tĩnh

**Ở 375px:**
- `.frame` = `min(100% − 2rem, 68rem)` → rộng 343px, căn giữa. Không có phần tử nào đặt chiều rộng cố định lớn hơn khung nhìn.
- `.hero-mark`: `clamp(12rem, 38vw, 33rem)` → **192px** (giá trị tối thiểu 12rem lớn hơn 38vw = 142,5px). Phần tử `position: absolute; inset-inline-end: 0` nằm trong `.hero .frame`, mà khung này có `position: relative; overflow: hidden`, nên phần tràn bị cắt trong khung và **không tạo cuộn ngang**. `isolation: isolate` kết hợp `z-index: -1` giữ chữ V nằm sau chữ, trên nền hero. ✔
- `h1` cỡ 72px (giá trị tối thiểu): chữ "Vibe" ước tính khoảng 170px, vừa 343px. `h2` 26px, câu sứ mệnh 28px. Không có từ nào dài bất thường, nên chữ tự xuống dòng.
- `.steps`: ở ≤ 40rem (640px) chuyển về 1 cột `minmax(0, 1fr)` (dòng 144–146). `minmax(0, …)` chặn việc nội dung đẩy cột rộng ra. ✔
- `main` là lưới một cột. Các phần tử con không có nội dung rộng cố định. ✔

**Ở 1440px:** `.frame` giới hạn ở 68rem (1088px) và `p` giới hạn ở 65ch, hero `p` ở 39ch. Không có dòng chữ nào trải hết màn hình. ✔

Kết luận tĩnh: **không thấy nguyên nhân gây cuộn ngang**. Vẫn cần mở trình duyệt để xác nhận hiển thị thật (mục 7).

## 6. Lệnh kiểm tra

| Lệnh | Cách chạy | Kết quả |
|---|---|---|
| `grep -nE "https?://" company.html` | ripgrep, cùng regex | **Không có kết quả** ✔ |
| `grep -nE "@[a-z0-9.-]+\.[a-z]+\|/Users/\|token" company.html` | ripgrep, cùng regex | **Không có kết quả** ✔ |
| `wc -c company.html` | **Chưa chạy được** (không có shell) | Sói báo 6083 byte. Ước lượng độc lập: 212 dòng, dòng dài nhất khoảng 170 ký tự, có 28 dòng chứa ký tự tiếng Việt (mỗi ký tự 2–3 byte UTF-8). Kể cả trường hợp xấu nhất vẫn dưới 20 KB, nên chắc chắn dưới 100 KB |
| `git diff main --stat` | **Chưa chạy được** | Theo diff nhánh văn phòng cung cấp: `company.html` +212, `docs/company-intro/noi-dung.md` +171, `docs/company-intro/phan-tich.md` +132, tổng 3 file, 515 dòng thêm |
| `git diff main -- office.html` | **Chưa chạy được** | Diff nhánh ở trên không có `office.html`. Ngoài ra không có bằng chứng độc lập nào |

Có thêm grep `<script|<link|src=`: không có kết quả. Trang không tải tài nguyên ngoài, không có JS và dùng font hệ thống (`system-ui`, `Georgia`).

## 7. Trình duyệt headless

**Chưa kiểm được.** Phiên này không chạy được lệnh shell, nên không mở được Chrome/Safari headless. Sói cũng báo Chrome headless của Sói thoát ngay khi khởi động. Như vậy **đến giờ chưa ai mở trang trong trình duyệt thật**. Những việc còn phải làm ở bước kiểm thử:

1. Mở `company.html` qua `file://` ở **375px** và **1440px**, mỗi cỡ ở cả chế độ **sáng** và **tối**.
2. Xem DevTools: Console 0 lỗi, tab Network 0 request ra ngoài.
3. Bấm "Xem chi tiết đội ngũ và quy trình" → mở đúng `office.html` trong cùng tab.
4. Nhìn thẻ "Kiểm thử và nghiệm thu" ở khoảng 641–700px (xem G1).

## 8. Chấm checklist

### C1–C12

| # | Kết quả | Ghi chú |
|---|---|---|
| C1 | **Chưa kiểm được** | Đủ 6 section, không có Liên hệ: Đạt (tĩnh). Chưa mở trình duyệt, chưa xem console |
| C2 | **Đạt** | 20/20 câu khớp từng byte (mục 1) |
| C3 | **Đạt** | "Vibe" ở title, hero, footer. "Văn phòng Agent" chỉ ở dòng 163 và 202. Câu sứ mệnh đúng |
| C4 | **Chưa kiểm được** | Tĩnh: không URL, không `src`, `link` hay `script`, nên gần như chắc chắn 0 request. Chưa xem tab Network |
| C5 | **Chưa kiểm được** | Tĩnh: không thấy nguyên nhân cuộn ngang, có max-width (mục 5). Chưa xem hiển thị thật |
| C6 | **Đạt** | Biến khớp bảng A cả hai chế độ, dùng `prefers-color-scheme`. Tương phản thấp nhất 6,67:1 / 8,95:1 |
| C7 | **Đạt** (có điều kiện) | Chưa chạy `wc -c`. Theo ước lượng thì chắc chắn dưới 100 KB |
| C8 | **Đạt** | Grep NF6 không có kết quả |
| C9 | **Đạt** | `lang="vi"`, `header`, `main`, `footer` |
| C10 | **Chưa kiểm được** | `href="office.html"` tương đối, không có `target`, nên mở cùng tab. Chưa bấm thử |
| C11 | **Đạt** (có điều kiện) | Diff nhánh không có `office.html`. Chưa tự chạy `git diff main -- office.html` |
| C12 | **Đạt** | Số, tên, vai trò, ngày khớp `data.json`. Không có engine, autonomy, skills hay Annie. Không thấy lỗi chính tả |

### NF1–NF9

| # | Kết quả | Ghi chú |
|---|---|---|
| NF1 | **Đạt** | Một file, CSS inline, không có JS, không đọc `data.json` |
| NF2 | **Đạt** (tĩnh) | Không URL, không CDN, không font hay ảnh online. Tab Network chưa xem |
| NF3 | **Chưa kiểm được** | Tĩnh: đạt. Hiển thị thật: chưa xem |
| NF4 | **Đạt** | `prefers-color-scheme`, đúng bảng màu |
| NF5 | **Đạt** | `lang="vi"`, thẻ ngữ nghĩa, heading đúng thứ tự, tương phản AA |
| NF6 | **Đạt** | Grep không có kết quả |
| NF7 | **Đạt** (có điều kiện) | Như C7 |
| NF8 | **Chưa kiểm được** | Không có JS nên rủi ro lỗi console rất thấp. Chưa mở DevTools |
| NF9 | **Đạt** (có điều kiện) | Như C11 |

## 9. Danh sách lỗi

### Chặn
Không có.

### Nên sửa
Không có lỗi trong mã. Có một việc quy trình cần làm trước khi nghiệm thu, nhưng không phải việc của Sói:
- **Q1. Chưa ai mở trang bằng trình duyệt thật.** Cả Sói và Chung đều không chạy được headless. C1, C4, C5, C10, NF3, NF8 phải được kiểm ở bước kiểm thử theo các bước ở mục 7. Nếu không thì không được đánh Đạt.

### Gợi ý (không bắt buộc, Sói tự quyết)
- **G1. Dòng 113, 123–124:** marker `inside` và `h3` inline. Khi tiêu đề thẻ xuống dòng, dòng thứ hai không thẳng hàng với chữ sau số, và số nhỏ hơn tiêu đề (1rem so với 1,125rem). Nếu thấy xấu khi xem trên trình duyệt, có thể:
  - dùng `counter()` với `::before` ở dạng `display: block` (hoặc grid) cho số; hoặc
  - đặt `.steps li::marker { font-size: 1.125rem; }` để cỡ số bằng tiêu đề.
- **G2. Dòng 20–31:** chỗ ghi chú tương phản trong báo cáo của Sói (8,69:1 ở chế độ tối) lệch so với số tính lại (8,95:1). Không ảnh hưởng gì đến trang. Chỉ cần thống nhất con số nếu đưa vào biên bản.
- **G3. Dòng 9–31:** tên biến khác `office.html` (`--page`/`--paper`, `--border`/`--line`). Không phải lỗi. Chỉ cần lưu ý nếu sau này tách CSS dùng chung.

### Ngoài phạm vi `company.html` (báo PM)
- **Task C2 chưa có file:** `docs/company-intro/du-lieu.md` (Chung xác nhận dữ liệu) chưa tồn tại. Mục 2 của review này đã đối chiếu số liệu với `data.json`, đủ để thay nội dung xác nhận đó. PM quyết định có cần file riêng không.
- `office.html` vẫn chưa có review kỹ thuật và nghiệm thu, nhưng `company.html` link sang trang này (rủi ro cũ đã ghi trong `phan-tich.md`).

## 10. Kết luận

Mã đúng spec: chữ khớp nguyên văn, số liệu đúng, màu đúng bảng A, tương phản đạt AA ở cả hai chế độ, không thấy nguyên nhân cuộn ngang và không có lỗi chặn hay lỗi nên sửa trong `company.html`. Các mục cần trình duyệt (C1, C4, C5, C10, NF3, NF8) **chưa kiểm được** và được chuyển sang bước kiểm thử.

**Đạt, chuyển kiểm thử.**
