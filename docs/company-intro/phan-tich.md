# Trang giới thiệu công ty Vibe: phân tích yêu cầu

- **Người viết:** Anna (BA Lead)
- **Ngày:** 09/12/2026 (bản 2, sửa theo câu trả lời của CTO cùng ngày)
- **Yêu cầu gốc (CTO, #1):** "Xây dựng 1 trang html giới thiệu về công ty chúng ta."
- **Trạng thái:** Đã chốt phương án. Q0–Q3 do CTO quyết định. Q4–Q10 là **ĐỀ XUẤT, chờ CTO duyệt** (mục 3.2). Anna chỉ bắt đầu viết `noi-dung.md` khi CTO duyệt Q4–Q10.
- **Ranh giới vai trò:** file này chỉ gồm phân tích, đề xuất, spec và tiêu chí nghiệm thu. Anna không viết HTML/CSS/JS và không sửa `office.html`.

---

## 1. Hiện trạng repo

| File | Nội dung | Trạng thái |
|---|---|---|
| `office.html` | Trang giới thiệu "Văn phòng Agent", gồm 7 section: hero, văn phòng là gì, đội ngũ, quy trình, quy tắc, dòng thời gian, footer | Sói đã dựng lại (commit #5). **Chưa có review kỹ thuật** (`docs/office-intro/review-ky-thuat.md` chưa tồn tại) và **chưa có biên bản nghiệm thu mới** |
| `docs/office-intro/ke-hoach.md` | Spec trang văn phòng. Giả định G1: người xem nội bộ | CTO đã duyệt |
| `docs/office-intro/noi-dung.md` | Chữ trên trang văn phòng | CTO đã duyệt |
| `docs/office-intro/data.json` | Dữ liệu 4 nhân sự (3 đang làm, Annie đã nghỉ) và dòng thời gian. `updatedAt: 2026-12-09` | Chung đã xác nhận, không sửa |
| `docs/office-intro/nghiem-thu.md` | Biên bản cũ | Không còn hiệu lực (Anna làm sai vai trò ở việc #6) |

Ngoài các câu trả lời của CTO ở mục 2, repo không có thêm thông tin nào về công ty: không có khách hàng, sản phẩm đã bán, số liệu kinh doanh hay kênh liên hệ chính thức.

## 2. Quyết định của CTO (09/12/2026)

| # | Câu hỏi | CTO trả lời | Cách Anna ghi lên trang |
|---|---|---|---|
| **Q0** | "Công ty" là gì? | **Là Văn phòng Agent** (cách hiểu H1) | Trang nói về đúng tổ chức đang có trong repo |
| **Q1** | Tên công ty | **Vibe** | Viết đúng "Vibe" (V hoa, còn lại thường) ở mọi chỗ |
| **Q2** | Logo | **Không cần logo** | Biểu tượng chữ "V", cùng kiểu với biểu tượng chữ trong `office.html` |
| **Q3** | Sứ mệnh | **"Làm giàu cho KH làm giàu cho chính mình"** | Chuẩn hoá chính tả: **"Làm giàu cho khách hàng, làm giàu cho chính mình."** Chỉ viết đầy đủ "KH" thành "khách hàng" và thêm dấu phẩy, dấu chấm. Không đổi ý, không thêm chữ. Nếu CTO muốn giữ nguyên chữ "KH" thì báo Anna |
| Q4–Q10 | Còn lại | **Nhóm tự đề xuất** | Xem mục 3.2 |

## 3. Phương án và đề xuất

### 3.1. Phương án đã chốt: PA A, trang mới `company.html`

Làm **trang mới `company.html`** ở gốc repo, mang thương hiệu **Vibe**. Trang chỉ tóm tắt đội ngũ và quy trình, rồi **link sang `office.html`** để xem chi tiết. **Không sửa `office.html`.**

**Lý do chọn (Anna đồng ý với đề xuất của PM):**

1. CTO yêu cầu rõ "**một** trang html" và đặt **tên riêng** cho công ty. Một trang mới mang tên Vibe đáp ứng đúng yêu cầu này. Nếu chỉ thêm section vào `office.html` (PA B) thì trang vẫn mang tên "Văn phòng Agent", không ra được trang công ty.
2. `office.html` chưa review kỹ thuật và chưa nghiệm thu. Mở rộng phạm vi trang đó lúc này sẽ làm việc cũ khó đóng hơn.
3. Hai trang có mục đích khác nhau. `company.html` trả lời câu hỏi "Vibe là ai, làm gì, vì sao". `office.html` trả lời câu hỏi "đội ngũ gồm ai, làm việc theo quy trình nào".

**Phương án không chọn:**
- **PA B (mở rộng `office.html`):** không ra được trang mang tên Vibe, và đụng vào trang đang chờ review.
- **PA C (thay `office.html`):** bỏ phí trang nội bộ đã được duyệt.

**Cách tránh trùng nội dung:** `company.html` **không** lặp lại danh sách thẻ nhân sự, dòng thời gian hay quy tắc nội bộ. Trang chỉ có vài con số tóm tắt và một link. Mọi chi tiết vẫn nằm ở `office.html`.

### 3.2. Đề xuất cho Q4–Q10: ĐỀ XUẤT, chờ CTO duyệt

| # | Câu hỏi | **ĐỀ XUẤT, chờ CTO duyệt** | Lý do |
|---|---|---|---|
| **Q4** | Sản phẩm / dịch vụ | Section **"Chúng tôi làm gì"**, gồm 4 thẻ mô tả **cách làm việc**, không phải sản phẩm đã bán: (1) **Phân tích yêu cầu**: BA làm rõ yêu cầu, viết spec và tiêu chí nghiệm thu. (2) **Xây dựng**: dev frontend và backend làm theo spec. (3) **Soát code**: dev khác soát kỹ thuật trước khi giao. (4) **Kiểm thử và nghiệm thu**: kiểm tra theo checklist đo được, chỉ đóng việc khi đạt | Chỉ lấy từ những gì repo có thật (`docs/office-intro/ke-hoach.md`, `giao-viec.md`, việc #1–#8). **Không** ghi tên khách hàng, dự án, số liệu hay thành tích vì repo không có. Lưu ý: hiện chưa có người kiểm thử riêng. "Kiểm thử" ở đây gồm dev tự kiểm tra, Chung review kỹ thuật và Anna nghiệm thu |
| **Q5** | Liên hệ | **Bỏ section "Liên hệ".** | Chưa có kênh liên hệ chung nào được CTO duyệt. Không dùng email cá nhân có trong máy hay git config |
| **Q6** | Người xem | **Nội bộ.** | (a) `office.html` (trang được link sang) đang hiện engine AI, quyền hạn và quy tắc nội bộ của từng agent, chưa được duyệt để công khai. (b) Không có kênh liên hệ (Q5) thì trang công khai cũng không có lối cho người xem liên hệ. (c) Trang công khai cần thêm bước soát nội dung, pháp lý và deploy hosting, đều ngoài phạm vi yêu cầu. Khi nào CTO muốn công khai thì mở yêu cầu riêng |
| **Q7** | Ngôn ngữ | **Chỉ tiếng Việt**, `lang="vi"`. | Người xem là nội bộ và toàn bộ tài liệu hiện có đều bằng tiếng Việt |
| **Q8** | Tông màu | **Dùng lại bảng màu của `office.html`** (xanh rừng), để hai trang trông như cùng một thương hiệu. Sáng: nền `#f4f3ed`, bề mặt `#fffefa`, chữ `#1b2723`, chữ phụ `#495951`, viền `#c3ccc3`, nhấn `#205946`, hero `#17382f`, chữ trên hero `#f8f6ec`. Tối: nền `#151d19`, bề mặt `#1e2923`, chữ `#f0f2e8`, chữ phụ `#becbc1`, viền `#52675a`, nhấn `#b5e7ca`, hero `#203f34` | Người dùng chuyển qua lại giữa hai trang sẽ không bị lệch phong cách. Bảng màu này đã có bản dark mode. Mã hex chép từ biến CSS trong `office.html` dòng 10–31. Sói chép lại giá trị vào `company.html`, không link file CSS chung (NF1) |
| **Q9** | Hiển thị đội ngũ | **Chỉ tóm tắt và link sang `office.html`.** Con số lấy từ `docs/office-intro/data.json` (bản `updatedAt: 2026-12-09`): **3 thành viên đang làm việc**, gồm Anna (BA Lead), Chung (Dev backend), Sói (Dev Frontend). Kèm dòng "Số liệu cập nhật ngày 09/12/2026" | Tránh hai nguồn dữ liệu lệch nhau. **Không** hiện `engine`, `autonomy`, `skills` và nhân sự đã nghỉ trên trang công ty. Con số được **viết sẵn** vào `noi-dung.md`, trang không đọc `data.json` lúc chạy, vì đọc file qua `file://` bị trình duyệt chặn (vi phạm NF1). Đổi lại, khi `data.json` thay đổi thì phải cập nhật tay (xem rủi ro 2) |
| **Q10** | Tên file | **`company.html`** ở gốc repo, cạnh `office.html` | Link tương đối `office.html` chạy được qua `file://` |

## 4. Phạm vi section (theo PA A và mục 3.2)

Chữ cụ thể Anna viết ở `docs/company-intro/noi-dung.md` sau khi CTO duyệt mục 3.2.

| # | Section | Nội dung | Nguồn | Trạng thái |
|---|---|---|---|---|
| 1 | Hero | Biểu tượng chữ "V", tên **Vibe**, một câu giới thiệu ngắn (công ty vận hành bằng đội AI agent) | Q1, Q2, Q0 | **Giữ** |
| 2 | Về chúng tôi | 1–2 đoạn: Vibe là văn phòng gồm các AI agent, mỗi người một vai trò, CTO giao việc và duyệt kết quả | Q0, repo | **Giữ** |
| 3 | Sứ mệnh | Đúng một câu: "Làm giàu cho khách hàng, làm giàu cho chính mình." **Không** thêm tầm nhìn hay giá trị cốt lõi vì CTO chưa đưa ra | Q3 | **Giữ** (chỉ sứ mệnh) |
| 4 | Chúng tôi làm gì | 4 thẻ theo Q4 | Q4 (đề xuất) | **Giữ nếu CTO duyệt Q4** |
| 5 | Đội ngũ và cách làm việc | Con số tóm tắt theo Q9 và nút/link "Xem chi tiết đội ngũ và quy trình" dẫn sang `office.html` | Q9 (đề xuất), `data.json` | **Giữ** |
| ~~6~~ | ~~Liên hệ~~ | — | Q5 | **Bỏ** |
| 6 | Footer | "Vibe", ghi chú dùng nội bộ, ngày cập nhật 09/12/2026 | Q1, Q6 | **Giữ** |

**Ngoài phạm vi:** form liên hệ, đăng nhập, backend, CMS, SEO, deploy hosting, analytics, bản tiếng Anh, sửa `office.html` (kể cả thêm link ngược sang `company.html`).

## 5. Yêu cầu phi chức năng

| # | Yêu cầu | Cách đo |
|---|---|---|
| NF1 | **Một file tự chứa**: CSS và JS inline (nếu có JS). Mở bằng double-click qua `file://`, không cần server hay bước build. Không đọc `data.json` lúc chạy | Mở trực tiếp file thấy trang hiển thị đúng |
| NF2 | **Không gọi tài nguyên ngoài**: không CDN, không font online, không ảnh online | Tab Network có 0 request ra ngoài. `grep -nE "https?://" company.html` không ra kết quả (trừ namespace SVG `http://www.w3.org/2000/svg` nếu có) |
| NF3 | **Responsive** | Ở 375px không có cuộn ngang. Ở 1440px nội dung có giới hạn độ rộng |
| NF4 | **Dark mode** theo `prefers-color-scheme`, đúng bảng màu Q8 | Đổi cài đặt hệ điều hành thì trang đổi theo |
| NF5 | `lang="vi"`, HTML ngữ nghĩa (`header/main/section/footer`), tương phản đạt WCAG AA | Xem mã nguồn, dùng công cụ đo tương phản |
| NF6 | **Không lộ thông tin cá nhân hoặc của máy**: không email, không đường dẫn tuyệt đối (`/Users/...`), không token, không tên máy | `grep -nE "@[a-z0-9.-]+\.[a-z]+|/Users/|token" company.html` không ra kết quả |
| NF7 | Dung lượng dưới 100 KB | `wc -c company.html` |
| NF8 | Console không có lỗi | Mở DevTools khi tải trang |
| NF9 | Không động vào `office.html` | `git diff office.html` rỗng trong task C3 |

## 6. Checklist nghiệm thu (đo được)

Anna chấm theo danh sách này ở bước nghiệm thu, **chỉ sau khi Chung đã review kỹ thuật**. Anna không tự sửa code. Mục nào không đạt thì trả lại cho Sói.

- [ ] C1. Mở `company.html` qua `file://` thấy đủ 6 section ở mục 4 (hoặc 5 section nếu CTO không duyệt Q4). **Không** có section Liên hệ. Console 0 lỗi.
- [ ] C2. Toàn bộ chữ khớp nguyên văn `docs/company-intro/noi-dung.md`. Không có câu nào không có nguồn từ CTO hoặc từ repo. Không có tên khách hàng, số liệu hay thành tích.
- [ ] C3. Tên **"Vibe"** viết đúng ở hero, thẻ `<title>` và footer. Không còn chỗ nào dùng "Văn phòng Agent" làm tên công ty, trừ trong câu giải thích hoặc link sang `office.html`. Câu sứ mệnh đúng nguyên văn **"Làm giàu cho khách hàng, làm giàu cho chính mình."** (hoặc bản CTO chốt lại).
- [ ] C4. Tab Network có 0 request ra ngoài.
- [ ] C5. Ở 375px không cuộn ngang. Ở 1440px bố cục có giới hạn độ rộng, không có dòng chữ trải hết màn hình.
- [ ] C6. Dark mode tự đổi theo hệ điều hành. Màu khớp bảng Q8. Chữ đọc rõ ở cả hai chế độ.
- [ ] C7. `wc -c company.html` < 102400.
- [ ] C8. Lệnh grep ở NF6 không ra kết quả.
- [ ] C9. Có `lang="vi"` và các thẻ `header`, `main`, `footer`.
- [ ] C10. Link sang `office.html` mở đúng file qua `file://` (đường dẫn tương đối).
- [ ] C11. `office.html` không bị sửa trong task này.
- [ ] C12. Con số đội ngũ khớp `data.json` (3 thành viên đang làm). Tên vai trò viết đúng như `data.json`. Không hiện `engine`, `autonomy`, `skills` hay nhân sự đã nghỉ. Tiếng Việt không lỗi chính tả.

## 7. Phân công

| Task | Người làm | Việc | Đầu ra | Chờ việc nào |
|---|---|---|---|---|
| C0 | **CTO** | Duyệt hoặc sửa các đề xuất Q4–Q10 (mục 3.2), xác nhận cách chuẩn hoá câu sứ mệnh | Trả lời trong việc tiếp theo | — |
| C1 | **Anna** | Viết nội dung chữ theo mục 4. Chỉ dùng câu trả lời của CTO và thông tin có trong repo | `docs/company-intro/noi-dung.md` | C0 |
| C2 | **Chung** | Xác nhận con số tóm tắt ở Q9 khớp `docs/office-intro/data.json`, và xác nhận danh sách trường **không** được hiện (`engine`, `autonomy`, `skills`, nhân sự đã nghỉ). Không tạo bản sao dữ liệu | `docs/company-intro/du-lieu.md` | C0 |
| C3 | **Sói** | Dựng `company.html` theo mục 4, 5, bảng màu Q8 và `noi-dung.md`. Tự kiểm tra ở 375px, 1440px và dark mode | `company.html` | C1, C2. Có thể dựng khung và màu trước khi có C1 |
| C4 | **Chung** | Review kỹ thuật theo NF1–NF9 | `docs/company-intro/review-ky-thuat.md` | C3 |
| C5 | **Anna** | Nghiệm thu nghiệp vụ theo mục 6, ghi rõ ai làm gì | `docs/company-intro/nghiem-thu.md` | C4 |

**Thứ tự:** C0 → (C1 ∥ C2 ∥ Sói dựng khung) → C3 → C4 → C5.

Nếu đến lượt mà dev chưa nhận việc, Anna báo CTO và chờ, **không tự làm thay**.

## 8. Rủi ro còn lại

1. **Việc cũ chưa đóng:** `office.html` chưa có review kỹ thuật (T4') và nghiệm thu mới (T5'). `company.html` link sang một trang chưa được nghiệm thu. Đề xuất đóng T4' và T5' trước C5, hoặc ít nhất trước khi dùng trang công ty chính thức.
2. **Số liệu đội ngũ viết tay:** con số trên `company.html` được chép từ `data.json` ngày 09/12/2026. Khi có người vào làm hoặc nghỉ, trang công ty sẽ lệch nếu không có người cập nhật. Đề xuất: mỗi lần `data.json` thay đổi, Chung báo Sói cập nhật, và trang luôn ghi ngày số liệu.
3. **Hai tên gọi cùng tồn tại:** công ty tên là "Vibe" nhưng `office.html` vẫn có tiêu đề "Văn phòng Agent". Trong phạm vi việc này, `company.html` giải thích "Văn phòng Agent" là nơi đội ngũ Vibe làm việc. Có đổi tên trên `office.html` hay không là quyết định của CTO, cần mở việc riêng sau khi `office.html` đã nghiệm thu.
4. **Link một chiều:** `office.html` chưa có link ngược sang `company.html`, vì việc này không được sửa `office.html`. Nên thêm sau khi T5' đóng.
5. **Đề xuất chưa được duyệt:** nếu CTO không duyệt Q4, section "Chúng tôi làm gì" bị bỏ và trang còn khá ít nội dung (hero, về chúng tôi, sứ mệnh, đội ngũ, footer). Đây là chủ ý: Anna không thêm nội dung không có nguồn.
6. **Nếu sau này cần công khai:** phải mở yêu cầu riêng để duyệt lại nội dung `office.html`, chọn kênh liên hệ chính thức và chuẩn bị hosting.
