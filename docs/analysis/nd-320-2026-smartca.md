# Đánh giá tác động của NĐ 320/2026/NĐ-CP đối với dịch vụ SmartCA

- **Người phân tích:** Anna (BA Lead)
- **Ngày:** 10/12/2026
- **Trạng thái:** ⛔ **CHƯA HOÀN THÀNH: chưa xác minh được văn bản**

## Trạng thái xác minh

Chưa tìm được NĐ 320/2026/NĐ-CP từ nguồn nào. Phiên làm việc ngày 10/12/2026 không có quyền truy cập web: lệnh tìm kiếm và lệnh mở trang tới thuvienphapluat.vn, vanban.chinhphu.vn đều bị từ chối. Repo cũng không có tài liệu nào về văn bản này hay về SmartCA.

Vì vậy, file này **không đưa ra khẳng định pháp lý nào**. Hiện chưa biết:
- NĐ 320/2026/NĐ-CP có tồn tại không, có thuộc lĩnh vực chữ ký số / dịch vụ tin cậy không;
- ngày ban hành, ngày hiệu lực, văn bản bị thay thế hoặc sửa đổi;
- các văn bản liên quan có thể có (Luật Giao dịch điện tử 2023, NĐ 130/2018, NĐ 23/2025, quy định về bảo vệ dữ liệu cá nhân) còn hiệu lực đến ngày 10/12/2026 hay không.

Không có trích dẫn nào được viết theo trí nhớ. Mục 1–5 để trống, chờ có nguồn. Mục 6 viết được ngay vì không cần căn cứ pháp lý.

## Cần gì để hoàn thành (chọn một)

1. Cấp quyền WebSearch/WebFetch cho phiên phân tích. BA sẽ tra vanban.chinhphu.vn, vbpl.vn, congbao.chinhphu.vn, thuvienphapluat.vn, mst.gov.vn, neac.gov.vn.
2. Hoặc gửi toàn văn NĐ 320/2026 (PDF hoặc link nội bộ). Khi đó nguồn sẽ được ghi là "tài liệu do CTO cung cấp".

---

## 1. Tóm tắt Nghị định
> ⏳ Chờ xác minh văn bản. Sẽ gồm: phạm vi, đối tượng áp dụng, hiệu lực, văn bản bị thay thế hoặc sửa đổi, mỗi ý có trích điều khoản và link nguồn.

## 2. Bảng đối chiếu điều khoản với SmartCA
> ⏳ Chờ xác minh văn bản. Khung bảng đã chốt:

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
> ⏳ Cần cả văn bản (mục 1–2) lẫn thông tin hiện trạng SmartCA (mục 6). Sẽ chia theo: pháp lý/quy trình, sản phẩm/kỹ thuật, vận hành, khách hàng. Mục nào chưa có hiện trạng sẽ ghi **[Giả định]**.

## 4. Mốc thời hạn và lộ trình chuyển tiếp
> ⏳ Chờ điều khoản hiệu lực và điều khoản chuyển tiếp của Nghị định.

## 5. Rủi ro và khuyến nghị ưu tiên
> ⏳ Chờ mục 2–4. Rủi ro duy nhất đã xác định được lúc này là **rủi ro quy trình**: chưa có văn bản gốc thì mọi đánh giá tác động đều không có căn cứ. Khuyến nghị P0: lấy văn bản gốc trước khi ra bất kỳ quyết định sản phẩm nào.

## 6. Câu hỏi cần CTO hoặc đội SmartCA xác nhận

**Về văn bản và mục đích**
1. Anh có số hiệu, ngày ban hành hoặc bản PDF của NĐ 320/2026/NĐ-CP không? Anh biết văn bản này từ đâu (Công báo, công văn của Bộ KH&CN, tin tức)?
2. Mục đích đánh giá là gì: tuân thủ cho dịch vụ của mình, đánh giá đối thủ, hay chuẩn bị cho một hợp đồng hoặc đấu thầu?
3. Hạn chót cần kết quả, và ai là người đọc cuối (CTO, ban pháp chế, hay khách hàng)?

**Về SmartCA**
4. SmartCA là dịch vụ nội bộ của ta hay của đối thủ (ví dụ VNPT SmartCA)? Nếu là đối thủ thì chỉ dùng được thông tin công khai.
5. Giấy phép hiện có: đơn vị đã được cấp phép cung cấp dịch vụ chứng thực chữ ký số công cộng chưa, và được cấp riêng cho ký số từ xa chưa? Số và hạn giấy phép?
6. HSM: hãng, model, chứng nhận (FIPS 140-2/3, Common Criteria EAL4+…), triển khai on-prem hay cloud, có DR không?
7. Ký số từ xa: có kiến trúc SAM/SCAL không, chuẩn nào (EN 419241, CEN/TS 419221…)? Người ký được xác thực bằng gì (OTP, app, sinh trắc)?
8. eKYC: tự làm hay thuê ngoài? Có đối soát với CSDL quốc gia về dân cư, CCCD gắn chip hoặc VNeID không?
9. Nhật ký và lưu trữ: log ký lưu bao lâu, có chống sửa không, lưu ở đâu (trong hay ngoài Việt Nam)?
10. Dữ liệu cá nhân: đã lập hồ sơ đánh giá tác động xử lý dữ liệu cá nhân chưa? Có chuyển dữ liệu ra nước ngoài không?
11. Hiện đang có nghĩa vụ báo cáo định kỳ nào với cơ quan quản lý (NEAC hoặc Bộ KH&CN), theo mẫu nào?
12. Quy mô: số thuê bao đang hoạt động, nhóm khách hàng chính (cá nhân, doanh nghiệp, cơ quan nhà nước)? Dùng để ước lượng tác động khi phải định danh lại hoặc cấp lại chứng thư.

---

## Nguồn đã tham khảo
- Chưa mở được nguồn nào (truy cập web bị chặn trong phiên 10/12/2026).
