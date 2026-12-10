# Đánh giá tác động của NĐ 320/2026/NĐ-CP đối với dịch vụ SmartCA

- **Người phân tích:** Anna (BA Lead)
- **Người đọc:** CTO
- **Mục đích:** đánh giá tuân thủ và lập báo cáo GAP cho SmartCA (dịch vụ của mình)
- **Cập nhật:** 10/12/2026 (lần 3)
- **Trạng thái:** 🟡 **Bản GAP v1, đủ 6 phần.** Đã xác minh văn bản trên vanban.chinhphu.vn. Nội dung từng điều khoản lấy từ nguồn thứ cấp vì chưa đọc được PDF gốc (file quá 10 MB, công cụ đọc web không mở được). Cần đối chiếu PDF gốc trước khi dùng làm căn cứ pháp lý chính thức (xem mục 5, P0-1).

## Kết luận (đọc phần này trước)

1. **Văn bản có thật, số hiệu đúng.** NĐ 320/2026/NĐ-CP, ký ngày 13/08/2026, **có hiệu lực từ 28/09/2026**, tức đã có hiệu lực được hơn 2 tháng. Văn bản sửa đổi NĐ 69/2024 về **định danh và xác thực điện tử**. Checklist v1.0 ghi đúng số hiệu. Dòng *"Không tìm thấy trên vanban.chinhphu.vn"* trong danh mục văn bản SAM mới là chỗ sai và cần sửa.
2. **NĐ 320 không quy định gì về chữ ký số, chứng thư số hay dịch vụ tin cậy.** Trong các phần đã đọc được, các mảng giấy phép CA, HSM/SAM, chuẩn ký số không bị NĐ 320 tác động; các mảng này vẫn theo NĐ 23/2025 và NĐ 15/2026.
3. **SmartCA bị tác động qua luồng VNeID.** SmartCA kết nối hệ thống định danh của Bộ Công an (qua AgentGW, dịch vụ `SignService.Core.VNeID.Api`) để eKYC khi cấp chứng thư và để làm trung gian xác thực cho merchant. Điều 18 mới của NĐ 69 (do Điều 10 NĐ 320 thay thế) đặt ra 4 nghĩa vụ trực tiếp cho đơn vị kết nối:
   - an ninh mạng hệ thống tối thiểu **cấp độ 3**;
   - kết nối **thông qua tổ chức cung cấp dịch vụ xác thực điện tử**;
   - **lưu và cung cấp lịch sử khai thác** để hiển thị cho công dân trên VNeID;
   - **không được chia sẻ tiếp** thông tin đã xác thực cho tổ chức khác, trừ khi chủ thể yêu cầu hoặc luật quy định khác.
4. **GAP nghiêm trọng nhất (P0):**
   - Luồng merchant chuyển nguyên văn `userInfo` (thông tin công dân) từ Bộ Công an sang merchant. Việc này có nguy cơ vi phạm nghĩa vụ không chia sẻ tiếp ở mục 3.
   - Các lệnh gọi sang AgentGW và sang merchant **tắt kiểm tra chứng chỉ TLS**. Endpoint `get-transaction` **không xác thực bên gọi**. Hai điểm này khó qua được yêu cầu an ninh mạng cấp độ 3 và đợt kiểm tra an ninh trước khi kết nối.
5. **Việc cần CTO quyết định:** (a) giao người tải PDF gốc để đối chiếu; (b) tạm khóa hoặc rà soát pháp lý luồng merchant pass-through; (c) xác nhận hồ sơ pháp lý của kết nối VNeID hiện tại (xem mục 6).

## Trạng thái xác minh nguồn

| Nguồn | Loại | Kết quả |
|---|---|---|
| [vanban.chinhphu.vn docid=219189](https://vanban.chinhphu.vn/?pageid=27160&docid=219189) | **Chính thống** | Đọc được thông tin văn bản: số hiệu, trích yếu, người ký, ngày ban hành, ngày hiệu lực, link PDF |
| [PDF toàn văn (datafiles.chinhphu.vn)](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/8/320_2026_nd-cp_13082026-signed.signed.pdf) | **Chính thống** | **Không đọc được:** lỗi `maxContentLength size of 10485760 exceeded`. Bash/curl bị từ chối (don't ask mode) |
| [expertis.vn](https://expertis.vn/van-ban/nghi-dinh-320-2026-nd-cp-dinh-danh-va-xac-thuc-dien-tu/) | Thứ cấp, có văn bản nguyên văn | Có nguyên văn **Điều 1 đến giữa Điều 14** (điểm b khoản 3). Điều 15 đến 20 và Phụ lục bị cắt |
| [LSVN](https://lsvn.vn/quy-dinh-moi-ve-dinh-danh-va-xac-thuc-dien-tu-a177636.html), [VOV](https://vov.gov.vn/chinh-phu-ban-hanh-quy-dinh-moi-ve-dinh-danh-va-xac-thuc-dien-tu-dtnew-1159394), [Sức khỏe & Đời sống](https://phapluat.suckhoedoisong.vn/thay-doi-quan-trong-quy-dinh-ve-dinh-danh-dien-tu-va-xac-thuc-dien-tu-tu-28-9-283484.html), [VNA](https://chinhsachcuocsong.vnanet.vn/quy-dinh-moi-ve-dinh-danh-va-xac-thuc-dien-tu/93597.html) | Báo chí | Dùng để đối chiếu chéo Điều 3, 4, 7, 8 của NĐ 69 sửa đổi. Nội dung khớp với expertis.vn |
| [KPMG Việt Nam](https://kpmg.com/vn/vi/insights/2026/09/decree-320-on-electronic-identification-and-authentication.html) | Phân tích tư vấn | Xác nhận ngày hiệu lực. Nêu hạn **31/12/2026** cho nền tảng số quốc gia tích hợp tài khoản định danh |
| thuvienphapluat.vn | Thứ cấp | HTTP 403, không đọc được |

**Quy ước trong file:** "Điều X NĐ 320" là điều của nghị định sửa đổi. "Điều Y NĐ 69 mới" là điều của NĐ 69/2024 sau khi sửa. Mọi trích dẫn điều khoản đều lấy từ nguồn ở bảng trên, không viết theo trí nhớ. Điều khoản nào chỉ có ở nguồn thứ cấp thì **phải đối chiếu PDF gốc** trước khi dùng làm căn cứ.

---

## 1. Tóm tắt Nghị định

| Mục | Nội dung | Nguồn |
|---|---|---|
| Số hiệu | 320/2026/NĐ-CP | vanban.chinhphu.vn |
| Trích yếu | "Sửa đổi, bổ sung một số điều của Nghị định số 69/2024/NĐ-CP ngày 25 tháng 6 năm 2024 của Chính phủ quy định về định danh và xác thực điện tử" | vanban.chinhphu.vn |
| Cơ quan ban hành / người ký | Chính phủ / Hồ Quốc Dũng | vanban.chinhphu.vn |
| Ngày ban hành | 13/08/2026 | vanban.chinhphu.vn |
| Ngày hiệu lực | **28/09/2026** | vanban.chinhphu.vn, KPMG |
| Toàn văn | PDF tại datafiles.chinhphu.vn (link ở bảng nguồn) | vanban.chinhphu.vn |

**Cấu trúc sửa đổi** (theo nguyên văn trên expertis.vn, đối chiếu một phần với LSVN và VOV):

| Điều NĐ 320 | Sửa gì trong NĐ 69/2024 | Nội dung chính |
|---|---|---|
| Điều 1 | Thêm khoản 12, 13 vào Điều 3 | Định nghĩa "tài khoản hưởng an sinh xã hội". Cơ quan vận hành hệ thống định danh là "đơn vị trực thuộc Bộ Công an" |
| Điều 2 | Sửa khoản 4 Điều 4 | Không yêu cầu nộp bản chính hoặc bản sao giấy tờ đã tích hợp trên VNeID. Miễn, giảm phí khi làm thủ tục qua VNeID |
| Điều 3 | Thay Điều 7 | Đối tượng được cấp tài khoản: công dân, **người nước ngoài** nhập cảnh hoặc cư trú hợp pháp, **tổ chức** (hai nhóm sau được cấp "không phân biệt theo mức độ") |
| Điều 4 | Thay Điều 8 | Tự động đồng bộ giấy tờ (trong 24 giờ). Bên thứ ba khai thác phải được chủ thể đồng ý |
| Điều 5 | Thay Điều 9 | Phạm vi dùng tài khoản mức 01 và 02. Khuyến khích đăng nhập bằng tài khoản định danh trong tín dụng, viễn thông, thương mại điện tử. Dùng danh tính điện tử có giá trị tương đương xuất trình giấy tờ |
| Điều 6 | Thay Điều 11 | Thủ tục cấp cho người nước ngoài, có thu ảnh khuôn mặt và vân tay |
| Điều 7 | Sửa Điều 13 | Thời hạn cấp tài khoản cho người nước ngoài và tổ chức |
| Điều 8 | Sửa Điều 15 | **Tự động khóa** tài khoản khi căn cước điện tử bị khóa, thuê bao không còn chính chủ, hoặc tổ chức giải thể hay phá sản |
| Điều 9 | Thay Điều 16 | Thẩm quyền cấp và khóa tài khoản |
| **Điều 10** | **Thay Điều 18** | **Kết nối với hệ thống định danh và xác thực điện tử.** Đây là điều tác động trực tiếp tới SmartCA |
| Điều 11, 12 | Sửa Điều 24, 25 | Hồ sơ và thời hạn cấp hoặc thay đổi Giấy xác nhận đủ điều kiện kinh doanh **dịch vụ xác thực điện tử** (Bộ Công an cấp) |
| Điều 13 | Sửa khoản 1 Điều 28 | Căn cước điện tử là một tính năng của Ứng dụng định danh quốc gia |
| Điều 14 | Thêm khoản 3, 4 vào Điều 33 | Trách nhiệm của chủ thể danh tính điện tử (chỉ đọc được tới điểm b khoản 3) |
| Điều 15–20 | **Chưa đọc được** | Theo bản tóm tắt chưa kiểm chứng: có điều khoản hiệu lực và các hạn chuyển tiếp 31/12/2026, 30/06/2027 |

---

## 2. Bảng đối chiếu 8 mảng

Mức tác động: **Cao** = có nghĩa vụ trực tiếp áp lên hệ thống hoặc quy trình hiện có của SmartCA; **TB** = cần điều chỉnh hoặc làm rõ; **Thấp** = không có hoặc gần như không có tác động.

| # | Mảng | Điều khoản (nguồn) | Yêu cầu | Tác động tới SmartCA | Mức |
|---|---|---|---|---|---|
| 1 | Điều kiện cấp phép, chứng thư số của CA | Không có điều nào về CKS trong Điều 1–14 (expertis). LSVN và KPMG cũng không nhắc tới. Điều 11, 12 NĐ 320 chỉ nói về Giấy xác nhận **dịch vụ xác thực điện tử** | Thủ tục Giấy xác nhận dịch vụ xác thực điện tử: Bộ Công an lấy ý kiến Bộ KH&CN, Bộ Quốc phòng, Bộ Tài chính; cấp trong 20 ngày làm việc theo Mẫu XT03 | Giấy phép CA không đổi (vẫn theo NĐ 23/2025). Chỉ áp dụng nếu VNPT hoặc SmartCA tự đứng ra làm dịch vụ xác thực điện tử (xem mảng 6) | Thấp |
| 2 | Ký số từ xa (HSM, xác thực người ký, SAM/SCAL) | Điều 5 NĐ 320 (Điều 9 NĐ 69 mới), khoản 1, 2, 4, 5, 6 (expertis) | Mức 01 dùng cho thông tin danh tính và một số tiện ích; mức 02 dùng cho toàn bộ tiện ích. Khuyến khích đăng nhập bằng tài khoản định danh. Danh tính điện tử "có giá trị tương đương" xuất trình giấy tờ | Không đổi kiến trúc SAM/HSM. Khi xác thực người ký qua VNeID phải phân biệt mức 01 và mức 02 | TB |
| 3 | Định danh eKYC | Điều 3 NĐ 320 (Điều 7 NĐ 69 mới); Điều 6 (Điều 11 mới); Điều 8 (Điều 15 mới) (expertis, LSVN, VOV) | Người nước ngoài và tổ chức được cấp tài khoản "không phân biệt theo mức độ". Tài khoản **tự động bị khóa** khi căn cước điện tử bị khóa hoặc thuê bao không còn chính chủ | (a) Có thêm kênh eKYC cho khách nước ngoài và tổ chức, nhưng phải làm rõ cách hiểu "không phân biệt mức độ" so với yêu cầu mức 02 của NĐ 23/2025. (b) Bằng chứng eKYC lấy từ VNeID có thể hết giá trị khi tài khoản bị khóa, nên cần kiểm tra lại trạng thái tại thời điểm cấp hoặc ký | Cao |
| 4 | Lưu trữ khóa và nhật ký | Điều 10 NĐ 320 (Điều 18 NĐ 69 mới), khoản 6 (expertis) | Đơn vị kết nối "có trách nhiệm lưu trữ, cung cấp lịch sử khai thác, sử dụng thông tin, giấy tờ" gồm: thông tin, mục đích, số lượt, thời gian và đối tượng khai thác | Nhật ký giao dịch VNeID hiện có, nhưng chưa ghi **mục đích** và chưa có cơ chế cung cấp lịch sử cho hệ thống định danh. Nghị định không nói gì về lưu trữ khóa ký | Cao |
| 5 | Bảo vệ dữ liệu cá nhân | Điều 4 NĐ 320 (Điều 8 NĐ 69 mới) khoản 6; Điều 10 (Điều 18 mới) khoản 7; Điều 2 (khoản 4 Điều 4) (expertis, LSVN) | Khai thác thông tin phải "được sự đồng ý của chủ thể". Thông tin đã xác thực không được "chia sẻ, cung cấp cho cơ quan, tổ chức, cá nhân khác", trừ khi chủ thể yêu cầu hoặc luật quy định khác | Luồng merchant chuyển nguyên `userInfo` cho merchant. Cần xác định đây có phải "chia sẻ cho tổ chức khác" không | **Cao** |
| 6 | Chuẩn kỹ thuật, an ninh kết nối | Điều 10 NĐ 320 (Điều 18 NĐ 69 mới) khoản 1, 3, 4, 5 (expertis) | Được kết nối "khi đáp ứng phương án bảo đảm an ninh mạng" hệ thống "tối thiểu cấp độ 3". Lực lượng an ninh mạng của Bộ Công an kiểm tra trước khi kết nối. Đơn vị dùng dịch vụ kết nối "thông qua tổ chức cung cấp dịch vụ xác thực điện tử" | Hiện có lệnh gọi tắt kiểm tra chứng chỉ TLS và endpoint không xác thực. Tư cách pháp lý của kết nối (trực tiếp hay qua tổ chức dịch vụ xác thực) chưa có bằng chứng | **Cao** |
| 7 | Nghĩa vụ báo cáo | Không thấy trong Điều 1–14. Điều 15–20 chưa đọc | Chưa xác định | Chưa xác định. Cần đối chiếu PDF gốc | Thấp (tạm) |
| 8 | Chế tài | Không thấy trong Điều 1–14. Điều 15–20 chưa đọc | Ngoài chế tài, Điều 8 NĐ 320 cho phép **tự động khóa tài khoản tổ chức** khi vi phạm thỏa thuận sử dụng | Nếu VNPT có tài khoản định danh tổ chức dùng cho kết nối, vi phạm có thể dẫn tới bị khóa, làm dừng luồng eKYC qua VNeID [Giả định: kết nối dùng tài khoản tổ chức] | TB |

---

## 3. Bảng GAP so với hiện trạng

Gốc mã nguồn viết tắt: `SS2` = `/Users/aragorn/Work/SmartCA/WORKING/20.Development/40.Code/10.Code/SignService.v2`; `SAM` = `/Users/aragorn/Work/si.lineca.smartca-sam/WORKING`.

### 3.1 Pháp lý và quy trình

| # | Yêu cầu (mảng ở mục 2) | Hiện trạng | Bằng chứng | GAP |
|---|---|---|---|---|
| L1 | Kết nối "thông qua tổ chức cung cấp dịch vụ xác thực điện tử" (mảng 6) | SmartCA gọi AgentGW của Bộ Công an với mã `code=VNPT-SMARTCA`, đường dẫn `/api/tcdn/...` | `SS2/.archify/sequence-vneid-merchant-20261126-084512/candidate.json` (bước "POST init"), `SS2/SignService.Core.VNeID.Api/Controllers/UserController.cs:367` | Chưa có bằng chứng về hồ sơ pháp lý của kết nối: thỏa thuận với Bộ Công an, kết nối qua tổ chức nào, VNPT có Giấy xác nhận dịch vụ xác thực điện tử hay không. [Giả định] đã có thỏa thuận kết nối trước khi NĐ 320 có hiệu lực |
| L2 | Không chia sẻ tiếp thông tin đã xác thực (mảng 5) | SmartCA đóng vai trung gian: merchant đăng ký, khởi tạo giao dịch, rồi lấy kết quả. `userInfo` (JWS chứa thông tin công dân) được trả nguyên văn cho merchant | `SS2/.archify/sequence-vneid-merchant-.../candidate.json` (bước get-transaction: "Pass-through… body byte-for-byte từ AgentGW"; "thông tin công dân nằm trong userInfo"), `SS2/SignService.Core.VNeID.Api/Controllers/MerchantController.cs` | **GAP lớn.** Cần ý kiến pháp chế: merchant có được coi là chủ thể "yêu cầu" chia sẻ không, hay luồng này phải đổi sang mô hình merchant tự kết nối qua tổ chức cung cấp dịch vụ xác thực |
| L3 | Có sự đồng ý của chủ thể (mảng 5) | Công dân xác nhận chia sẻ trên VNeID. SmartCA lưu file "GiayXacNhanThongTinDuocChiaSeTuVNeID.pdf" khi cấp chứng thư | `candidate.json` (bước "3. Công dân xác nhận chia sẻ"), `SS2/SignHub.CA/Api/CredentialApi.cs:80` | Luồng cấp chứng thư đạt. Luồng merchant: sự đồng ý được ghi nhận ở VNeID, nhưng chưa rõ nội dung đồng ý có nêu tên merchant là bên nhận cuối cùng không. [Giả định] VNeID hiển thị tên merchant |
| L4 | Danh mục văn bản pháp lý nội bộ đúng | Danh mục ghi NĐ 320 "không tìm thấy" | `SAM/30.Reference/20.Technical/Phap-ly/Danh_muc_van_ban.md:56` | Phải sửa dòng này và bổ sung bản PDF vào thư mục `Phap-ly/` |

### 3.2 Sản phẩm và kỹ thuật

| # | Yêu cầu | Hiện trạng | Bằng chứng | GAP |
|---|---|---|---|---|
| T1 | An ninh mạng cấp độ 3, qua đợt kiểm tra an ninh trước khi kết nối (mảng 6) | Lệnh gọi sang AgentGW và sang `callbackUrl` của merchant **tắt kiểm tra chứng chỉ** (`delegate { return true; }`) | `SS2/SignService.Core.VNeID.Api/Bussiness/AgentGwBusisness.cs:88`, `Controllers/VneIdCallbackController.cs:103,191`, `Controllers/UserController.cs:147`; đã nêu trong `SS2/SignService.Core.VNeID.Api/AUDIT_REPORT.md:58-59` | **GAP lớn.** Rủi ro bị nghe lén hoặc giả mạo, khó qua kiểm tra an ninh |
| T2 | Như T1 | `/vneid/init` và `/vneid/get-transaction` không có header xác thực; `/vneid/authorize/callback` không xác thực bên gọi. Một số endpoint trong `UserController` để `[AllowAnonymous]`, dòng `[Authorize]` bị comment | `candidate.json` (bước init: "Không có header xác thực"; get-transaction; callback: "Không xác thực bên gọi"), `UserController.cs:84-85, 307-308, 530-531` | **GAP lớn.** Ai biết `transactionId` cũng có thể lấy thông tin công dân |
| T3 | Kiểm tra `orgCode` khớp giao dịch | Khi giao dịch không khớp `orgCode`, hệ thống chỉ ghi warning; các lệnh `return` bị comment | `candidate.json` (get-transaction: "lệch orgCode chỉ ghi warning (các lệnh return bị comment)") | GAP: merchant này có thể đọc giao dịch của merchant khác |
| T4 | Phân biệt mức 01 và 02 (mảng 2, 3) | Thiết kế SAM 2.0 cho phép thay bước định danh bằng VNeID mức 2 | `SAM/20.Development/30.Design/10.HighlevelDesign/SAM2.0-Thiet-ke-hop-nhat.md:397` | Chưa thấy bằng chứng mã nguồn kiểm tra mức tài khoản trong `userInfo`. [Giả định] AgentGW chỉ trả dữ liệu khi tài khoản đủ mức |
| T5 | Xử lý trạng thái khóa tài khoản (mảng 3) | Không thấy luồng nhận thông báo khóa hoặc kiểm tra lại trạng thái tài khoản. Trạng thái `VNEID_CALL_WITHDRAW` chỉ xử lý trường hợp công dân rút lại đồng ý | `SS2/SignService.Core.IdentityServer.Entities/Models/VNeIDTransaction.cs:53-65` | GAP vừa: cần xác định có phải kiểm tra lại trạng thái trước khi cấp chứng thư hoặc ký hay không |
| T6 | Khách nước ngoài và tổ chức có tài khoản định danh (mảng 3) | Luồng VNeID dùng `citizenPid` và tạo `Uid = VNEID_{...}` | `SS2/SignHub.CA/Api/CertificateAuthorityApi.cs:416,712,817` | Cơ hội sản phẩm (chưa phải nghĩa vụ). [Giả định] luồng hiện tại chỉ phục vụ công dân Việt Nam |

### 3.3 Vận hành

| # | Yêu cầu | Hiện trạng | Bằng chứng | GAP |
|---|---|---|---|---|
| O1 | Lưu và cung cấp lịch sử khai thác: thông tin, mục đích, số lượt, thời gian, đối tượng (mảng 4) | Mỗi giao dịch có `merchantId`, `merchantName`, `createdDate`, `ActionLogs`, `getInfo_*` | `VNeIDTransaction.cs:16-51, 67-79` | Thiếu trường **mục đích khai thác**. Chưa có cơ chế cung cấp lịch sử cho hệ thống định danh. Chưa có chính sách thời gian lưu |
| O2 | Không lưu dư thừa dữ liệu cá nhân (mảng 5) | `getInfo_UserInfo` (JWS chứa thông tin công dân) được lưu trong MongoDB | `VNeIDTransaction.cs:45`; `candidate.json` (bước "lưu getInfo_UserInfo") | Cần quyết định thời gian lưu, cách mã hóa và xóa. Cần đối chiếu thêm Luật 91/2025 và NĐ 356/2025 (đã có trong `SAM/30.Reference/20.Technical/Phap-ly/`) |
| O3 | Callback tới merchant đáng tin cậy | Lỗi gọi merchant chỉ được ghi log, không thử lại | `candidate.json` (bước callback: "chỉ được ghi log, không retry") | GAP nhỏ, chủ yếu về chất lượng dịch vụ |
| O4 | Hồ sơ an ninh mạng cấp độ 3 cho hệ thống kết nối | Có thư mục kiểm định và hạ tầng | `/Users/aragorn/Work/SmartCA_Doc/WORKING/Tổng hợp/07.Kiểm_định/` | Em chưa đọc chi tiết. [Giả định] chưa có hồ sơ cấp độ 3 riêng cho `VNeID.Api` |

### 3.4 Khách hàng

| # | Yêu cầu | Hiện trạng | Bằng chứng | GAP |
|---|---|---|---|---|
| C1 | Merchant dùng thông tin công dân đúng phạm vi (mảng 5) | Merchant đăng ký bằng API key hệ thống, khai báo `callbackUrl` và `withdrawUrl` | `SS2/SignService.Core.IdentityServer.Entities/Models/VNeIdService.cs` | Chưa thấy điều khoản hợp đồng ràng buộc merchant về NĐ 320 và bảo vệ dữ liệu cá nhân. [Giả định] hợp đồng merchant hiện chưa có điều khoản này |
| C2 | Thông báo cho khách hàng | Không có bằng chứng | — | [Giả định] chưa có thông báo cho merchant về việc luồng có thể thay đổi |
| C3 | Khách nước ngoài và tổ chức | — | — | Cơ hội mở rộng tệp khách hàng (Điều 3 NĐ 320); cần quyết định sản phẩm |

---

## 4. Mốc hiệu lực và lộ trình chuyển tiếp

| Mốc | Nội dung | Nguồn | Độ tin cậy |
|---|---|---|---|
| 13/08/2026 | Ban hành | vanban.chinhphu.vn | Chính thống |
| **28/09/2026** | **Có hiệu lực.** SmartCA đang ở trạng thái **phải tuân thủ ngay**, không còn thời gian chuẩn bị | vanban.chinhphu.vn, KPMG | Chính thống |
| **31/12/2026** | Nền tảng số quốc gia và tài khoản giao dịch điện tử phải tích hợp tài khoản định danh để xác thực và đăng nhập | KPMG; tóm tắt trên expertis | **Chưa kiểm chứng trên PDF gốc.** Cần xác định SmartCA có thuộc phạm vi không. [Giả định] SmartCA không phải "nền tảng số quốc gia". Còn khoảng 3 tuần |
| 30/06/2027 | Hạn liên quan tới tài khoản ngân hàng | Chỉ có trong tóm tắt trên expertis | **Chưa kiểm chứng**, có thể không áp dụng cho SmartCA |
| Chuyển tiếp cho kết nối đã có | Không tìm thấy điều khoản cho các kết nối đã có trước 28/09/2026 | Điều 15–20 chưa đọc | Chưa xác định |

**Lộ trình đề xuất** (tính từ khi CTO duyệt):
- **Tuần 1:** đối chiếu PDF gốc (Điều 15–20, Phụ lục); pháp chế cho ý kiến về luồng merchant; vá T1 và T2.
- **Tuần 2–4:** bổ sung trường mục đích và quy trình cung cấp lịch sử khai thác (O1); quy định thời gian lưu `userInfo` (O2); sửa T3; bổ sung hợp đồng merchant (C1).
- **Quý 1/2027:** hồ sơ an ninh mạng cấp độ 3 cho `VNeID.Api` (O4); làm rõ tư cách pháp lý kết nối (L1); xem xét mở rộng cho khách nước ngoài và tổ chức (T6, C3).

---

## 5. Rủi ro và khuyến nghị

| Ưu tiên | Rủi ro | Khuyến nghị | Liên quan |
|---|---|---|---|
| **P0-1** | Phân tích dựa trên nguồn thứ cấp cho Điều 1–14 và chưa có Điều 15–20, nên có thể sót nghĩa vụ hoặc hạn chuyển tiếp | Tải PDF gốc bằng trình duyệt, lưu vào `SAM/30.Reference/20.Technical/Phap-ly/` và giao em đối chiếu lại | Mọi mục |
| **P0-2** | Luồng merchant chuyển nguyên thông tin công dân sang merchant, có thể vi phạm khoản 7 Điều 18 NĐ 69 mới. Hậu quả có thể là bị khóa tài khoản tổ chức hoặc dừng kết nối | Pháp chế cho ý kiến trong tuần. Trong lúc chờ, cân nhắc tạm dừng nhận merchant mới | L2, L3, C1 |
| **P0-3** | Lệnh gọi tắt kiểm tra TLS và endpoint không xác thực, có thể làm lộ dữ liệu công dân và không qua được yêu cầu an ninh mạng cấp độ 3 | Giao dev sửa T1, T2, T3 | T1, T2, T3 |
| P1-1 | Thiếu trường mục đích và cơ chế cung cấp lịch sử khai thác | Bổ sung theo khoản 6 Điều 18 NĐ 69 mới | O1 |
| P1-2 | Lưu `userInfo` không có thời hạn | Ban hành chính sách lưu và xóa, đối chiếu thêm Luật 91/2025 | O2 |
| P1-3 | Chưa rõ SmartCA có thuộc phạm vi hạn 31/12/2026 không | Xác minh trên PDF gốc | Mục 4 |
| P1-4 | Chưa có bằng chứng về tư cách pháp lý của kết nối | Tìm thỏa thuận kết nối với Bộ Công an | L1 |
| P2-1 | Bằng chứng eKYC hết giá trị khi tài khoản VNeID bị khóa | Quyết định có kiểm tra lại trạng thái hay không | T5 |
| P2-2 | Cơ hội: khách nước ngoài và tổ chức có tài khoản định danh | Giao PM đánh giá thị trường | T6, C3 |
| P2-3 | Danh mục văn bản nội bộ đang ghi sai | Sửa dòng 56 của danh mục | L4 |

**Ghi chú về số hiệu:** checklist v1.0 ghi đúng số hiệu NĐ 320/2026/NĐ-CP. Rủi ro "ghi sai số hiệu" ở bản trước đã được đóng.

---

## 6. Câu hỏi còn mở

1. **PDF gốc:** anh giao ai tải PDF (khoảng hơn 10 MB) từ datafiles.chinhphu.vn và lưu vào `.../Phap-ly/ND_320_2026.pdf` để em đối chiếu Điều 15–20 và Phụ lục?
2. **Tư cách kết nối VNeID:** VNPT hoặc SmartCA kết nối với hệ thống định danh theo thỏa thuận nào, và có Giấy xác nhận dịch vụ xác thực điện tử không? Ai giữ hồ sơ này?
3. **Luồng merchant:** đang có bao nhiêu merchant hoạt động? Anh có đồng ý chuyển câu hỏi về khoản 7 Điều 18 sang pháp chế không?
4. **Mức an ninh mạng:** hệ thống chứa `VNeID.Api` đã được phê duyệt cấp độ an ninh mạng chưa, và nếu có thì ở cấp nào?

---

## Nguồn đã tham khảo

**Web**
- https://vanban.chinhphu.vn/?pageid=27160&docid=219189 (chính thống: thông tin văn bản)
- https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/8/320_2026_nd-cp_13082026-signed.signed.pdf (chính thống, chưa đọc được)
- https://expertis.vn/van-ban/nghi-dinh-320-2026-nd-cp-dinh-danh-va-xac-thuc-dien-tu/
- https://lsvn.vn/quy-dinh-moi-ve-dinh-danh-va-xac-thuc-dien-tu-a177636.html
- https://vov.gov.vn/chinh-phu-ban-hanh-quy-dinh-moi-ve-dinh-danh-va-xac-thuc-dien-tu-dtnew-1159394
- https://phapluat.suckhoedoisong.vn/thay-doi-quan-trong-quy-dinh-ve-dinh-danh-dien-tu-va-xac-thuc-dien-tu-tu-28-9-283484.html
- https://chinhsachcuocsong.vnanet.vn/quy-dinh-moi-ve-dinh-danh-va-xac-thuc-dien-tu/93597.html
- https://kpmg.com/vn/vi/insights/2026/09/decree-320-on-electronic-identification-and-authentication.html

**Nội bộ**
- `SS2/SignService.Core.VNeID.Api/` (controller, business, `AUDIT_REPORT.md`)
- `SS2/SignService.Core.IdentityServer.Entities/Models/VNeIDTransaction.cs`, `VNeIdService.cs`
- `SS2/.archify/sequence-vneid-merchant-20261126-084512/candidate.json`
- `SS2/SignHub.CA/Api/CredentialApi.cs`, `CertificateAuthorityApi.cs`
- `SAM/20.Development/30.Design/10.HighlevelDesign/SAM2.0-Thiet-ke-hop-nhat.md`
- `SAM/30.Reference/20.Technical/Phap-ly/Danh_muc_van_ban.md`
