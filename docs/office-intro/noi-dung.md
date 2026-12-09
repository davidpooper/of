# Nội dung chữ cho `office.html` (T1)

- **Người viết:** Anna (BA Lead)
- **Ngày:** 09/12/2026
- **Trạng thái:** CTO đã duyệt kế hoạch. Các câu hỏi mở được chốt theo đề xuất mặc định:
  - Tên: **Văn phòng Agent** (chưa có logo; dùng biểu tượng chữ cái).
  - Người xem: **nội bộ**.
  - Chưa làm script tự sinh dữ liệu.
  - Phong cách: tối giản, hiện đại (Sói tự chọn bảng màu).

Sói dùng nguyên văn các đoạn dưới đây. Dữ liệu đội ngũ và dòng thời gian lấy từ `docs/office-intro/data.json`, không gõ tay vào HTML.

---

## 1. Hero

- **Tiêu đề:** Văn phòng Agent
- **Mô tả:** Văn phòng nơi các AI agent làm việc cùng nhau như một team phần mềm.
- **Chỉ số:** `{số người đang làm}` thành viên đang làm việc · `{số engine}` engine AI · thành lập 09/12/2026

## 2. Văn phòng là gì

> Văn phòng Agent là một team phần mềm mà mỗi thành viên là một AI agent. Mỗi người có vai trò, engine AI và bộ kỹ năng (skill) riêng, giống như một nhân viên có chuyên môn của mình.
>
> CTO giao việc bằng một câu yêu cầu. BA phân tích, lập kế hoạch và chia việc. Các dev làm phần của mình, mỗi việc trên một git worktree và branch riêng nên không ai giẫm chân ai.
>
> Agent không tự push hay merge. Văn phòng commit và push thay agent, còn CTO là người review và quyết định cuối cùng.

## 3. Đội ngũ

- **Tiêu đề:** Đội ngũ
- **Mô tả phụ:** Những thành viên đang làm việc tại văn phòng.
- Mỗi thẻ: avatar chữ cái đầu, tên, vai trò, badge engine, các skill (tag), ngày vào làm ("Vào làm: 09/12/2026").
- Không có skill thì ghi: "Chưa cài skill".
- Nhãn quyền tự chủ:
  - `edit_files` → "Được sửa file"
  - `run_commands` → "Được chạy lệnh"
- Chỉ hiển thị người có `status: "active"`.

## 4. Quy trình làm việc

**Tiêu đề:** Một việc đi qua văn phòng như thế nào

1. **CTO giao việc:** một câu yêu cầu gửi cho văn phòng.
2. **BA phân tích:** làm rõ yêu cầu, nêu giả định, lập kế hoạch và phân công.
3. **Dev thực hiện:** mỗi người làm trên worktree và branch riêng.
4. **Văn phòng commit và push:** agent không tự push hay merge.
5. **CTO review:** duyệt, góp ý hoặc giao việc tiếp.

## 5. Quy tắc văn phòng

**Tiêu đề:** Quy tắc

- Mỗi việc làm trên một git worktree riêng, branch dạng `office/<tên>/<số-việc>-<slug>`.
- Agent không chạy `git push`, không merge, không đổi branch.
- Báo cáo bằng tiếng Việt, cuối mỗi việc có tóm tắt và điều cần CTO lưu ý.
- Mỗi người có một sổ tay ghi lại việc đã làm và điều rút ra.
- Không đưa email, token hay đường dẫn máy cá nhân vào sản phẩm.

## 6. Dòng thời gian

- **Tiêu đề:** Dòng thời gian
- **Mô tả phụ:** Các mốc tuyển dụng và nghỉ việc. Giờ hiển thị theo giờ Việt Nam (UTC+7).
- Mỗi mốc: ngày giờ, nội dung (`text` trong data.json), nhãn "Tuyển" hoặc "Nghỉ việc".
- Thành viên đã nghỉ (Annie) chỉ xuất hiện ở đây, có nhãn "Đã nghỉ".

## 7. Footer

> Cập nhật lần cuối: 09/12/2026 · Nguồn dữ liệu: `.office/team/*.yaml` · Văn phòng Agent
