# Trang giới thiệu Văn phòng Agent: phân tích yêu cầu và kế hoạch

- **Người viết:** Anna (BA Lead)
- **Ngày:** 09/12/2026
- **Yêu cầu gốc (CTO):** "Anh cần dựng 1 file HTML giới thiệu về văn phòng của chúng ta."

---

## 1. Hiểu yêu cầu

Cần làm **một file HTML duy nhất** (`office.html`) giới thiệu văn phòng agent: văn phòng là gì, làm việc ra sao, gồm những ai. Mở file bằng trình duyệt là xem được, không cần server hay bước build.

### Dữ liệu sẵn có trong repo (nguồn chính thức)

| Nguồn | Nội dung |
|---|---|
| `.office/team/*.yaml` | Hồ sơ nhân sự: nickname, role, engine, skills, autonomy, hiredAt, retiredAt |
| `.office/memory/*.md` | Sổ tay từng người |
| Git log (`office: tuyển …`, `office: … nghỉ việc`) | Lịch sử văn phòng |

Nhân sự tính đến 09/12/2026:

| Tên | Vai trò | Engine | Quyền tự chủ | Skills | Trạng thái |
|---|---|---|---|---|---|
| Anna | BA Lead | claude | edit_files | setup-matt-pocock-skills, research, find-skills | Đang làm (từ 09/12/2026) |
| Chung | Dev Backend | claude | edit_files | setup-matt-pocock-skills | Đang làm (từ 09/12/2026) |
| Sói | Dev Frontend | codex | run_commands | — | Đang làm (từ 09/12/2026) |
| Annie | BA | claude | edit_files | research | Đã nghỉ (09/12/2026) |

### Cách văn phòng vận hành (lấy từ quy tắc làm việc)
- Mỗi nhân viên là một AI agent, có vai trò, engine và skill riêng.
- Mỗi việc chạy trên **git worktree và branch riêng** (`office/<tên>/<số-việc>-<slug>`).
- Agent **không** push, merge hay đổi branch. Văn phòng commit và push thay agent.
- Agent báo cáo bằng tiếng Việt, cuối mỗi việc có tóm tắt và lưu ý cho CTO.
- Mỗi agent có sổ tay (memory) ghi lại việc đã làm và điều rút ra.

## 2. Giả định (CTO xác nhận hoặc sửa)

| # | Giả định | Nếu sai thì ảnh hưởng gì |
|---|---|---|
| G1 | Người xem là **nội bộ** (CTO, thành viên mới, người ghé thăm repo), không phải trang marketing công khai | Nếu công khai thì cần thêm phần copywriting, SEO và logo/brand |
| G2 | Viết bằng **tiếng Việt** | Nếu cần song ngữ thì Sói làm thêm nút chuyển ngôn ngữ |
| G3 | **Một file tự chứa**: CSS/JS inline, không dùng CDN, không cần mạng | Nếu được dùng CDN thì có thể dùng Tailwind hoặc font ngoài |
| G4 | Nội dung **cập nhật tay**, không tự đọc `.yaml` lúc chạy (file HTML mở trực tiếp không đọc được file local) | Nếu muốn tự động thì cần script generate (xem "Mở rộng" ở mục 5) |
| G5 | Đặt file ở gốc repo: `office.html` | Đổi đường dẫn không tốn công |
| G6 | Có hiển thị cả **nhân sự đã nghỉ** (Annie) trong mục lịch sử | Bỏ đi nếu CTO không muốn |

## 3. Phạm vi nội dung (các section của trang)

1. **Hero:** tên văn phòng, một câu mô tả ("Văn phòng nơi các AI agent làm việc như một team phần mềm"), số nhân sự đang làm.
2. **Văn phòng là gì:** 2–3 đoạn ngắn về mô hình (CTO giao việc, agent nhận việc và làm trên worktree riêng, văn phòng commit/push).
3. **Đội ngũ:** mỗi người một thẻ gồm avatar chữ cái đầu, tên, vai trò, engine (badge claude/codex), skills (tag) và ngày vào làm.
4. **Quy trình làm việc:** sơ đồ 4–5 bước: CTO giao việc → BA phân tích và lập kế hoạch → Dev thực hiện trên branch riêng → Văn phòng commit/push → CTO review.
5. **Quy tắc văn phòng:** danh sách ngắn (worktree riêng, không push/merge, báo cáo tiếng Việt, có sổ tay).
6. **Dòng thời gian:** các mốc tuyển dụng và nghỉ việc trong ngày 09/12/2026.
7. **Footer:** ngày cập nhật, nguồn dữ liệu (`.office/team`).

**Ngoài phạm vi:** backend, form liên hệ, đăng nhập, deploy hosting.

## 4. Yêu cầu phi chức năng

- Một file `.html`, mở bằng double-click chạy được trên Chrome, Safari và Firefox bản mới.
- Responsive: đọc tốt ở 375px (mobile) và 1440px (desktop).
- Hỗ trợ dark mode theo `prefers-color-scheme`.
- HTML ngữ nghĩa (`header/main/section/footer`), tương phản đạt WCAG AA, có `lang="vi"`.
- Dung lượng dưới 100 KB, không gọi tài nguyên ngoài.

## 5. Kế hoạch và phân công

| Task | Người làm | Mô tả | Đầu ra | Phụ thuộc |
|---|---|---|---|---|
| T1 | **Anna** | Chốt spec (file này) và viết nội dung chữ cho từng section | `docs/office-intro/noi-dung.md` | CTO trả lời mục 2 |
| T2 | **Chung** | Chuẩn hoá dữ liệu nhân sự từ `.office/team/*.yaml` thành một khối JSON (mảng `team` và mảng `timeline`) để Sói nhúng vào `<script type="application/json">` trong HTML. Kiểm tra số liệu khớp yaml và git log | `docs/office-intro/data.json` | Không có (làm song song với T1) |
| T3 | **Sói** | Dựng `office.html`: layout, CSS, render thẻ đội ngũ và timeline từ khối JSON nhúng, dark mode, responsive | `office.html` | T1, T2 (có thể dựng khung trước bằng dữ liệu giả) |
| T4 | **Chung** | Review kỹ thuật: HTML hợp lệ, không có request ra ngoài, dung lượng, không lộ thông tin nhạy cảm (email, đường dẫn máy) | Comment review | T3 |
| T5 | **Anna** | Nghiệm thu theo checklist ở mục 6, rồi báo CTO | Báo cáo nghiệm thu | T3, T4 |

**Thứ tự làm:** T1 ∥ T2 ∥ (T3 dựng khung) → T3 hoàn thiện → T4 → T5.

**Mở rộng (chưa làm, cần CTO đồng ý):** script nhỏ (Chung) đọc `.office/team/*.yaml` và tự sinh lại khối JSON trong `office.html` mỗi khi tuyển hoặc nghỉ người, để trang không bị cũ.

## 6. Tiêu chí nghiệm thu

- [ ] Mở `office.html` trực tiếp (giao thức `file://`) hiển thị đủ 7 section, console không có lỗi.
- [ ] Đội ngũ hiển thị đúng 3 người đang làm (Anna, Chung, Sói), khớp với `.office/team/*.yaml`.
- [ ] Annie chỉ xuất hiện trong timeline/lịch sử, có ghi rõ là đã nghỉ.
- [ ] Ở 375px không bị cuộn ngang. Ở 1440px thẻ nhân sự xếp dạng lưới.
- [ ] Dark mode tự đổi theo cài đặt hệ điều hành.
- [ ] Tab Network không có request nào ra ngoài.
- [ ] Không chứa email, đường dẫn tuyệt đối trên máy hay token.
- [ ] Toàn bộ nội dung bằng tiếng Việt, không lỗi chính tả.

## 7. Câu hỏi mở cho CTO

1. Văn phòng có **tên chính thức hoặc logo** chưa? Nếu chưa, đề xuất tạm dùng tên "Văn phòng Agent".
2. Trang chỉ dùng **nội bộ** hay sẽ công khai (G1)?
3. Có muốn làm luôn **script tự sinh dữ liệu** (mục Mở rộng) không?
4. Có tông màu hoặc phong cách anh thích không? Nếu không, Sói tự chọn phong cách tối giản, hiện đại.

## 8. Điều chỉnh sau phản hồi của CTO (09/12/2026, việc #7)

**Sai sót:** ở việc #6, Anna tự viết `office.html` (việc của Sói), tự review kỹ thuật (việc của Chung) rồi tự nghiệm thu. Biên bản `nghiem-thu.md` còn ghi sai người làm T3. Biên bản đó đã bị đánh dấu không còn hiệu lực.

**Ranh giới vai trò từ nay:**

| Vai trò | Làm | Không làm |
|---|---|---|
| BA (Anna) | Phân tích yêu cầu, spec, nội dung chữ, tiêu chí nghiệm thu, điều phối, nghiệm thu theo góc nhìn nghiệp vụ | Viết HTML/CSS/JS hay code nói chung, review kỹ thuật |
| Dev Frontend (Sói) | T3: dựng và sở hữu `office.html` | — |
| Dev Backend (Chung) | T2: dữ liệu. T4: review kỹ thuật | — |

Nếu đến lượt mà dev chưa nhận việc, Anna **báo CTO chờ**, không tự làm thay.

### Giao việc lại

| Task | Người làm | Đầu vào | Đầu ra | Trạng thái |
|---|---|---|---|---|
| T2' | **Chung** | `.office/team/*.yaml`, git log | Xác nhận hoặc sửa `docs/office-intro/data.json` | Chờ CTO giao |
| T3' | **Sói** | Mục 3, 4, 6 của file này; `noi-dung.md`; `data.json` | `office.html` do Sói làm và chịu trách nhiệm | Chờ CTO giao |
| T4' | **Chung** | `office.html` của Sói | Review kỹ thuật (HTML hợp lệ, không request ngoài, dung lượng, không lộ thông tin nhạy cảm) | Sau T3' |
| T5' | **Anna** | Kết quả T3', T4' | Biên bản nghiệm thu mới theo checklist mục 6 | Sau T4' |

**Về file `office.html` Anna đã viết (cần CTO quyết):**
- **(a) Đề xuất:** xoá file, Sói dựng lại từ đầu theo spec. Như vậy sản phẩm thuộc về đúng người và Sói không bị bó bởi code của BA.
- (b) Giữ file làm bản nháp tham khảo. Sói được toàn quyền viết lại, và sau khi Sói nhận thì file được tính là của Sói.

Anna chưa xoá file vì đây là quyết định của CTO.

### Cập nhật 09/12/2026 (việc #8)

CTO đã xác nhận các thay đổi ở mục này và chọn phương án **(a)**. Sói ghi đè `office.html` bằng bản tự viết mới, Anna không tự xoá file. Đầu vào chi tiết cho từng dev nằm ở `docs/office-intro/giao-viec.md`.

| Task | Người làm | Trạng thái |
|---|---|---|
| T2' | Chung | Đã chuyển đầu vào, chờ Chung nhận |
| T3' | Sói | Đã chuyển đầu vào, chờ Sói nhận |
| T4' | Chung | Chờ T3' |
| T5' | Anna | Chờ T4' |
