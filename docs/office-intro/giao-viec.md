# Giao việc cho dev: trang `office.html`

- **Người viết:** Anna (BA Lead)
- **Ngày:** 09/12/2026 (việc #8)
- **Căn cứ:** CTO đã xác nhận các thay đổi ở `ke-hoach.md` mục 8, gồm phương án **(a)**: Sói dựng lại `office.html` từ đầu.

File này là đầu vào chính thức cho dev. Thứ tự làm: **T2' (Chung) ∥ T3' (Sói) → T4' (Chung) → T5' (Anna)**.

| Task | Người làm | Đầu ra | Chờ việc nào |
|---|---|---|---|
| T2' | Chung | `docs/office-intro/data.json` đã được Chung xác nhận | Không chờ |
| T3' | Sói | `office.html` mới do Sói viết | Có thể bắt đầu ngay. Bản cuối dùng `data.json` sau khi T2' xong |
| T4' | Chung | `docs/office-intro/review-ky-thuat.md` | T3' |
| T5' | Anna | `docs/office-intro/nghiem-thu.md` (biên bản mới) | T4' |

---

## T2' Chung: xác nhận dữ liệu

**Bối cảnh:** `data.json` hiện có trong repo do Anna tự viết ở việc #6, sai vai trò. Chung cần rà lại và chịu trách nhiệm về file này.

**Đầu vào**
- `.office/team/*.yaml` (anna, annie, chung, soi)
- Git log: các commit `office: tuyển …` và `office: … nghỉ việc`
- Cấu trúc mong muốn: `ke-hoach.md` mục 5 (T2), gồm mảng `team` và mảng `timeline`

**Cần làm**
1. Đối chiếu từng trường (`nickname`, `role`, `engine`, `skills`, `autonomy`, `hiredAt`, `retiredAt`) với yaml.
2. Đối chiếu các mốc `timeline` với yaml và git log.
3. Sửa trực tiếp `data.json` nếu sai. Nếu đúng thì giữ nguyên và ghi xác nhận.

**Điểm BA cần Chung trả lời**
- `chung.yaml` ghi role là `Dev backend` (chữ b thường), còn kế hoạch ghi `Dev Backend`. Trang sẽ hiển thị theo `data.json`. Chung chọn cách viết nào thì báo lại, Anna sửa tài liệu cho khớp. Nếu sửa yaml thì cần CTO đồng ý.

**Xong khi:** Chung báo cáo "đã xác nhận `data.json`", kèm danh sách chỗ đã sửa (hoặc ghi "không sửa").

---

## T3' Sói: dựng `office.html`

**Bối cảnh:** `office.html` hiện có ở gốc repo do Anna viết, sai vai trò. CTO đã chọn phương án (a): **không dùng file này làm nền**. Sói viết mới hoàn toàn và ghi đè file cũ. Từ nay file thuộc về Sói.

**Đầu vào**
| Tài liệu | Dùng để làm gì |
|---|---|
| `docs/office-intro/ke-hoach.md` mục 3 | 7 section cần có |
| `docs/office-intro/ke-hoach.md` mục 4 | Yêu cầu phi chức năng |
| `docs/office-intro/ke-hoach.md` mục 6 | Tiêu chí nghiệm thu, Anna sẽ chấm theo đúng danh sách này |
| `docs/office-intro/noi-dung.md` | Toàn bộ chữ trên trang. Dùng nguyên văn, không tự viết lại |
| `docs/office-intro/data.json` | Dữ liệu đội ngũ và dòng thời gian. Nhúng vào HTML, không gõ tay. Lấy bản Chung đã xác nhận ở T2' |

**Yêu cầu nghiệp vụ chính (tóm tắt, chi tiết xem tài liệu gốc)**
- Một file duy nhất, mở bằng double-click (`file://`) là chạy, không cần server hay bước build.
- Không gọi tài nguyên ngoài (CDN, font, ảnh online). Dung lượng dưới 100 KB.
- Tiếng Việt, `lang="vi"`.
- Đội ngũ chỉ hiện người đang làm (Anna, Chung, Sói). Annie chỉ xuất hiện ở dòng thời gian, có nhãn "Đã nghỉ".
- Giờ hiển thị theo giờ Việt Nam (UTC+7).
- Đọc tốt ở 375px và 1440px. Dark mode theo cài đặt hệ điều hành.
- Phong cách tối giản, hiện đại. Sói tự chọn bảng màu và cách trình bày kỹ thuật.

**Không thuộc phạm vi:** backend, form liên hệ, đăng nhập, deploy.

**Xong khi:** Sói báo cáo đã xong, kèm cách Sói đã tự kiểm tra (trình duyệt nào, kích thước màn hình, dark mode).

---

## T4' Chung: review kỹ thuật

**Đầu vào:** `office.html` của Sói (sau T3').

**Cần kiểm tra**
- HTML hợp lệ, console không lỗi khi mở qua `file://`.
- Không có request ra ngoài.
- Dung lượng dưới 100 KB.
- Không lộ email, token hay đường dẫn tuyệt đối trên máy.
- Dữ liệu nhúng trong HTML khớp với `data.json`.

**Đầu ra:** `docs/office-intro/review-ky-thuat.md`, ghi rõ đạt/không đạt từng mục. Chỗ cần sửa thì chuyển lại cho Sói.

---

## T5' Anna: nghiệm thu nghiệp vụ

Sau khi T4' đạt, Anna viết biên bản nghiệm thu mới theo checklist `ke-hoach.md` mục 6, ghi đúng người đã làm từng task, rồi báo CTO. Anna không sửa code. Mục nào không đạt thì trả lại cho Sói.
