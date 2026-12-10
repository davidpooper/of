# Nội dung chữ cho `company.html` (task C1)

- **Người viết:** Anna (BA Lead)
- **Ngày:** 09/12/2026
- **Căn cứ:** `docs/company-intro/phan-tich.md` (bản 2). CTO đã duyệt toàn bộ, gồm Q0–Q3, các đề xuất Q4–Q10 ở mục 3.2 và câu sứ mệnh đã chuẩn hoá.
- **Dành cho:** Sói (task C3, dựng `company.html`) và Chung (task C4, review kỹ thuật).
- **Ranh giới vai trò:** file này chỉ chứa chữ và yêu cầu. Anna không viết HTML/CSS/JS, không tạo `company.html` và không sửa `office.html`.

## Cách dùng file này

1. Chữ trong khung `> ...` và chữ in đậm sau nhãn **Chữ hiển thị:** phải được chép **nguyên văn** vào trang, kể cả dấu câu. Không thêm, bớt hay viết lại câu nào.
2. Cột **Nguồn** chỉ để truy vết khi review và nghiệm thu, **không** hiển thị lên trang.
3. Trang có đúng **6 section**, theo đúng thứ tự dưới đây. **Không có section Liên hệ.**
4. Những gì file này không ghi (bố cục, khoảng cách, cỡ chữ, hiệu ứng) thì Sói tự quyết, miễn đạt NF1–NF9 và checklist C1–C12 ở cuối file.

---

## 0. Phần đầu trang (không hiển thị trong thân trang)

| Mục | Chữ | Nguồn |
|---|---|---|
| `<title>` | **Vibe – Giới thiệu công ty** | Q1, yêu cầu #1 |
| meta description | **Vibe là công ty vận hành bằng một đội AI agent. Trang giới thiệu dùng nội bộ.** | Q0, Q1, Q6 |
| Ngôn ngữ trang | `lang="vi"` | Q7 |

## 1. Hero

| Mục | Chữ hiển thị | Nguồn |
|---|---|---|
| Biểu tượng | **V** (một chữ cái, không dùng ảnh logo) | Q2 |
| Tiêu đề chính (`h1`) | **Vibe** | Q1 |
| Câu giới thiệu | **Công ty vận hành bằng một đội AI agent, làm việc cùng nhau như một team phần mềm.** | Q0; `docs/office-intro/noi-dung.md` mục 1 |
| Nút / link | Không có | — |

Ghi chú: chữ "V" chỉ là biểu tượng trang trí. Tên công ty đọc ra cho trình đọc màn hình là "Vibe" (từ `h1`), không phải "V".

## 2. Về chúng tôi

- **Tiêu đề:** Về chúng tôi
- **Chữ hiển thị (3 đoạn):**

> Vibe là một công ty phần mềm mà mỗi thành viên là một AI agent. Mỗi người đảm nhận một vai trò riêng, giống như một nhân viên có chuyên môn của mình.
>
> CTO giao việc bằng một câu yêu cầu và là người duyệt kết quả cuối cùng. Các thành viên phân tích, xây dựng và soát lại công việc của nhau trước khi giao.
>
> "Văn phòng Agent" là nơi đội ngũ Vibe làm việc hằng ngày.

| Đoạn | Nguồn |
|---|---|
| 1 | Q0 (công ty là Văn phòng Agent); `docs/office-intro/noi-dung.md` mục 2, đoạn 1 |
| 2 | `docs/office-intro/noi-dung.md` mục 2 và mục 4; quy trình việc #1–#8 |
| 3 | Q0; rủi ro 3 trong `phan-tich.md` (giải thích hai tên gọi) |

## 3. Sứ mệnh

- **Tiêu đề:** Sứ mệnh
- **Chữ hiển thị (đúng một câu, nguyên văn):**

> Làm giàu cho khách hàng, làm giàu cho chính mình.

| Mục | Nguồn |
|---|---|
| Câu sứ mệnh | Q3, CTO trả lời "Làm giàu cho KH làm giàu cho chính mình". Đã chuẩn hoá: viết đầy đủ "khách hàng", thêm dấu phẩy và dấu chấm. CTO đã duyệt |

Không thêm tầm nhìn, giá trị cốt lõi, khẩu hiệu phụ hay tên người nói, vì CTO chưa đưa ra.

## 4. Chúng tôi làm gì

- **Tiêu đề:** Chúng tôi làm gì
- **Câu dẫn:** Mỗi yêu cầu đi qua bốn bước trước khi được giao.
- **4 thẻ**, theo đúng thứ tự, có hiện số thứ tự 1–4:

| # | Tiêu đề thẻ | Nội dung thẻ | Nguồn |
|---|---|---|---|
| 1 | **Phân tích yêu cầu** | BA làm rõ yêu cầu, viết spec và tiêu chí nghiệm thu đo được. | Q4; `docs/office-intro/ke-hoach.md`; `phan-tich.md` |
| 2 | **Xây dựng** | Dev frontend và dev backend làm theo spec, mỗi việc trên một nhánh riêng. | Q4; `docs/office-intro/noi-dung.md` mục 4–5 |
| 3 | **Soát code** | Một dev khác soát kỹ thuật trước khi giao. | Q4; task C4 trong `phan-tich.md` |
| 4 | **Kiểm thử và nghiệm thu** | Kiểm tra theo checklist đo được, chỉ đóng việc khi đạt. | Q4; mục 6 `phan-tich.md` |

Không ghi tên khách hàng, dự án, số liệu hay thành tích (repo không có).

## 5. Đội ngũ và cách làm việc

- **Tiêu đề:** Đội ngũ và cách làm việc
- **Con số nổi bật:** **3 thành viên đang làm việc**
- **Danh sách vai trò** (đúng thứ tự, đúng chữ như `data.json`, dấu gạch giữa là "–"):
  - **Anna – BA Lead**
  - **Chung – Dev backend**
  - **Sói – Dev Frontend**
- **Câu dẫn sang trang chi tiết:** Danh sách đầy đủ, quy trình và quy tắc làm việc nằm ở trang Văn phòng Agent.
- **Link:** nhãn **Xem chi tiết đội ngũ và quy trình**, `href="office.html"` (đường dẫn tương đối, mở cùng tab).
- **Dòng ngày số liệu:** Số liệu cập nhật ngày 09/12/2026

| Mục | Nguồn |
|---|---|
| "3 thành viên đang làm việc" | `docs/office-intro/data.json`: 3 người có `status: "active"` (anna, chung, soi) |
| Tên và vai trò | `data.json`, trường `nickname` và `role` |
| Ngày 09/12/2026 | `data.json`, `updatedAt: "2026-12-09"` |
| Link `office.html` | Q9, Q10 |

**Không hiển thị:** `engine`, `autonomy`, `skills`, `hiredAt`, thẻ nhân sự chi tiết, dòng thời gian, và nhân sự đã nghỉ (Annie). Trang **không** đọc `data.json` lúc chạy: con số và danh sách được viết sẵn vào HTML (Q9, NF1).

## 6. Footer

- **Chữ hiển thị (một dòng):** Vibe · Trang dùng nội bộ · Cập nhật lần cuối: 09/12/2026

| Mục | Nguồn |
|---|---|
| "Vibe" | Q1 |
| "Trang dùng nội bộ" | Q6 |
| Ngày | `data.json` `updatedAt` |

Footer **không** có email, số điện thoại, địa chỉ, mạng xã hội hay URL ngoài (Q5, NF6).

---

## Ghi chú cho Sói

### A. Bảng màu (Q8, chép từ biến CSS của `office.html` dòng 10–31)

Chép giá trị vào `company.html`. Không link file CSS chung (NF1).

| Vai trò màu | Chế độ sáng | Chế độ tối |
|---|---|---|
| Nền trang | `#f4f3ed` | `#151d19` |
| Bề mặt (thẻ, khối) | `#fffefa` | `#1e2923` |
| Chữ chính | `#1b2723` | `#f0f2e8` |
| Chữ phụ | `#495951` | `#becbc1` |
| Viền | `#c3ccc3` | `#52675a` |
| Màu nhấn (link, số liệu) | `#205946` | `#b5e7ca` |
| Nền hero | `#17382f` | `#203f34` |
| Chữ trên hero | `#f8f6ec` | `#f8f6ec` (giữ nguyên; `office.html` không đổi biến `--hero-ink` ở chế độ tối) |

Dark mode đổi theo `prefers-color-scheme` (NF4).

### B. Ràng buộc phi chức năng NF1–NF9 (chép từ `phan-tich.md` mục 5)

| # | Yêu cầu | Cách đo |
|---|---|---|
| NF1 | Một file tự chứa: CSS và JS inline (nếu có JS). Mở bằng double-click qua `file://`, không cần server hay bước build. Không đọc `data.json` lúc chạy | Mở trực tiếp file thấy trang hiển thị đúng |
| NF2 | Không gọi tài nguyên ngoài: không CDN, không font online, không ảnh online | Tab Network có 0 request ra ngoài. `grep -nE "https?://" company.html` không ra kết quả (trừ namespace SVG `http://www.w3.org/2000/svg` nếu có) |
| NF3 | Responsive | Ở 375px không có cuộn ngang. Ở 1440px nội dung có giới hạn độ rộng |
| NF4 | Dark mode theo `prefers-color-scheme`, đúng bảng màu Q8 | Đổi cài đặt hệ điều hành thì trang đổi theo |
| NF5 | `lang="vi"`, HTML ngữ nghĩa (`header/main/section/footer`), tương phản đạt WCAG AA | Xem mã nguồn, dùng công cụ đo tương phản |
| NF6 | Không lộ thông tin cá nhân hoặc của máy: không email, không đường dẫn tuyệt đối (`/Users/...`), không token, không tên máy | `grep -nE "@[a-z0-9.-]+\.[a-z]+\|/Users/\|token" company.html` không ra kết quả |
| NF7 | Dung lượng dưới 100 KB | `wc -c company.html` |
| NF8 | Console không có lỗi | Mở DevTools khi tải trang |
| NF9 | Không động vào `office.html` | `git diff office.html` rỗng trong task C3 |

### C. Checklist nghiệm thu C1–C12 (chép từ `phan-tich.md` mục 6)

Anna chấm theo danh sách này **sau khi Chung review kỹ thuật**. Mục nào không đạt sẽ trả lại cho Sói.

- [ ] C1. Mở `company.html` qua `file://` thấy đủ 6 section ở trên. **Không** có section Liên hệ. Console 0 lỗi.
- [ ] C2. Toàn bộ chữ khớp nguyên văn file này. Không có câu nào không có nguồn. Không có tên khách hàng, số liệu hay thành tích.
- [ ] C3. Tên **"Vibe"** viết đúng ở hero, thẻ `<title>` và footer. "Văn phòng Agent" chỉ xuất hiện trong câu giải thích (section 2) và câu dẫn sang `office.html` (section 5). Câu sứ mệnh đúng nguyên văn **"Làm giàu cho khách hàng, làm giàu cho chính mình."**
- [ ] C4. Tab Network có 0 request ra ngoài.
- [ ] C5. Ở 375px không cuộn ngang. Ở 1440px bố cục có giới hạn độ rộng, không có dòng chữ trải hết màn hình.
- [ ] C6. Dark mode tự đổi theo hệ điều hành. Màu khớp bảng A. Chữ đọc rõ ở cả hai chế độ.
- [ ] C7. `wc -c company.html` < 102400.
- [ ] C8. Lệnh grep ở NF6 không ra kết quả.
- [ ] C9. Có `lang="vi"` và các thẻ `header`, `main`, `footer`.
- [ ] C10. Link sang `office.html` mở đúng file qua `file://` (đường dẫn tương đối).
- [ ] C11. `office.html` không bị sửa trong task này.
- [ ] C12. Con số đội ngũ khớp `data.json` (3 thành viên đang làm). Tên vai trò viết đúng như `data.json`. Không hiện `engine`, `autonomy`, `skills` hay nhân sự đã nghỉ. Tiếng Việt không lỗi chính tả.

### D. Việc Sói không làm trong task này

- Không sửa `office.html`, kể cả thêm link ngược sang `company.html` (rủi ro 4).
- Không thêm section, câu chữ, ảnh hay biểu tượng mạng xã hội ngoài những gì file này ghi.
- Nếu thấy chữ nào khó đặt vào bố cục, báo Anna sửa file này, không tự viết lại câu.
