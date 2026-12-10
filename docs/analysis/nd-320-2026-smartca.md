# Đánh giá tác động của NĐ 320/2026/NĐ-CP đối với dịch vụ SmartCA

- **Người phân tích:** Anna (BA Lead)
- **Người đọc:** CTO
- **Mục đích:** đánh giá tuân thủ và lập báo cáo GAP cho SmartCA (dịch vụ của mình)
- **Cập nhật:** 10/12/2026 (lần 2)
- **Trạng thái:** ⛔ **DỪNG: chưa xác minh được văn bản. Phần 1–5 chưa viết, theo chỉ đạo của CTO ("không tìm thấy thì ghi rõ và dừng, không suy đoán").**

## Kết luận (đọc phần này trước)

1. **Chưa có căn cứ để khẳng định NĐ 320/2026/NĐ-CP tồn tại.** Ở lần 2 này, WebSearch và WebFetch vẫn bị hệ thống từ chối ("don't ask mode"), dù CTO đã đồng ý cấp quyền. Vì vậy em không mở được nguồn chính thống nào.
2. **Tài liệu nội bộ cũng không xác minh được số hiệu này.** Danh mục văn bản của dự án SAM (cập nhật 28/10/2026) ghi NĐ 320/2026 là văn bản *"sửa NĐ 69/2024, theo checklist v1.0"*, đồng thời ghi *"Không tìm thấy trên vanban.chinhphu.vn – cần kiểm tra lại số hiệu"*.
   Bằng chứng: `/Users/aragorn/Work/si.lineca.smartca-sam/WORKING/30.Reference/20.Technical/Phap-ly/Danh_muc_van_ban.md` (dòng 56). Bản trùng: `/Users/aragorn/Work/PM_Copilot/NĐ-23/References/Danh_muc_van_ban.md`.
3. **Nếu đúng là văn bản sửa NĐ 69/2024**, thì đó là văn bản về *định danh và xác thực điện tử*, không phải văn bản chính về chữ ký số / dịch vụ tin cậy. Nó chỉ chạm tới SmartCA ở mảng eKYC và xác thực người ký. Đây là thông tin nội bộ, **chưa xác minh**, nên em không dùng làm căn cứ.
4. **Đề xuất:** (a) cho chạy lại phiên phân tích với quyền web thực sự được bật, hoặc gửi bản PDF; hoặc (b) chuyển phạm vi sang **GAP theo NĐ 23/2025/NĐ-CP** (văn bản chính về chữ ký điện tử và dịch vụ tin cậy). Với NĐ 23/2025, bản PDF chính thức đã có trên máy và đội SAM đã có checklist GAP sẵn, nên làm được ngay mà không cần web (xem mục 6, câu 2).

## Trạng thái xác minh

| Nguồn | Kết quả lần 2 (10/12/2026) |
|---|---|
| WebSearch "Nghị định 320/2026/NĐ-CP" | Bị từ chối (quyền) |
| WebFetch thuvienphapluat.vn, vanban.chinhphu.vn, vbpl.vn (trang tìm kiếm theo số hiệu) | Bị từ chối (quyền), không tải được trang nào |
| Tìm "320/2026" trong toàn bộ `/Users/aragorn/Work` (md, txt, html, tên file) | Chỉ thấy 2 dòng trong 2 bản danh mục nêu ở mục Kết luận. Không có bản PDF hay toàn văn |
| Thư mục văn bản pháp lý nội bộ `…/si.lineca.smartca-sam/WORKING/30.Reference/20.Technical/Phap-ly/` | Có NĐ 23/2025, NĐ 15/2026, NĐ 69/2024, NĐ 68/2024, NĐ 356/2025, NĐ 331/2026, NĐ 333/2026. **Không có NĐ 320/2026** |
| Checklist gốc nhắc tới NĐ 320: `…/si.lineca.smartca-sam/WORKING/20.Development/60.QA/10.Checklist/Checklist_nang cap ND_23_v1.0.xlsx` | File xlsx, chưa đọc được trong phiên này. Đây là nơi số hiệu "320/2026" xuất hiện đầu tiên. Cần người viết checklist cho biết lấy số hiệu từ đâu |

Không có trích dẫn pháp lý nào trong file này được viết theo trí nhớ.

---

## 1. Tóm tắt Nghị định
> ⛔ Dừng. Chưa có văn bản gốc.

## 2. Bảng đối chiếu điều khoản với SmartCA
> ⛔ Dừng. Khung bảng giữ nguyên để dùng khi có văn bản:

| Mảng | Điều khoản (nguồn) | Yêu cầu | Tác động tới SmartCA | Mức |
|---|---|---|---|---|
| Điều kiện cấp phép, chứng thư số của CA | — | — | — | — |
| Ký số từ xa (HSM, xác thực người ký, SAM/SCAL) | — | — | — | — |
| Định danh eKYC | — | — | — | — |
| Lưu trữ khóa và nhật ký | — | — | — | — |
| Bảo vệ dữ liệu cá nhân | — | — | — | — |
| Chuẩn kỹ thuật | — | — | — | — |
| Nghĩa vụ báo cáo | — | — | — | — |
| Chế tài | — | — | — | — |

## 3. Khoảng trống so với hiện trạng
> ⛔ Dừng. Chưa có yêu cầu của Nghị định để đối chiếu.
>
> Nguồn hiện trạng đã xác định, sẽ dùng làm bằng chứng khi tiếp tục (chưa đọc chi tiết, chưa rút ra nhận định nào):
> - Mã nguồn và tài liệu dịch vụ ký: `/Users/aragorn/Work/SmartCA/WORKING/20.Development/40.Code/10.Code/SignService.v2/`
> - SAM 2.0, audit AVA_VAN.5: `/Users/aragorn/Work/si.lineca.smartca-sam/WORKING/`, `/Users/aragorn/Work/PM_Copilot/NĐ-23/Audit_SAM_2.0_rev-0.10_PP_AVA-VAN.5_va_ke-hoach.md`
> - Checklist GAP sẵn có: `…/si.lineca.smartca-sam/WORKING/20.Development/60.QA/10.Checklist/Checklist_nang cap ND_23_v1.0.xlsx`, `…/20-Checklist_GAP_QCVN137.xlsx`
> - Sơ đồ kiến trúc: `/Users/aragorn/Work/.archify/architecture-smartca-20261204-121600/smartca-architecture.html`
> - Tài liệu kiểm định, hạ tầng: `/Users/aragorn/Work/SmartCA_Doc/WORKING/Tổng hợp/07.Kiểm_định/`
> - TSA: `/Users/aragorn/Work/TSA/`, `/Users/aragorn/Work/TSA_Doc/`

## 4. Mốc thời hạn và lộ trình chuyển tiếp
> ⛔ Dừng. Chưa có điều khoản hiệu lực và điều khoản chuyển tiếp.

## 5. Rủi ro và khuyến nghị ưu tiên
> ⛔ Chưa đánh giá rủi ro tuân thủ được. Chỉ nêu các rủi ro về quy trình:

| Ưu tiên | Rủi ro | Khuyến nghị |
|---|---|---|
| P0 | Số hiệu "320/2026" có thể bị ghi sai ngay từ checklist v1.0. Khi đó cả báo cáo này lẫn các hạng mục SAM dựa trên checklist sẽ bám vào một văn bản không tồn tại | Hỏi người lập checklist v1.0 xem lấy số hiệu từ đâu. Xác minh trên vanban.chinhphu.vn hoặc congbao.chinhphu.vn trước khi ra quyết định sản phẩm |
| P0 | Phiên phân tích chưa có quyền web dù CTO đã đồng ý, nên lần chạy sau sẽ bị chặn lại như lần này | Bật quyền WebSearch/WebFetch trong cấu hình phiên (ngoài "don't ask mode"), hoặc gửi PDF |

---

## 6. Câu hỏi còn mở

1. **Nguồn văn bản:** anh hoặc người lập `Checklist_nang cap ND_23_v1.0.xlsx` biết số hiệu NĐ 320/2026 từ đâu (Công báo, công văn của Bộ KH&CN hoặc Bộ Công an, dự thảo, tin tức)? Nếu có PDF thì gửi giúp em. Có thể đây là **dự thảo** hoặc số hiệu bị ghi nhầm không?
2. **Phạm vi:** nếu chưa xác minh được NĐ 320, anh có muốn em chuyển sang làm GAP SmartCA theo **NĐ 23/2025/NĐ-CP** (cùng NĐ 15/2026 sửa đổi và QCVN 137:2025) không? Bản PDF chính thức của các văn bản này đã có trên máy, nên làm được ngay mà không cần web.
3. **Quyền web:** anh xác nhận giúp cấu hình phiên đã thật sự cho phép WebSearch/WebFetch chưa. Lần 2 vẫn bị từ chối do "don't ask mode".
4. **Hạn chót** cần bản báo cáo?

---

## Nguồn đã tham khảo
- `/Users/aragorn/Work/si.lineca.smartca-sam/WORKING/30.Reference/20.Technical/Phap-ly/Danh_muc_van_ban.md` (danh mục văn bản, cập nhật 28/10/2026; dòng 56 nói về NĐ 320/2026)
- `/Users/aragorn/Work/PM_Copilot/NĐ-23/References/Danh_muc_van_ban.md` (bản trùng)
- Chưa mở được nguồn web chính thống nào (bị từ chối quyền trong phiên 10/12/2026, lần 1 và lần 2).
