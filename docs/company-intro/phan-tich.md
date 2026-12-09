# Trang giới thiệu công ty: phân tích yêu cầu

- **Người viết:** Anna (BA Lead)
- **Ngày:** 09/12/2026
- **Yêu cầu gốc (CTO, #1):** "Xây dựng 1 trang html giới thiệu về công ty chúng ta."
- **Trạng thái:** Bản phân tích, **chờ CTO trả lời mục 3** trước khi giao việc cho dev.
- **Ranh giới vai trò:** file này chỉ gồm phân tích, câu hỏi, spec và tiêu chí nghiệm thu. Anna không viết HTML/CSS/JS và không sửa `office.html`.

---

## 1. Hiện trạng repo

| File | Nội dung | Trạng thái |
|---|---|---|
| `office.html` | Trang giới thiệu **"Văn phòng Agent"**, gồm 7 section: hero, văn phòng là gì, đội ngũ, quy trình, quy tắc, dòng thời gian, footer | Sói đã dựng lại (commit #5). Chưa có review kỹ thuật (`docs/office-intro/review-ky-thuat.md` chưa tồn tại) và chưa có biên bản nghiệm thu mới |
| `docs/office-intro/ke-hoach.md` | Spec trang văn phòng. Giả định G1: người xem **nội bộ** | CTO đã duyệt |
| `docs/office-intro/noi-dung.md` | Chữ trên trang. Tên tạm "Văn phòng Agent", **chưa có logo** | CTO đã duyệt |
| `docs/office-intro/data.json` | Dữ liệu 4 nhân sự (3 đang làm, Annie đã nghỉ) và dòng thời gian | Chung đã xác nhận (`xac-nhan-du-lieu.md`), không sửa |
| `docs/office-intro/giao-viec.md` | Đầu vào cho Sói và Chung | Đang dùng |
| `docs/office-intro/nghiem-thu.md` | Biên bản cũ | **Không còn hiệu lực** (Anna làm sai vai trò ở việc #6) |

**Repo không có thông tin nào về một "công ty"** ngoài Văn phòng Agent: không có tên pháp lý, logo, sứ mệnh, sản phẩm, khách hàng hay thông tin liên hệ.

## 2. "Công ty" có phải là Văn phòng Agent không?

Có hai cách hiểu, và repo **không đủ dữ liệu để chọn**:

| Cách hiểu | Dấu hiệu ủng hộ | Dấu hiệu phản bác |
|---|---|---|
| **H1. Công ty = Văn phòng Agent** | Đây là tổ chức duy nhất có trong repo. Gọi "văn phòng" hay "công ty" có thể chỉ là cách nói | Nếu vậy thì yêu cầu trùng với `office.html` vừa làm xong |
| **H2. Công ty là một tổ chức thật mà CTO đang điều hành**, còn Văn phòng Agent chỉ là đội AI bên trong | CTO đổi từ chữ "văn phòng" sang "công ty". Trang giới thiệu công ty thường có sứ mệnh, sản phẩm/dịch vụ, liên hệ, những thứ `office.html` không có | Repo không có dữ liệu nào về tổ chức này |

Anna **không tự chọn**, vì chọn sai thì hoặc làm trùng `office.html`, hoặc phải bịa nội dung về một công ty thật. Đây là câu hỏi Q0 ở mục 3.

### Các phương án

| PA | Mô tả | Ưu | Nhược |
|---|---|---|---|
| **A. Trang mới `company.html`** | File riêng ở gốc repo. Dùng lại phong cách của `office.html` (Sói quyết cách tái sử dụng). Hai trang có link qua lại | Không đụng `office.html` đang chờ review và nghiệm thu. Tách người xem (công ty có thể công khai, văn phòng là nội bộ). Mỗi trang một mục đích | Hai trang có phần trùng (đội ngũ), cần quy định trang nào là nguồn chính |
| **B. Mở rộng `office.html`** | Thêm section sứ mệnh, dịch vụ, liên hệ vào trang hiện có | Một trang duy nhất, không trùng | Làm vỡ phạm vi `office.html` khi T4' và T5' chưa xong. Trộn nội dung nội bộ (quy tắc, worktree, git) với nội dung công khai |
| **C. Thay `office.html` bằng trang công ty** | Đổi tên hoặc viết lại thành trang công ty | Gọn | Bỏ phí việc vừa làm. Mất trang nội bộ đã được duyệt |

### Đề xuất của BA

- **Nếu CTO trả lời H2** (công ty là tổ chức thật), hoặc trang công ty sẽ **công khai**: chọn **PA A**. Lý do: nội dung và người xem khác hẳn `office.html`. `office.html` cũng đang dở quy trình review và nghiệm thu, không nên mở thêm phạm vi lúc này.
- **Nếu CTO trả lời H1 và trang vẫn chỉ dùng nội bộ**: **không làm trang mới**. Chọn **PA B ở mức nhỏ**: chờ T4' và T5' của `office.html` xong, rồi Sói thêm 1–2 section (sứ mệnh, liên hệ nội bộ) theo nội dung CTO cung cấp. Làm trang mới trong trường hợp này chỉ tạo ra hai trang gần giống nhau phải bảo trì song song.
- **Không đề xuất PA C** trong cả hai trường hợp.

Phần còn lại của tài liệu viết theo **PA A** vì đây là trường hợp cần nhiều phân tích nhất. Nếu CTO chọn H1 thì Anna rút gọn thành một mục bổ sung trong `docs/office-intro/ke-hoach.md`.

## 3. Thông tin repo chưa có: câu hỏi cho CTO

Anna **không bịa** các mục dưới. Mục nào CTO chưa có câu trả lời thì section tương ứng bị bỏ khỏi trang (xem cột "Nếu chưa có").

| # | Câu hỏi | Bắt buộc? | Nếu chưa có |
|---|---|---|---|
| **Q0** | "Công ty" là Văn phòng Agent (H1) hay một tổ chức khác (H2)? | **Bắt buộc, chặn toàn bộ việc** | Không giao việc cho dev |
| Q1 | **Tên chính thức** của công ty (tên hiển thị, tên pháp lý nếu muốn ghi) | Bắt buộc với H2 | Với H1: dùng "Văn phòng Agent" |
| Q2 | **Logo**: có file logo (SVG/PNG) không? Có được nhúng vào HTML không? | Không | Dùng biểu tượng chữ cái như `office.html` |
| Q3 | **Sứ mệnh / tầm nhìn / giá trị cốt lõi**: 1–3 câu do CTO viết hoặc duyệt | Không | Bỏ section "Sứ mệnh" |
| Q4 | **Sản phẩm / dịch vụ**: danh sách tên + mô tả 1 câu | Không | Bỏ section "Sản phẩm" |
| Q5 | **Liên hệ**: kênh nào được phép công bố (email chung, website, địa chỉ)? | Không | Bỏ section "Liên hệ". **Không** dùng email cá nhân có trong máy hay git config |
| Q6 | **Người xem**: nội bộ hay công khai trên Internet? | Bắt buộc | Mặc định nội bộ |
| Q7 | **Ngôn ngữ**: chỉ tiếng Việt, hay song ngữ Việt–Anh? | Không | Chỉ tiếng Việt |
| Q8 | **Tông màu / nhận diện**: có màu thương hiệu (mã hex) hay phong cách mong muốn? | Không | Dùng lại phong cách của `office.html` |
| Q9 | Trang công ty có hiển thị **đội ngũ agent** không? Nếu có, lấy từ `data.json` hiện có hay chỉ ghi tóm tắt + link sang `office.html`? | Không | Chỉ tóm tắt số thành viên và link sang `office.html` |
| Q10 | Tên file: `company.html` ở gốc repo có được không? | Không | `company.html` |

## 4. Phạm vi section (theo PA A)

Thứ tự và tiêu đề là đề xuất. Chữ cụ thể Anna sẽ viết ở `docs/company-intro/noi-dung.md` **sau khi** CTO trả lời mục 3.

| # | Section | Nội dung | Phụ thuộc câu hỏi |
|---|---|---|---|
| 1 | Hero | Tên công ty, logo hoặc chữ cái, một câu giới thiệu | Q1, Q2 |
| 2 | Về chúng tôi | 2–3 đoạn công ty là ai, làm gì | Q0, Q1 |
| 3 | Sứ mệnh và giá trị | Sứ mệnh, tầm nhìn, tối đa 3–4 giá trị | Q3 (bỏ nếu thiếu) |
| 4 | Sản phẩm / dịch vụ | Mỗi mục một thẻ: tên, mô tả ngắn | Q4 (bỏ nếu thiếu) |
| 5 | Cách chúng tôi làm việc | Tóm tắt mô hình đội AI agent, link sang `office.html` để xem chi tiết | Q9 |
| 6 | Liên hệ | Chỉ các kênh CTO cho phép | Q5 (bỏ nếu thiếu) |
| 7 | Footer | Tên công ty, ngày cập nhật | Q1 |

**Ngoài phạm vi:** form liên hệ gửi dữ liệu, đăng nhập, backend, CMS, SEO nâng cao, deploy hosting, analytics.

## 5. Yêu cầu phi chức năng

| # | Yêu cầu | Cách đo |
|---|---|---|
| NF1 | **Một file tự chứa**: CSS và JS inline (nếu có JS), mở bằng double-click qua `file://`, không server, không build | Mở trực tiếp file chạy đúng |
| NF2 | **Không gọi tài nguyên ngoài**: không CDN, không font online, không ảnh online. Logo (nếu có) nhúng inline SVG hoặc data URI | Tab Network: 0 request ra ngoài. `grep -nE "https?://"` chỉ ra link liên hệ mà CTO cho phép (nếu có) |
| NF3 | **Responsive** | Ở 375px không có cuộn ngang. Ở 1440px nội dung không kéo giãn quá rộng |
| NF4 | **Dark mode** theo `prefers-color-scheme` | Đổi cài đặt hệ điều hành thì trang đổi theo |
| NF5 | `lang="vi"` (hoặc theo Q7), HTML ngữ nghĩa (`header/main/section/footer`), tương phản đạt WCAG AA | Kiểm tra mã nguồn và công cụ đo tương phản |
| NF6 | **Không lộ thông tin cá nhân hoặc của máy**: không email cá nhân, không đường dẫn tuyệt đối (`/Users/...`), không token, không tên máy | Grep tìm dạng email (`@tên-miền`), `/Users/` và `token` không ra kết quả nào ngoài các kênh Q5 đã duyệt |
| NF7 | Dung lượng dưới 100 KB (tính cả logo nhúng) | `wc -c company.html` |
| NF8 | Console không có lỗi | Mở DevTools khi tải trang |
| NF9 | Không động vào `office.html`, chỉ thêm link sang (nếu Q9 đồng ý). Việc thêm link ngược từ `office.html` sang trang công ty là việc của Sói, làm sau khi `office.html` đã nghiệm thu | `git diff office.html` rỗng trong task T3 |

## 6. Checklist nghiệm thu (đo được)

Anna chấm theo danh sách này ở bước nghiệm thu, **chỉ sau khi Chung đã review kỹ thuật**. Anna không tự sửa code. Mục nào không đạt thì trả lại cho Sói.

- [ ] C1. Mở `company.html` qua `file://` hiển thị đủ các section đã chốt (mục 4, sau khi bỏ những section thiếu dữ liệu). Console 0 lỗi.
- [ ] C2. Toàn bộ chữ khớp nguyên văn `docs/company-intro/noi-dung.md`. Không có câu nào không có nguồn từ CTO hoặc từ repo.
- [ ] C3. Tên công ty, sứ mệnh, sản phẩm, liên hệ khớp đúng câu trả lời Q1, Q3, Q4, Q5.
- [ ] C4. Tab Network có 0 request ra ngoài.
- [ ] C5. Ở 375px không cuộn ngang. Ở 1440px bố cục dạng lưới hoặc giới hạn độ rộng, không có dòng chữ trải hết màn hình.
- [ ] C6. Dark mode tự đổi theo hệ điều hành. Chữ đọc rõ ở cả hai chế độ.
- [ ] C7. `wc -c company.html` < 102400.
- [ ] C8. Lệnh grep ở NF6 không ra kết quả ngoài kênh liên hệ đã duyệt.
- [ ] C9. Có `lang="vi"` (hoặc theo Q7) và thẻ `header`, `main`, `footer`.
- [ ] C10. Link sang `office.html` (nếu có) mở đúng file qua `file://`.
- [ ] C11. `office.html` không bị sửa trong task này.
- [ ] C12. Nội dung tiếng Việt không lỗi chính tả, cách viết tên vai trò thống nhất với `data.json`.

## 7. Đề xuất phân công

| Task | Người làm | Việc | Đầu ra | Chờ việc nào |
|---|---|---|---|---|
| C0 | **CTO** | Trả lời Q0–Q10 | Trả lời trong việc tiếp theo | — |
| C1 | **Anna** | Viết nội dung chữ từ câu trả lời của CTO, không thêm nội dung tự nghĩ | `docs/company-intro/noi-dung.md` | C0 |
| C2 | **Chung** | *Chỉ khi Q9 cần dữ liệu đội ngũ:* chỉ định nguồn dữ liệu (dùng lại `docs/office-intro/data.json`, không tạo bản sao thứ hai), xác nhận trường nào được phép hiển thị công khai (ví dụ có nên lộ `engine`, `autonomy` không) | Ghi chú trong `docs/company-intro/du-lieu.md` | C0 |
| C3 | **Sói** | Dựng `company.html` theo mục 4, 5 và `noi-dung.md`. Tự kiểm tra ở 375px, 1440px, dark mode | `company.html` | C1 (và C2 nếu có). Có thể dựng khung trước |
| C4 | **Chung** | Review kỹ thuật theo NF1–NF9 | `docs/company-intro/review-ky-thuat.md` | C3 |
| C5 | **Anna** | Nghiệm thu nghiệp vụ theo mục 6, ghi đúng ai làm gì | `docs/company-intro/nghiem-thu.md` | C4 |

**Thứ tự:** C0 → (C1 ∥ C2 ∥ Sói dựng khung) → C3 → C4 → C5.

Nếu đến lượt mà dev chưa nhận việc, Anna báo CTO và chờ, **không tự làm thay**.

## 8. Rủi ro và lưu ý

1. **Việc cũ chưa đóng:** `office.html` chưa có review kỹ thuật (T4') và nghiệm thu mới (T5'). Đề xuất đóng T4' và T5' trước, hoặc làm song song nhưng không để task công ty sửa `office.html`.
2. **Trùng dữ liệu:** nếu trang công ty cũng hiển thị đội ngũ thì dễ có hai nguồn dữ liệu lệch nhau. Cần đúng một nguồn là `docs/office-intro/data.json`.
3. **Trang công khai:** nếu Q6 là công khai thì cần CTO duyệt lại cả những gì đang có trong `office.html` (tên agent, engine, quy tắc nội bộ) trước khi link từ trang công ty sang.
4. **Không bịa nội dung:** mọi câu về sứ mệnh, sản phẩm, liên hệ phải đến từ CTO. Thiếu thì bỏ section, không viết chữ giữ chỗ kiểu "Lorem ipsum" hay "Đang cập nhật" lên trang thật.
