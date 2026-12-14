# Đánh giá tác động của NĐ 320/2026/NĐ-CP đối với dịch vụ SmartCA

- **Người phân tích:** Anna (BA Lead)
- **Người đọc:** CTO
- **Mục đích:** đánh giá tuân thủ và lập báo cáo GAP cho SmartCA (dịch vụ của mình)
- **Cập nhật:** 14/12/2026 (lần 7: sửa theo kết quả soát GAP v2.1 lần 6 của Chung; các số dòng trong mã đã kiểm lại ngày 14/12/2026)
- **Trạng thái:** 🟢 **Bản GAP v2.1, đã đối chiếu PDF gốc, đã tra danh mục nền tảng số dùng chung quốc gia (QĐ 1132); chưa tìm thấy danh mục nền tảng số quốc gia theo Điều 35 mới.** Đã đọc toàn văn Điều 1–20 và toàn bộ Phụ lục trên bản PDF chính thức (30 trang). Các trích dẫn pháp lý trong file đều ghi kèm số trang PDF. Ngày 13/12/2026 đã tra web các danh mục nền tảng số (mục "Trạng thái xác minh nguồn", mục 4.1). Phạm vi dừng ở báo cáo phân tích cho tới khi CTO chốt.

## Kết luận (đọc phần này trước)

1. **Văn bản, hiệu lực:** NĐ 320/2026/NĐ-CP ký ngày 13/08/2026, sửa đổi NĐ 69/2024 về định danh và xác thực điện tử, **có hiệu lực từ 28/09/2026** (khoản 3 Điều 20, PDF tr. 13). **Không có điều khoản chuyển tiếp** cho các kết nối đã có trước ngày này (Điều 20, PDF tr. 12–14), nên SmartCA phải tuân thủ ngay.
2. **NĐ 320 không quy định gì về chữ ký số, chứng thư số hay HSM/SAM.** Đã rà hết 20 điều và Phụ lục. Văn bản chỉ nhắc tới "Giấy phép kinh doanh dịch vụ tin cậy" ở một chỗ: trong danh mục giấy tờ của tổ chức được tích hợp lên Ứng dụng định danh quốc gia (Phụ lục, Danh mục 2, STT 75, PDF tr. 25). Giấy phép CA, HSM/SAM và chuẩn ký số vẫn theo NĐ 23/2025.
3. **SmartCA bị tác động qua luồng VNeID**, chủ yếu do Điều 18 NĐ 69 mới (Điều 10 NĐ 320 thay thế, PDF tr. 7–8):
   - **khoản 6:** lưu trữ và cung cấp lịch sử khai thác. Lịch sử phải gồm thông tin, giấy tờ, **mục đích**, số lượt, thời gian và đối tượng khai thác;
   - **khoản 7:** không được chia sẻ hay cung cấp thông tin cho cơ quan, tổ chức, cá nhân khác, *"trừ trường hợp được yêu cầu chia sẻ bởi chủ thể dữ liệu hoặc pháp luật có quy định khác"*;
   - **khoản 1–5:** điều kiện kết nối. Yêu cầu an ninh mạng **tối thiểu cấp độ 3** ở khoản 1 được viết cho nhóm cơ quan nhà nước, tổ chức cung cấp dịch vụ công và tổ chức phục vụ quản lý nhà nước. Đơn vị có nhu cầu dùng dịch vụ xác thực điện tử thì kết nối **thông qua tổ chức cung cấp dịch vụ xác thực điện tử** (khoản 5).

   CTO đã xác nhận (11/12/2026) rằng hệ thống kết nối đang ở cấp độ 3 và hồ sơ kết nối VNeID do VNPT ký với Bộ Công an.
4. **Các hạn 31/12/2026 và 30/06/2027 có trong văn bản gốc** (khoản 3 Điều 20, PDF tr. 13), nhưng **không áp dụng trực tiếp cho tài khoản SmartCA**: danh sách lĩnh vực ở khoản 9 Điều 40 mới (PDF tr. 12) không có chữ ký số hay dịch vụ tin cậy. Với hạn 31/12/2026 dành cho "nền tảng số quốc gia" (đoạn 2 khoản 3 Điều 20, tr. 13), kết quả tra ngày 13/12/2026 như sau (nguồn: mục 4.1):
   - Danh mục chính thức đang có hiệu lực là **QĐ 1132/QĐ-TTg ngày 24/06/2026** của Thủ tướng Chính phủ (Phó Thủ tướng Hồ Quốc Dũng ký). Đây là danh mục **"nền tảng số dùng chung quốc gia trong các cơ quan thuộc hệ thống chính trị"** (79 nền tảng), không phải danh mục "nền tảng số quốc gia". Theo bản đăng trên luatvietnam, QĐ này bãi bỏ QĐ 2618/QĐ-BKHCN ngày 11/09/2025.
   - **Trong phần đã đọc (Nhóm A đủ 17 tên; Nhóm B qua tóm tắt và tin bài), không thấy nền tảng nào liên quan tới chữ ký số, ký số từ xa hay dịch vụ tin cậy, và không thấy SmartCA hay VNPT.** Mục gần nhất là "Nền tảng định danh và xác thực điện tử" của Bộ Công an.
   - **Chưa tìm thấy** văn bản nào của Bộ KH&CN "công bố các nền tảng số quốc gia do các bộ, ngành, doanh nghiệp triển khai" theo Điều 35 mới (tr. 11).
   - **Kết luận:** hiện **chưa có căn cứ** để áp hạn 31/12/2026 cho SmartCA, vì trong phần đã đọc của danh mục chính thức đã tìm được không thấy SmartCA. Kết luận này chưa phải là khẳng định chắc chắn: danh mục theo Điều 35 mới chưa được công bố (hoặc chưa tìm thấy), và chưa đọc được bản gốc PDF của QĐ 1132 (nguồn: mục 4.1). Rủi ro này được hạ xuống mức theo dõi (P2-5) và giữ ở câu hỏi mở số 2.
5. **GAP nghiêm trọng nhất (P0):**
   - **Luồng merchant chuyển nguyên `userInfo`** (thông tin công dân) sang merchant qua endpoint `get-transaction` (`VneIdController.cs:241-260` chuyển nguyên status, header và nội dung nhận từ AgentGW). Callback tới merchant chỉ gửi `requestId`, `resultCode`, `resultDesc`, `txnId`, nên merchant lấy dữ liệu công dân qua `get-transaction`. Hiện có **2 merchant** dùng luồng này. Có nguy cơ trái khoản 7 Điều 18 mới. Câu hỏi đã được đưa vào mục "Câu hỏi chuyển pháp chế"; CTO sẽ tự chuyển.
   - **Tắt kiểm tra chứng chỉ TLS, endpoint `init` và `get-transaction` không xác thực, `orgCode` không chặn, khóa API viết cứng trong mã (T1–T3, T7), lỗi NullReferenceException tại `VneIdController.cs:196`, ghi dữ liệu công dân ra log (O2b).** Hệ thống đã được xếp cấp độ 3, nhưng đây vẫn là phát hiện có thể bị nêu khi Bộ Công an kiểm tra định kỳ hoặc đột xuất về an ninh mạng và bảo vệ dữ liệu cá nhân (khoản 13 Điều 34 mới, PDF tr. 10). Nếu bị khai thác, các lỗi này làm lộ dữ liệu công dân.
6. **Việc cần CTO quyết định:**
   - (a) chuyển mục "Câu hỏi chuyển pháp chế" cho pháp chế;
   - (b) tạm dừng nhận merchant mới cho luồng VNeID trong lúc chờ ý kiến pháp chế;
   - (c) chốt việc mở yêu cầu riêng để dev sửa T1–T3 và T7, kèm lỗi NullReferenceException tại `VneIdController.cs:196` (không tìm thấy giao dịch thì lỗi khi so `orgCode`). CTO chọn phương án mặc định ngày 13/12/2026: T1–T3 sẽ được mở thành yêu cầu riêng sau khi CTO chốt; T7, lỗi dòng 196 và việc bỏ hoặc che dữ liệu công dân khi ghi log (O2b) được đề xuất gộp vào cùng yêu cầu đó. Báo cáo này không sửa mã;
   - (d) bản hồ sơ kết nối, hồ sơ cấp độ 3 và Giấy xác nhận XT03: CTO chọn phương án mặc định ngày 13/12/2026: **chưa có**, nên L1 và O4 giữ ở dạng GAP về bằng chứng cho tới khi có bản hồ sơ.

## Trạng thái xác minh nguồn

| Nguồn | Loại | Kết quả |
|---|---|---|
| **PDF toàn văn chính thức**, bản tải từ [datafiles.chinhphu.vn](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/8/320_2026_nd-cp_13082026-signed.signed.pdf), lưu trên máy tại `/Users/aragorn/Downloads/320_2026_nd-cp_13082026-signed.signed.pdf` | **Chính thống** | ✅ **Đã đối chiếu toàn bộ, ngày 11/12/2026.** File 30 trang, là bản scan có chữ ký số của Văn phòng Chính phủ (ký ngày 14/08/2026). Trang 1–14 là thân nghị định (Điều 1–20, chữ ký Phó Thủ tướng Hồ Quốc Dũng ở tr. 14). Trang 15–30 là Phụ lục (Danh mục 1: tr. 16–19; Danh mục 2: tr. 20–30). Em đọc qua ảnh trang vì file không có lớp chữ; trích dẫn trong file này được gõ lại từ ảnh |
| [vanban.chinhphu.vn docid=219189](https://vanban.chinhphu.vn/?pageid=27160&docid=219189) | Chính thống | Thông tin văn bản (số hiệu, trích yếu, người ký, ngày) khớp với PDF |
| [QĐ 2279/QĐ-TTg ngày 18/11/2026](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/11/2279_qdttg_18112026_2-signed.signed.pdf) (Đề án Nền tảng số quốc gia về lưu trữ) | **Chính thống** | ✅ Đã đọc tr. 1–3 ngày 13/12/2026. Phần căn cứ (tr. 2) ghi nguyên văn: "Quyết định số 1132/QĐ-TTg ngày 24 tháng 6 năm 2026 của Thủ tướng Chính phủ ban hành Tiêu chí và Danh mục nền tảng số dùng chung quốc gia trong các cơ quan thuộc hệ thống chính trị". Đây là nguồn chính thống xác nhận số hiệu, ngày và tên của QĐ 1132. QĐ 2279 chỉ phê duyệt đề án về lưu trữ, không phải danh mục |
| [mst.gov.vn, bài ngày 28/06/2026](https://mst.gov.vn/ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-197260628124806314.htm) | **Chính thống** (cổng Bộ KH&CN, dạng tin bài) | ✅ Đã đọc ngày 13/12/2026. QĐ 1132/QĐ-TTg có 79 nền tảng dùng chung quốc gia, chia thành Nhóm A (17 nền tảng) và Nhóm B (62 nền tảng chuyên ngành). Bộ KH&CN được giao hướng dẫn, theo dõi và định kỳ đề xuất điều chỉnh danh mục. Bài không nhắc tới chữ ký số, ký số, dịch vụ tin cậy, CA, VNPT hay SmartCA |
| [luatvietnam.vn, QĐ 1132/QĐ-TTg](https://luatvietnam.vn/thong-tin/quyet-dinh-1132-qd-ttg-2026-ban-hanh-tieu-chi-danh-muc-nen-tang-so-dung-chung-quoc-gia-438670-d1.html) | Thứ cấp (cơ sở dữ liệu văn bản) | Đọc ngày 13/12/2026. Trích yếu: "Về việc ban hành tiêu chí, danh mục nền tảng số dùng chung quốc gia trong các cơ quan thuộc hệ thống chính trị". Người ký: KT. Thủ tướng, Phó Thủ tướng Hồ Quốc Dũng. Hiệu lực từ ngày ký. Khoản 2 Điều 4 bãi bỏ QĐ 2618/QĐ-BKHCN. Đã đọc nguyên văn Nhóm A, STT 1–10; STT 11–17 và Nhóm B chỉ đọc được qua bản tóm tắt. Không thấy mục nào về ký số hay dịch vụ tin cậy |
| [VTV](https://vtv.vn/ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-100260626080620797.htm), [Tạp chí Công Thương](https://tapchicongthuong.vn/chinh-thuc-ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-528907.htm), [VOV](https://vov.vn/cong-nghe/danh-muc-nen-tang-so-dung-chung-quoc-gia-trong-co-quan-thuoc-he-thong-chinh-tri-post1309730.vov) | Thứ cấp | Đọc ngày 13/12/2026. Liệt kê đủ 17 tên Nhóm A, khớp với luatvietnam. Nhóm B chỉ có ví dụ. Không có mục nào về ký số |
| **Nguồn đã thử nhưng không lấy được bản gốc QĐ 1132** | — | ⚠️ (1) vanban.chinhphu.vn: trang tìm kiếm pageid=27160 trả "Không tìm thấy văn bản này"; tìm qua WebSearch cũng không ra docid. (2) datafiles.chinhphu.vn: không tìm thấy file PDF của QĐ 1132 (chỉ thấy QĐ 2279 ở trên). (3) congbao.chinhphu.vn và vbpl.vn: WebSearch không trả kết quả; em chưa truy cập trực tiếp hai trang này. (4) Ngoài QĐ 1132 (danh mục dùng chung), **không tìm thấy văn bản nào của Bộ KH&CN công bố danh mục "nền tảng số quốc gia" theo Điều 35 NĐ 69 mới** sau ngày 28/09/2026 |
| [expertis.vn](https://expertis.vn/van-ban/nghi-dinh-320-2026-nd-cp-dinh-danh-va-xac-thuc-dien-tu/), [LSVN](https://lsvn.vn/quy-dinh-moi-ve-dinh-danh-va-xac-thuc-dien-tu-a177636.html), [VOV](https://vov.gov.vn/chinh-phu-ban-hanh-quy-dinh-moi-ve-dinh-danh-va-xac-thuc-dien-tu-dtnew-1159394), [KPMG](https://kpmg.com/vn/vi/insights/2026/09/decree-320-on-electronic-identification-and-authentication.html) | Thứ cấp | Bản v1 dùng các nguồn này. Nay chỉ giữ làm tham khảo; mọi trích dẫn đã được thay bằng bản gốc. Các điểm lệch so với v1 ghi ở mục 1.2 |

**Quy ước trong file:**
- "Điều X NĐ 320" là điều của nghị định sửa đổi. "Điều Y mới" là điều của NĐ 69/2024 sau khi sửa.
- "tr. N" là số trang trong file PDF, tính từ trang 1 của file. Ở phần thân (tr. 1–14), số này trùng với số in trên trang. Ở Phụ lục, số in trên trang khác số trang file; file này luôn ghi số trang file.

---

## 1. Tóm tắt Nghị định

| Mục | Nội dung | Nguồn |
|---|---|---|
| Số hiệu | 320/2026/NĐ-CP | PDF tr. 1 |
| Trích yếu | "Sửa đổi, bổ sung một số điều của Nghị định số 69/2024/NĐ-CP ngày 25 tháng 6 năm 2024 của Chính phủ quy định về định danh và xác thực điện tử" | PDF tr. 1 |
| Căn cứ | Luật Tổ chức Chính phủ 63/2025/QH15; Luật Tổ chức chính quyền địa phương 72/2025/QH15; Luật Căn cước 26/2023/QH15 (sửa bởi Luật 118/2025/QH15); Luật Dữ liệu 60/2024/QH15 | PDF tr. 1 |
| Người ký | KT. Thủ tướng, Phó Thủ tướng Hồ Quốc Dũng | PDF tr. 14 |
| Ngày ban hành | 13/08/2026 | PDF tr. 1 |
| Ngày hiệu lực | **28/09/2026** | Khoản 3 Điều 20, PDF tr. 13 |

### 1.1 Cấu trúc sửa đổi (đối chiếu PDF gốc)

| Điều NĐ 320 | Sửa gì trong NĐ 69/2024 | Nội dung chính | Trang PDF |
|---|---|---|---|
| Điều 1 | Thêm khoản 12, 13 vào Điều 3 | Định nghĩa "tài khoản hưởng an sinh xã hội". "Cơ quan quản lý, vận hành hệ thống định danh và xác thực điện tử" là đơn vị trực thuộc Bộ Công an | 1 |
| Điều 2 | Sửa khoản 4 Điều 4 | Không được yêu cầu nộp hoặc xuất trình bản chính, bản sao giấy tờ đã tích hợp trên Ứng dụng định danh quốc gia. Khai thác danh tính điện tử phải tuân thủ pháp luật về bảo vệ dữ liệu cá nhân. Miễn, giảm phí, lệ phí khi làm thủ tục qua Ứng dụng | 1–2 |
| Điều 3 | Thay Điều 7 | Công dân từ đủ 06 tuổi: tài khoản mức 01 và 02; dưới 06 tuổi: mức 01. Người nước ngoài và cơ quan, tổ chức: được cấp tài khoản "không phân biệt theo mức độ" | 2 |
| Điều 4 | Thay Điều 8 | Giấy tờ tự động đồng bộ. Cập nhật không quá 24 giờ, và không quá 05 phút nếu công dân yêu cầu trực tiếp. Khoản 6: tổ chức khác khai thác thông tin qua Ứng dụng phải "được sự đồng ý của chủ thể thông tin, giấy tờ được khai thác" | 2–3 |
| Điều 5 | Thay Điều 9 | Khoản 1–3: phạm vi dùng tài khoản mức 01, 02, tài khoản người nước ngoài và tổ chức. Khoản 5: khuyến khích dùng trong tín dụng, viễn thông, giao thông, thương mại điện tử… Khoản 6: dùng danh tính điện tử có giá trị tương đương xuất trình giấy tờ. **Khoản 7:** tổ chức tự tạo tài khoản giao dịch điện tử thì "chịu trách nhiệm xác thực, bảo đảm tính chính xác" và quyết định mức độ tài khoản. Khoản 9–11: tài khoản an sinh xã hội, kênh giao tiếp, tự khôi phục giấy tờ khi cấp đổi | 3–5 |
| Điều 6 | Thay Điều 11 | Thủ tục cấp tài khoản cho người nước ngoài (Mẫu TK01, thu ảnh khuôn mặt và vân tay) | 5–6 |
| Điều 7 | Sửa khoản 3, điểm b khoản 4 Điều 13 | Thời hạn cấp cho người nước ngoài: 02 hoặc 05 ngày làm việc. Tổ chức: 10 ngày làm việc nếu cần xác minh | 6 |
| Điều 8 | Sửa khoản 1, điểm b khoản 2 Điều 15 | Tự động khóa tài khoản công dân khi căn cước điện tử bị khóa, hoặc khi số thuê bao đổi và không chính chủ. Tự động khóa tài khoản tổ chức khi tổ chức yêu cầu, **vi phạm thỏa thuận sử dụng Ứng dụng định danh quốc gia**, giải thể, phá sản, tạm dừng hay chấm dứt hoạt động, hoặc người đứng tên có quyết định thi hành án | 6–7 |
| Điều 9 | Thay Điều 16 | Thủ trưởng Cơ quan quản lý, vận hành hệ thống có thẩm quyền cấp, khóa và mở khóa tài khoản | 7 |
| **Điều 10** | **Thay Điều 18** | **Điều kiện, trình tự kết nối với hệ thống định danh và xác thực điện tử** (chi tiết ở mảng 4, 5, 6). Đây là điều tác động trực tiếp tới SmartCA | **7–8** |
| Điều 11 | Sửa khoản 2 Điều 24 | Trình tự cấp Giấy xác nhận đủ điều kiện kinh doanh dịch vụ xác thực điện tử: Bộ Công an lấy ý kiến Bộ KH&CN, Bộ Quốc phòng, Bộ Tài chính; thẩm định và cấp trong 20 ngày làm việc theo Mẫu XT03 | 8–9 |
| Điều 12 | Sửa khoản 3, 4, điểm b khoản 5 Điều 25 | Thời hạn thay đổi và cấp lại Giấy xác nhận dịch vụ xác thực điện tử: 07, 20 và 02 ngày làm việc | 9 |
| Điều 13 | Sửa khoản 1 Điều 28 | Căn cước điện tử là một tính năng của Ứng dụng định danh quốc gia | 9 |
| Điều 14 | Thêm khoản 3, 4 vào Điều 33 | Khoản 3: trách nhiệm của chủ thể danh tính điện tử (điểm a–đ, trong đó điểm đ là tuân thủ pháp luật về bảo vệ dữ liệu cá nhân và an ninh mạng). Khoản 4: tổ chức không phục vụ dịch vụ công được đăng ký phát triển tiện ích trên Ứng dụng "theo nhu cầu" | 9–10 |
| Điều 15 | Thêm khoản 11–16 vào Điều 34 | Nhiệm vụ của cơ quan quản lý hệ thống. **Khoản 13:** "tổ chức kiểm tra định kỳ hoặc đột xuất" việc đồng bộ giấy tờ; kiểm tra việc bảo đảm quy định về **bảo vệ dữ liệu cá nhân, an ninh mạng**; kiểm tra việc liên kết, xác thực tài khoản giao dịch điện tử trên các nền tảng số. Khoản 14: ban hành quy trình kết nối, đồng bộ dữ liệu | 10–11 |
| Điều 16 | Thay Điều 35 | "Bộ Khoa học và Công nghệ công bố các nền tảng số quốc gia do các bộ, ngành, doanh nghiệp triển khai" | 11 |
| Điều 17 | Thêm khoản 4, 5 vào Điều 36 | Miễn, giảm phí, lệ phí; bố trí ngân sách | 11 |
| Điều 18 | Thêm khoản 4–8 vào Điều 39 | Chi trả an sinh qua tài khoản an sinh; tích hợp giấy tờ chuyên ngành; trợ cấp xã hội | 11–12 |
| Điều 19 | Thêm khoản 9, 10 vào Điều 40 | **Khoản 9:** tài khoản giao dịch điện tử trên nền tảng số thuộc các lĩnh vực giáo dục, bình dân học vụ số, chứng khoán, viễn thông, ngân hàng, thương mại điện tử, hóa đơn điện tử, kinh doanh vận tải, du lịch, dược, khám chữa bệnh, mạng xã hội **phải được liên kết, xác thực** với tài khoản định danh điện tử. Có thêm nhóm quốc phòng, an ninh, dịch vụ xuyên biên giới khi đủ điều kiện. **Khoản 10:** Bộ trưởng các bộ ban hành danh mục giao dịch bắt buộc liên kết cho các lĩnh vực khác | 12 |
| Điều 20 | Điều khoản thi hành | Khoản 1: sửa NĐ 77/2020 (cổng kiểm soát xuất nhập cảnh tự động). Khoản 2: bổ sung Phụ lục danh mục giấy tờ. **Khoản 3: hiệu lực 28/09/2026 và các hạn 31/12/2026, 30/06/2027.** Khoản 4: Bộ Công an hướng dẫn, kiểm tra, đôn đốc; khi cần thì báo cáo Thủ tướng. Khoản 5: trách nhiệm thi hành | 12–14 |
| Phụ lục | Danh mục 1 (66 loại giấy tờ cấp cho cá nhân, tr. 16–19) và Danh mục 2 (140 loại giấy tờ cấp cho cơ quan, tổ chức, tr. 20–30) được tích hợp, cập nhật trên Ứng dụng định danh quốc gia | Liên quan tới SmartCA: **Danh mục 2 STT 20** "Giấy xác nhận đủ điều kiện kinh doanh dịch vụ xác thực điện tử" (Bộ Công an, tr. 21) và **STT 75** "Giấy phép kinh doanh dịch vụ tin cậy" (Bộ KH&CN, lĩnh vực giao dịch điện tử, tr. 25). Phụ lục trong file PDF **không kèm** Mẫu TK01, XT03; hai mẫu này được dẫn chiếu ở Điều 6 và Điều 11 | 15–30 |

### 1.2 Điểm lệch giữa bản v1 (nguồn thứ cấp) và PDF gốc

| # | Bản v1 ghi | PDF gốc | Đã sửa ở |
|---|---|---|---|
| 1 | Yêu cầu an ninh mạng "tối thiểu cấp độ 3" áp chung cho mọi đơn vị kết nối | Khoản 1 Điều 18 mới chỉ nêu cơ quan nhà nước, tổ chức chính trị, chính trị – xã hội, tổ chức cung cấp dịch vụ công, tổ chức được giao nhiệm vụ phục vụ quản lý nhà nước và chi trả an sinh. Đơn vị có nhu cầu dùng dịch vụ xác thực điện tử thì kết nối theo khoản 5, tức là thông qua tổ chức cung cấp dịch vụ xác thực điện tử theo phương án đã được phê duyệt (tr. 7–8) | Kết luận 3; mảng 6; L1 |
| 2 | Khoản 7: ngoại lệ khi "chủ thể yêu cầu" | Nguyên văn: "được yêu cầu chia sẻ bởi **chủ thể dữ liệu**", tức là công dân, không phải merchant (tr. 8) | Mảng 5; L2; câu hỏi pháp chế PC-1 |
| 3 | Hạn 31/12/2026: "nền tảng số quốc gia và tài khoản giao dịch điện tử phải tích hợp" | Có hai hạn tách riêng: (a) nền tảng số quốc gia; (b) tài khoản giao dịch điện tử **thuộc các lĩnh vực ở khoản 9 Điều 40**, trừ ngân hàng, đã tạo trước 28/09/2026 (tr. 13) | Mục 4 |
| 4 | Hạn 30/06/2027: "liên quan tài khoản ngân hàng", chưa kiểm chứng | Đúng: tài khoản giao dịch điện tử lĩnh vực ngân hàng theo khoản 9 Điều 40, đã tạo trước 28/09/2026 (tr. 13) | Mục 4 |
| 5 | Điều 14 chỉ đọc tới điểm b khoản 3 | Đã đọc đủ khoản 3 (điểm a–đ) và khoản 4 (tr. 9–10) | Mục 1.1 |
| 6 | Không nhắc khoản 7 Điều 9 mới | Tổ chức tự tạo tài khoản giao dịch điện tử thì tự chịu trách nhiệm xác thực (tr. 4) | Mảng 2 |
| 7 | Điều 8: lý do khóa tài khoản tổ chức chỉ ghi "vi phạm thỏa thuận sử dụng" | Ghi đủ là "vi phạm thỏa thuận sử dụng Ứng dụng định danh quốc gia", kèm các lý do khác (tr. 6–7) | Mảng 8 |

Các nội dung còn lại của Điều 1–14 trong bản v1 (Điều 1–4, 6, 7, 9, 11–13, khoản 2–6 Điều 18 mới) **khớp với PDF gốc**.

---

## 2. Bảng đối chiếu 8 mảng

Mức tác động: **Cao** = có nghĩa vụ trực tiếp áp lên hệ thống hoặc quy trình hiện có của SmartCA; **TB** = cần điều chỉnh hoặc làm rõ; **Thấp** = không có hoặc gần như không có tác động.

| # | Mảng | Điều khoản (trang PDF) | Yêu cầu | Tác động tới SmartCA | Mức |
|---|---|---|---|---|---|
| 1 | Điều kiện cấp phép, chứng thư số của CA | Đã rà Điều 1–20 (tr. 1–14): không có điều nào về chữ ký số hay CA. Điều 11, 12 (tr. 8–9) chỉ nói về Giấy xác nhận **dịch vụ xác thực điện tử**. Phụ lục Danh mục 2, STT 75 (tr. 25) và STT 20 (tr. 21) | Thủ tục Giấy xác nhận dịch vụ xác thực điện tử (20 ngày làm việc, Mẫu XT03). "Giấy phép kinh doanh dịch vụ tin cậy" nằm trong danh mục giấy tờ tổ chức được tích hợp lên Ứng dụng; việc đồng bộ là trách nhiệm của cơ quan cấp (khoản 1 Điều 8 mới, tr. 2) | Giấy phép CA không đổi, vẫn theo NĐ 23/2025. Giấy phép dịch vụ tin cậy của VNPT có thể được hiển thị trên tài khoản định danh tổ chức của VNPT, nên cần kiểm tra thông tin đồng bộ có khớp không. Thủ tục Giấy xác nhận chỉ liên quan nếu VNPT đứng ra làm dịch vụ xác thực điện tử (xem L1) | Thấp |
| 2 | Ký số từ xa (HSM, xác thực người ký, SAM/SCAL) | Điều 5 NĐ 320 (Điều 9 mới): khoản 1, 2 (tr. 3); khoản 5, 6, 7 (tr. 4) | Mức 01 dùng cho thông tin danh tính và một số tiện ích; mức 02 dùng cho căn cước điện tử và toàn bộ tiện ích. Danh tính điện tử "có giá trị tương đương" xuất trình giấy tờ. Theo khoản 7, tổ chức tự tạo tài khoản giao dịch điện tử thì tự chịu trách nhiệm xác thực và quyết định mức độ tài khoản; thông tin tạo tài khoản phải do chủ thể cung cấp và đồng ý | Kiến trúc SAM/HSM không đổi. Tài khoản SmartCA vẫn do VNPT chịu trách nhiệm xác thực. Khi dùng VNeID để xác thực người ký thì phải phân biệt mức 01 và 02 (T4) | TB |
| 3 | Định danh eKYC | Điều 3 (Điều 7 mới, tr. 2); Điều 6 (Điều 11 mới, tr. 5–6); Điều 8 (Điều 15 mới, tr. 6–7); khoản 11 Điều 9 mới (tr. 5) | Người nước ngoài và tổ chức được cấp tài khoản "không phân biệt theo mức độ". Tài khoản **tự động bị khóa** khi căn cước điện tử bị khóa hoặc thuê bao đổi và không chính chủ | (a) Có thêm kênh eKYC cho khách nước ngoài và tổ chức, nhưng cần làm rõ "không phân biệt mức độ" so với yêu cầu mức 02 của NĐ 23/2025 (PC-4). (b) Bằng chứng eKYC lấy từ VNeID có thể hết giá trị khi tài khoản bị khóa (T5) | Cao |
| 4 | Lưu trữ khóa và nhật ký | Khoản 6 Điều 18 mới (tr. 8) | Đơn vị được kết nối "có trách nhiệm lưu trữ, cung cấp lịch sử khai thác, sử dụng thông tin, giấy tờ" cho Cơ quan quản lý để hiển thị cho chủ thể trên Ứng dụng. Lịch sử gồm thông tin, giấy tờ, mục đích, số lượt, thời gian, đối tượng khai thác | Đã có nhật ký giao dịch VNeID, nhưng chưa ghi **mục đích** và chưa có cơ chế cung cấp lịch sử (O1). Nghị định không nói gì về lưu trữ khóa ký | Cao |
| 5 | Bảo vệ dữ liệu cá nhân | Khoản 4 Điều 4 mới (Điều 2, tr. 1); khoản 6 Điều 8 mới (tr. 3); khoản 7 Điều 18 mới (tr. 8) | Khai thác phải "được sự đồng ý của chủ thể thông tin". Thông tin đã xác thực hoặc khai thác "không được chia sẻ, cung cấp cho cơ quan, tổ chức, cá nhân khác. Trừ trường hợp được yêu cầu chia sẻ bởi chủ thể dữ liệu hoặc pháp luật có quy định khác" | Luồng merchant chuyển nguyên `userInfo` cho **2 merchant**. Cần pháp chế xác định việc công dân xác nhận chia sẻ trên VNeID có được coi là "chủ thể dữ liệu yêu cầu chia sẻ" cho merchant hay không (PC-1) | **Cao** |
| 6 | Chuẩn kỹ thuật, an ninh kết nối | Khoản 1–5 Điều 18 mới (tr. 7–8); khoản 13 Điều 34 mới (Điều 15, tr. 10) | Khoản 1: nhóm cơ quan nhà nước, dịch vụ công… kết nối khi đáp ứng an ninh mạng "tối thiểu cấp độ 3". Khoản 2: gửi văn bản đề nghị nêu phạm vi, mục đích, kèm tài liệu chứng minh cấp độ 3. Khoản 3: kiểm tra an ninh trước khi kết nối. Khoản 4: kết nối trong 05 ngày làm việc. Khoản 5: đơn vị có nhu cầu dùng dịch vụ xác thực điện tử kết nối "thông qua tổ chức cung cấp dịch vụ xác thực điện tử". Khoản 13 Điều 34 mới: kiểm tra định kỳ hoặc đột xuất về bảo vệ dữ liệu cá nhân và an ninh mạng | Hệ thống đã ở cấp độ 3; hồ sơ kết nối do VNPT ký với Bộ Công an (CTO xác nhận 11/12/2026). Còn lỗi tắt kiểm tra TLS và endpoint không xác thực (T1, T2). Chưa có bản hồ sơ trong tài liệu, nên chưa xác định được kết nối theo khoản 2 hay khoản 5 (L1) | **Cao** |
| 7 | Nghĩa vụ báo cáo | Đã rà Điều 1–20 và Phụ lục (tr. 1–30) | **Không có nghĩa vụ báo cáo định kỳ** cho đơn vị kết nối. Các nghĩa vụ gần nhất là: cung cấp lịch sử khai thác (khoản 6 Điều 18 mới, tr. 8, đã xét ở mảng 4); hồ sơ đề nghị kết nối nêu phạm vi, mục đích (khoản 2, tr. 7). Việc "báo cáo Thủ tướng" ở khoản 4 Điều 20 (tr. 13) là nghĩa vụ của Bộ Công an | Không phát sinh báo cáo mới. Chỉ cần đáp ứng mảng 4 | Thấp |
| 8 | Chế tài | Đã rà Điều 1–20 (tr. 1–14): **không có điều xử phạt.** Các biện pháp quản lý: điểm b khoản 2 Điều 15 mới (tr. 6–7); khoản 13 Điều 34 mới (tr. 10); khoản 4 Điều 20 (tr. 13) | Tự động khóa tài khoản định danh tổ chức khi tổ chức "vi phạm thỏa thuận sử dụng Ứng dụng định danh quốc gia". Cơ quan quản lý kiểm tra định kỳ hoặc đột xuất. Bộ Công an hướng dẫn, kiểm tra, đôn đốc. Mức phạt hành chính nằm ở văn bản xử phạt khác, ngoài phạm vi báo cáo này | Nếu VNPT dùng tài khoản định danh tổ chức trong quan hệ kết nối, vi phạm có thể dẫn tới bị khóa và dừng luồng eKYC qua VNeID. [Giả định: kết nối gắn với tài khoản định danh tổ chức của VNPT. Cần xem bản hồ sơ kết nối để xác nhận] | TB |

---

## 3. Bảng GAP so với hiện trạng

Gốc mã nguồn viết tắt: `SS2` = `/Users/aragorn/Work/SmartCA/WORKING/20.Development/40.Code/10.Code/SignService.v2`; `SAM` = `/Users/aragorn/Work/si.lineca.smartca-sam/WORKING`.

### 3.1 Pháp lý và quy trình

| # | Yêu cầu (mảng ở mục 2) | Hiện trạng | Bằng chứng | GAP |
|---|---|---|---|---|
| L1 | Kết nối theo đúng trình tự ở khoản 2–5 Điều 18 mới (tr. 7–8) (mảng 6) | SmartCA gọi AgentGW của Bộ Công an với mã `code=VNPT-SMARTCA`, đường dẫn `/api/tcdn/...`. **Hồ sơ kết nối VNeID do VNPT ký với Bộ Công an** | CTO xác nhận 11/12/2026; `SS2/.archify/sequence-vneid-merchant-20261126-084512/candidate.json` (bước "POST init"); `SS2/SignService.Core.VNeID.Api/Controllers/UserController.cs:367` | **Còn GAP về bằng chứng:** chưa có bản hồ sơ trong tài liệu dự án (CTO chọn phương án mặc định ngày 13/12/2026: chưa có bản hồ sơ kết nối và Giấy xác nhận XT03). Vì vậy chưa xác định được (a) kết nối theo khoản 2 (đề nghị kết nối) hay khoản 5 (qua tổ chức cung cấp dịch vụ xác thực điện tử), và (b) VNPT có Giấy xác nhận dịch vụ xác thực điện tử theo Mẫu XT03 hay không. NĐ 320 không có điều khoản chuyển tiếp, nên cần pháp chế xác định hồ sơ ký trước 28/09/2026 có phải bổ sung hay không (PC-2) |
| L2 | Không chia sẻ tiếp thông tin đã xác thực, khoản 7 Điều 18 mới (tr. 8) (mảng 5) | SmartCA đóng vai trung gian cho **2 merchant** đang dùng luồng VNeID (CTO xác nhận 11/12/2026). Merchant đăng ký, khởi tạo giao dịch, rồi lấy kết quả. `userInfo` (JWS chứa thông tin công dân) được trả nguyên văn cho merchant qua `get-transaction`. Callback tới merchant chỉ gửi `requestId`, `resultCode`, `resultDesc`, `txnId` (không có `userInfo`), nên merchant chỉ lấy được dữ liệu công dân qua `get-transaction` | `SS2/SignService.Core.VNeID.Api/Controllers/VneIdController.cs:241-260` (chuyển nguyên status, header và `RawBytes` nhận từ AgentGW); `Controllers/VneIdCallbackController.cs:207` (callback gửi `VNeIDCallbackRequestDto`, gồm 4 trường trên); `candidate.json` (bước get-transaction: "Pass-through… body byte-for-byte từ AgentGW") | **GAP lớn.** Ngoại lệ của khoản 7 là "chủ thể dữ liệu" yêu cầu, tức công dân, không phải merchant. Cần pháp chế cho ý kiến (PC-1). Vì chỉ có 2 merchant nên phạm vi ảnh hưởng khoanh vùng được: có thể rà từng hợp đồng và từng luồng dữ liệu |
| L3 | Có sự đồng ý của chủ thể, khoản 6 Điều 8 mới (tr. 3) (mảng 5) | Công dân xác nhận chia sẻ trên VNeID. SmartCA lưu file "GiayXacNhanThongTinDuocChiaSeTuVNeID.pdf" khi cấp chứng thư | `candidate.json` (bước "3. Công dân xác nhận chia sẻ"), `SS2/SignHub.CA/Api/CredentialApi.cs:80` | Luồng cấp chứng thư đạt. Luồng merchant: sự đồng ý được ghi nhận ở VNeID, nhưng chưa rõ nội dung đồng ý có nêu tên merchant là bên nhận cuối cùng không. [Giả định] VNeID hiển thị tên merchant. Câu này liên quan trực tiếp tới PC-1 |
| L4 | Danh mục văn bản pháp lý nội bộ đúng | Danh mục ghi NĐ 320 là "không tìm thấy" | `SAM/30.Reference/20.Technical/Phap-ly/Danh_muc_van_ban.md:56` | Cần sửa dòng này và lưu bản PDF chính thức vào `Phap-ly/`. Em không sửa vì nằm ngoài worktree |

### 3.2 Sản phẩm và kỹ thuật

| # | Yêu cầu | Hiện trạng | Bằng chứng | GAP |
|---|---|---|---|---|
| T1 | Duy trì an ninh mạng cấp độ 3 và qua được kiểm tra định kỳ hoặc đột xuất (khoản 13 Điều 34 mới, tr. 10); bảo mật thông tin khai thác (khoản 4 Điều 4 mới, tr. 1); chủ thể danh tính điện tử tuân thủ pháp luật về bảo vệ dữ liệu cá nhân và an ninh mạng (điểm đ khoản 3 Điều 33 mới, tr. 10) (mảng 6) | Hệ thống đã ở cấp độ 3 (CTO xác nhận 11/12/2026). Tuy vậy, mã nguồn **tắt kiểm tra chứng chỉ** (`delegate { return true; }`) ở **16 chỗ**, gồm luồng chính sang AgentGW và lệnh gọi sang `withdrawUrl` và `callbackUrl` của merchant | Gốc `SS2/SignService.Core.VNeID.Api/`: luồng chính sang AgentGW `Controllers/VneIdController.cs:69` (init), `:212` (get-transaction), `:303` (receive-result), `:443` (call-api, đánh dấu obsolete); `Bussiness/AgentGwBusisness.cs:88`; `Controllers/UserController.cs:147`; sang merchant `Controllers/VneIdCallbackController.cs:103` (`withdrawUrl`), `:191` (`callbackUrl`); `Helpers/CoreServiceClient/ICoreClient.cs:179, 230, 286, 340, 402, 489`; `Startup.cs:103` (backchannel JWT); `Program.cs:53`. Đã nêu ở `AUDIT_REPORT.md` mục C2 (dòng 55-61). Số 16 là kết quả dò `return true` trong các callback kiểm tra chứng chỉ ngày 14/12/2026 | **GAP lớn.** Xếp cấp độ không xóa được lỗi trong mã. Đây vẫn là phát hiện khi Bộ Công an kiểm tra định kỳ hoặc đột xuất. Kẻ tấn công có thể nghe lén hoặc giả mạo kênh kết nối, gây lộ dữ liệu công dân. Dữ liệu lộ do bị tấn công không hẳn là "chia sẻ" theo khoản 7 Điều 18 mới, nhưng là vi phạm nghĩa vụ bảo mật (khoản 4 Điều 4 mới) và nghĩa vụ tuân thủ về an ninh mạng, bảo vệ dữ liệu cá nhân (điểm đ khoản 3 Điều 33 mới) |
| T2 | Như T1 | `/vneid/init` và `/vneid/get-transaction` không yêu cầu xác thực; `/vneid/authorize/callback` không xác thực bên gọi. Một số endpoint trong `UserController` để `[AllowAnonymous]`, dòng `[Authorize]` bị comment | `VneIdController.cs:20-23`: lớp controller không có `[Authorize]`; `Startup.cs:72` gọi `AddControllers()` mà không đăng ký bộ lọc xác thực chung; vì vậy `/vneid/init` (`VneIdController.cs:50-52`) và `/vneid/get-transaction` (`:150-152`) không cần xác thực. `UserController.cs:84-85, 307-308, 530-531` (`[AllowAnonymous]`, `[Authorize]` bị comment). Tham khảo thêm `candidate.json` (bước init, get-transaction, callback) | **GAP lớn**, cùng lý do với T1. Ai biết `transactionId` cũng có thể lấy thông tin công dân |
| T3 | Kiểm tra `orgCode` khớp giao dịch | Khi giao dịch không khớp `orgCode`, hệ thống chỉ ghi warning; các lệnh `return` bị comment. **Không cần `orgCode` cũng lấy được dữ liệu:** bỏ trống `orgCode` thì `org = null`, hệ thống vẫn chuyển tiếp yêu cầu sang AgentGW. Ngoài ra, nếu không tìm thấy giao dịch thì dòng 196 ném NullReferenceException (lệnh `return` ở dòng 189-193 cũng bị comment) | `VneIdController.cs:160-164` (`org` chỉ được tra khi có `orgCode`), `:186-194` (không tìm thấy giao dịch chỉ ghi warning), `:196-204` (lệch `orgCode` chỉ có `LogWarning`, `return` bị comment) | GAP: merchant này có thể đọc giao dịch của merchant kia, và bên không khai `orgCode` cũng đọc được. Với 2 merchant, đây là rủi ro chia sẻ chéo trực tiếp |
| T4 | Phân biệt mức 01 và 02, khoản 1–2 Điều 9 mới (tr. 3) (mảng 2, 3) | Thiết kế SAM 2.0 cho phép thay bước định danh bằng VNeID mức 2 | `SAM/20.Development/30.Design/10.HighlevelDesign/SAM2.0-Thiet-ke-hop-nhat.md:397` | Chưa thấy mã nguồn kiểm tra mức tài khoản trong `userInfo`. [Giả định] AgentGW chỉ trả dữ liệu khi tài khoản đủ mức |
| T5 | Xử lý trạng thái khóa tài khoản, khoản 1 Điều 15 mới (tr. 6) (mảng 3) | Không thấy luồng nhận thông báo khóa hoặc kiểm tra lại trạng thái tài khoản. Trạng thái `VNEID_CALL_WITHDRAW` chỉ xử lý trường hợp công dân rút lại đồng ý | `SS2/SignService.Core.IdentityServer.Entities/Models/VNeIDTransaction.cs:53-65` | GAP vừa: cần quyết định có kiểm tra lại trạng thái trước khi cấp chứng thư hoặc trước khi ký hay không |
| T6 | Khách nước ngoài và tổ chức có tài khoản định danh, Điều 7 mới (tr. 2) (mảng 3) | Luồng VNeID dùng `citizenPid` và tạo `Uid = VNEID_{...}` | `SS2/SignHub.CA/Api/CertificateAuthorityApi.cs:416, 712` (tạo `VNEID_{...}`), `:818` (gán `Uid` từ `citizenPid`) | Cơ hội sản phẩm, chưa phải nghĩa vụ. [Giả định] luồng hiện tại chỉ phục vụ công dân Việt Nam |
| T7 | Như T1 (bảo mật kênh kết nối, khoản 4 Điều 4 mới, tr. 1; khoản 13 Điều 34 mới, tr. 10) | **Khóa API viết cứng trong mã nguồn**, dùng làm giá trị mặc định khi gọi sang merchant. Khi bên gọi gửi header `api_key`, khóa được ghi ra log (mức Debug) | `SS2/SignService.Core.VNeID.Api/Controllers/VneIdCallbackController.cs:84, 166` (khóa viết cứng), `:170` (`LogDebug` ghi khóa ra log); đã nêu ở `AUDIT_REPORT.md` mục C1 (AUDIT ghi dòng 85, 167; mã hiện tại là 84, 166). **Báo cáo này không chép giá trị khóa** | GAP lớn về an ninh: ai đọc được mã hoặc log đều có khóa. Đề xuất gộp vào yêu cầu riêng cùng T1–T3 (P0-3) |

### 3.3 Vận hành

| # | Yêu cầu | Hiện trạng | Bằng chứng | GAP |
|---|---|---|---|---|
| O1 | Lưu và cung cấp lịch sử khai thác (thông tin, giấy tờ, mục đích, số lượt, thời gian, đối tượng), khoản 6 Điều 18 mới (tr. 8) (mảng 4) | Mỗi giao dịch có `merchantId`, `merchantName`, `createdDate`, `ActionLogs`, `getInfo_*` | `VNeIDTransaction.cs:16-51, 67-79` | Thiếu trường **mục đích khai thác**. Chưa có cơ chế cung cấp lịch sử cho Cơ quan quản lý. Chưa có chính sách thời gian lưu |
| O2 | Bảo mật và tuân thủ pháp luật về bảo vệ dữ liệu cá nhân, khoản 4 Điều 4 mới (tr. 1) (mảng 5) | (a) `getInfo_UserInfo` (JWS chứa thông tin công dân) được lưu trong MongoDB. (b) **Thông tin công dân sau khi giải mã được ghi ra log ở mức Information** | (a) `VNeIDTransaction.cs:45`; `VneIdController.cs:232`; `candidate.json` (bước "lưu getInfo_UserInfo"). (b) `SS2/SignService.Core.VNeID.Api/Controllers/UserController.cs:118, 217, 342, 420` (`LogInformation("GetTransactionId UserInfoDto {@model}", ...)`) | (a) Cần quyết định thời gian lưu, cách mã hóa và xóa. (b) **GAP:** log chứa dữ liệu cá nhân của công dân, nằm ngoài cơ chế lưu và xóa của giao dịch; cần bỏ hoặc che các trường cá nhân khi ghi log. Các nguyên tắc cụ thể (như tối thiểu hóa, thời hạn lưu) cần đối chiếu Luật 91/2025 và NĐ 356/2025 (đã có trong `SAM/30.Reference/20.Technical/Phap-ly/`); báo cáo này chưa dẫn điều khoản cụ thể của hai văn bản đó |
| O3 | Callback tới merchant đáng tin cậy | Lỗi gọi merchant chỉ được ghi log, không thử lại | `candidate.json` (bước callback: "chỉ được ghi log, không retry") | GAP nhỏ, chủ yếu về chất lượng dịch vụ |
| O4 | Hồ sơ an ninh mạng cấp độ 3 cho hệ thống kết nối, khoản 1–2 Điều 18 mới (tr. 7) | **Hệ thống kết nối đã ở cấp độ 3** | CTO xác nhận 11/12/2026. Thư mục kiểm định: `/Users/aragorn/Work/SmartCA_Doc/WORKING/Tổng hợp/07.Kiểm_định/` | **Còn GAP về bằng chứng:** chưa có bản hồ sơ cấp độ trong tài liệu dự án (CTO chọn phương án mặc định ngày 13/12/2026: chưa có), nên chưa xác nhận được `VNeID.Api` có nằm trong phạm vi hệ thống đã được xếp cấp độ 3 hay không |

### 3.4 Khách hàng

| # | Yêu cầu | Hiện trạng | Bằng chứng | GAP |
|---|---|---|---|---|
| C1 | Merchant dùng thông tin công dân đúng phạm vi, khoản 7 Điều 18 mới (tr. 8) (mảng 5) | **2 merchant** đang dùng luồng VNeID (CTO xác nhận 11/12/2026). Merchant đăng ký bằng API key hệ thống, khai báo `callbackUrl` và `withdrawUrl` | `SS2/SignService.Core.IdentityServer.Entities/Models/VNeIdService.cs` | Chưa thấy điều khoản hợp đồng ràng buộc merchant về NĐ 320 và bảo vệ dữ liệu cá nhân. [Giả định] hợp đồng của 2 merchant hiện chưa có điều khoản này. Chỉ có 2 hợp đồng, nên rà và bổ sung được nhanh |
| C2 | Thông báo cho khách hàng | Không có bằng chứng | — | [Giả định] chưa thông báo cho 2 merchant về khả năng luồng thay đổi sau khi có ý kiến pháp chế |
| C3 | Khách nước ngoài và tổ chức | — | — | Cơ hội mở rộng tệp khách hàng (Điều 7 mới, tr. 2). Có thể đăng ký tiện ích trên Ứng dụng "theo nhu cầu" (khoản 4 Điều 33 mới, tr. 10). Cần quyết định sản phẩm |

---

## 4. Mốc hiệu lực và lộ trình chuyển tiếp

| Mốc | Nội dung | Căn cứ (PDF gốc) | Áp dụng cho SmartCA? |
|---|---|---|---|
| 13/08/2026 | Ban hành | tr. 1 | — |
| **28/09/2026** | **Có hiệu lực** | Đoạn 1 khoản 3 Điều 20, tr. 13 | **Có. Phải tuân thủ ngay.** |
| Kết nối đã có trước 28/09/2026 | **Không có điều khoản chuyển tiếp.** Điều 20 chỉ có chuyển tiếp cho nền tảng số quốc gia và tài khoản giao dịch điện tử (hai dòng dưới) | Điều 20, tr. 12–14 | Có. Kết nối VNeID hiện tại phải đáp ứng Điều 18 mới từ 28/09/2026. Việc có phải bổ sung hồ sơ hay không: chờ pháp chế (PC-2) |
| **31/12/2026** (a) | "Các nền tảng số quốc gia phải tích hợp việc sử dụng tài khoản định danh điện tử trong xác thực, đăng nhập, thực hiện các giao dịch…" | Đoạn 2 khoản 3 Điều 20, tr. 13 | **Hiện chưa có căn cứ để áp dụng** (đã tra ngày 13/12/2026, xem 4.1). Trong phần đã đọc của danh mục chính thức đang hiệu lực (QĐ 1132/QĐ-TTg, danh mục nền tảng số dùng chung quốc gia) không thấy SmartCA. Chưa tìm thấy danh mục "nền tảng số quốc gia" do Bộ KH&CN công bố theo Điều 35 mới (tr. 11). Cần theo dõi (P2-5, câu hỏi mở 2) |
| **31/12/2026** (b) | Tài khoản giao dịch điện tử theo khoản 9 Điều 40 (trừ lĩnh vực ngân hàng) đã tạo trước 28/09/2026 phải được liên kết, xác thực với tài khoản định danh điện tử | Đoạn 3 khoản 3 Điều 20, tr. 13; khoản 9 Điều 40 mới, tr. 12 | **Không áp dụng trực tiếp:** chữ ký số và dịch vụ tin cậy không có trong danh sách lĩnh vực ở khoản 9. Gián tiếp: nếu merchant thuộc lĩnh vực trong danh sách (ví dụ chứng khoán, hóa đơn điện tử) thì merchant có nghĩa vụ riêng. Cần theo dõi danh mục do các bộ ban hành theo khoản 10 Điều 40 (tr. 12) |
| **30/06/2027** | Tài khoản giao dịch điện tử theo khoản 9 Điều 40 thuộc lĩnh vực ngân hàng, đã tạo trước 28/09/2026, phải được liên kết, xác thực | Đoạn 4 khoản 3 Điều 20, tr. 13 | **Không áp dụng:** SmartCA không phải tài khoản ngân hàng |

### 4.1 Kết quả tra danh mục nền tảng số (13/12/2026)

| Câu hỏi | Kết quả | Nguồn |
|---|---|---|
| (a) Văn bản danh mục đang có hiệu lực | **QĐ 1132/QĐ-TTg ngày 24/06/2026** của Thủ tướng Chính phủ (KT. Thủ tướng, Phó Thủ tướng Hồ Quốc Dũng ký), "ban hành Tiêu chí và Danh mục nền tảng số dùng chung quốc gia trong các cơ quan thuộc hệ thống chính trị". Có hiệu lực từ ngày ký. Danh mục có 79 nền tảng: Nhóm A gồm 17 nền tảng dùng chung cho nhiều ngành, Nhóm B gồm 62 nền tảng chuyên ngành. QĐ này bãi bỏ QĐ 2618/QĐ-BKHCN ngày 11/09/2025 ("Danh mục và kế hoạch triển khai nền tảng số quốc gia, nền tảng số dùng chung của ngành, lĩnh vực, vùng"). **Chưa lấy được bản PDF gốc:** số hiệu, ngày và tên được xác nhận qua QĐ 2279/QĐ-TTg (chính thống) và cổng Bộ KH&CN; nội dung danh mục và điều khoản bãi bỏ mới đọc qua luatvietnam | [QĐ 2279/QĐ-TTg tr. 2 (datafiles.chinhphu.vn)](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/11/2279_qdttg_18112026_2-signed.signed.pdf); [mst.gov.vn, 28/06/2026](https://mst.gov.vn/ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-197260628124806314.htm); [luatvietnam](https://luatvietnam.vn/thong-tin/quyet-dinh-1132-qd-ttg-2026-ban-hanh-tieu-chi-danh-muc-nen-tang-so-dung-chung-quoc-gia-438670-d1.html) |
| Phân biệt khái niệm | QĐ 1132 dùng khái niệm **"nền tảng số dùng chung quốc gia"**, phạm vi **trong các cơ quan thuộc hệ thống chính trị**. Còn NĐ 320 dùng **"nền tảng số quốc gia"** (đoạn 2 khoản 3 Điều 20, tr. 13), và Điều 35 mới (tr. 11) giao Bộ KH&CN "công bố các nền tảng số quốc gia do các bộ, ngành, **doanh nghiệp** triển khai". Hai khái niệm này không trùng nhau trên câu chữ. QĐ 2618 cũ có gộp "nền tảng số quốc gia" nhưng đã bị bãi bỏ. Ngoài QĐ 1132, **chưa tìm thấy** văn bản nào của Bộ KH&CN công bố danh mục "nền tảng số quốc gia" theo Điều 35 mới | PDF NĐ 320 tr. 11, 13; [QĐ 2279 (datafiles.chinhphu.vn)](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/11/2279_qdttg_18112026_2-signed.signed.pdf); [mst.gov.vn](https://mst.gov.vn/ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-197260628124806314.htm); [luatvietnam](https://luatvietnam.vn/thong-tin/quyet-dinh-1132-qd-ttg-2026-ban-hanh-tieu-chi-danh-muc-nen-tang-so-dung-chung-quoc-gia-438670-d1.html) |
| (b) SmartCA hoặc ký số của VNPT có trong danh mục không | **Không thấy trong phần đã đọc.** Trong phần đã đọc (Nhóm A đủ 17 tên; Nhóm B qua tóm tắt và tin bài), không thấy nền tảng nào về chữ ký số, ký số từ xa, chứng thực chữ ký số hay dịch vụ tin cậy, và không thấy VNPT. Mục gần nhất là STT 3 Nhóm A "Nền tảng định danh và xác thực điện tử" (Bộ Công an), là nền tảng định danh, không phải ký số. Mọi nền tảng được nêu đều do bộ, ngành chủ quản. Vì chưa đọc nguyên văn Nhóm B, kết quả này chưa phải khẳng định tuyệt đối | [mst.gov.vn](https://mst.gov.vn/ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-197260628124806314.htm); [luatvietnam](https://luatvietnam.vn/thong-tin/quyet-dinh-1132-qd-ttg-2026-ban-hanh-tieu-chi-danh-muc-nen-tang-so-dung-chung-quoc-gia-438670-d1.html); [VTV](https://vtv.vn/ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-100260626080620797.htm); [Tạp chí Công Thương](https://tapchicongthuong.vn/chinh-thuc-ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-528907.htm) |
| (c) Hạn 31/12/2026 có áp dụng cho SmartCA không | **Hiện chưa có căn cứ để áp dụng.** Trong phần đã đọc của các danh mục chính thức đã tìm được không thấy SmartCA. Mức chắc chắn **chưa tuyệt đối**, vì ba lý do: (1) Bộ KH&CN chưa công bố (hoặc em chưa tìm thấy) danh mục theo Điều 35 mới; (2) chưa đọc được nguyên văn Nhóm B trên bản gốc; (3) chưa có ý kiến pháp chế về việc "nền tảng số quốc gia" ở Điều 20 có được hiểu theo danh mục QĐ 1132 hay không (PC-5). Không cần huy động làm gấp trước 31/12/2026, nhưng phải theo dõi (P2-5) | Tổng hợp |

### 4.2 Lộ trình đề xuất

Tính từ khi CTO duyệt bản v2.1:
- **Tuần 1:**
  - CTO chuyển mục "Câu hỏi chuyển pháp chế" (gồm PC-5 mới);
  - tạm dừng nhận merchant mới cho luồng VNeID;
  - CTO chốt rồi mở yêu cầu riêng để dev sửa T1, T2, T3, T7 và lỗi NullReferenceException tại `VneIdController.cs:196` (CTO chọn phương án mặc định ngày 13/12/2026 cho T1–T3; T7 và lỗi dòng 196 đề xuất gộp vào; yêu cầu #2 không sửa mã);
  - bỏ hoặc che dữ liệu công dân khi ghi log (O2b), gộp vào cùng yêu cầu riêng trên;
  - tìm và lưu bản hồ sơ kết nối, hồ sơ cấp độ 3, Giấy xác nhận XT03 vào tài liệu (L1, O4). CTO chọn phương án mặc định ngày 13/12/2026: chưa có các bản này.
- **Tuần 2–4:**
  - thêm trường mục đích và quy trình cung cấp lịch sử khai thác (O1);
  - quy định thời gian lưu `userInfo` (O2);
  - rà và bổ sung 2 hợp đồng merchant (C1), thông báo cho merchant (C2);
  - sửa danh mục văn bản nội bộ (L4).
- **Sau khi có ý kiến pháp chế:**
  - điều chỉnh luồng merchant (L2, L3);
  - bổ sung hồ sơ kết nối nếu cần (PC-2);
  - nếu pháp chế cho rằng SmartCA thuộc diện "nền tảng số quốc gia" (PC-5), lập kế hoạch tích hợp tài khoản định danh điện tử.
- **Định kỳ hằng tháng:** theo dõi Bộ KH&CN công bố danh mục nền tảng số quốc gia theo Điều 35 mới, và các điều chỉnh của QĐ 1132/QĐ-TTg (P2-5).
- **Quý 1/2027:**
  - kiểm tra lại trạng thái tài khoản (T5);
  - kiểm tra mức tài khoản (T4);
  - thử lại callback (O3);
  - xem xét mở rộng cho khách nước ngoài và tổ chức (T6, C3).

---

## 5. Rủi ro và khuyến nghị

| Ưu tiên | Rủi ro | Khuyến nghị | Liên quan |
|---|---|---|---|
| ~~P0-1~~ **Đã đóng** | Phân tích dựa trên nguồn thứ cấp và thiếu Điều 15–20 | **Đã xong ngày 11/12/2026:** đối chiếu toàn văn với PDF gốc tại `/Users/aragorn/Downloads/320_2026_nd-cp_13082026-signed.signed.pdf` (30 trang, tr. 1–14 là thân, tr. 15–30 là Phụ lục). Các điểm lệch đã sửa theo mục 1.2. Kết quả: không có nghĩa vụ báo cáo mới, không có điều xử phạt, không có chuyển tiếp cho kết nối đã có, các hạn 31/12/2026 và 30/06/2027 không áp dụng trực tiếp cho tài khoản SmartCA | Mọi mục |
| **P0-2** | Luồng merchant chuyển nguyên thông tin công dân cho **2 merchant**. Có thể trái khoản 7 Điều 18 mới (tr. 8), vì ngoại lệ chỉ dành cho "chủ thể dữ liệu" yêu cầu. Mỗi lần merchant gọi `get-transaction`, `userInfo` được chuyển nguyên văn (`VneIdController.cs:241-260`); callback chỉ gửi mã kết quả và `txnId`. Lỗi T3 còn cho phép merchant đọc chéo giao dịch của nhau. Hậu quả có thể gồm: bị phát hiện khi kiểm tra (khoản 13 Điều 34 mới, tr. 10); bị khóa tài khoản tổ chức nếu bị coi là vi phạm thỏa thuận sử dụng (điểm b khoản 2 Điều 15 mới, tr. 6–7); dừng kết nối | CTO chuyển PC-1 cho pháp chế. Trong lúc chờ: tạm dừng nhận merchant mới; rà 2 hợp đồng (C1); đánh giá phương án chỉ trả cho merchant các trường dữ liệu tối thiểu. [Giả định] Với chỉ 2 merchant, phương án nào cũng làm được trong vài tuần; chưa có ước lượng của dev | L2, L3, C1, T3 |
| **P0-3** | Hệ thống ở cấp độ 3 nhưng mã nguồn còn tắt kiểm tra TLS (16 chỗ), có endpoint không xác thực, không chặn khi lệch hoặc thiếu `orgCode`, có khóa API viết cứng và bị ghi ra log, và lỗi NullReferenceException tại `VneIdController.cs:196`. Đây sẽ là phát hiện khi kiểm tra định kỳ hoặc đột xuất (khoản 13 Điều 34 mới, tr. 10). Nếu bị khai thác thì lộ dữ liệu công dân | **CTO chọn phương án mặc định ngày 13/12/2026:** T1, T2, T3 sẽ được mở thành **yêu cầu riêng** sau khi CTO chốt; yêu cầu #2 không sửa mã. Đề xuất gộp vào cùng yêu cầu đó: T7, lỗi dòng 196 và việc bỏ dữ liệu công dân khỏi log (O2b). Đề nghị mở trong tuần 1. Sau khi sửa, cập nhật `AUDIT_REPORT.md` (mục C1 đang ghi số dòng cũ) | T1, T2, T3, T7, O2 |
| P1-1 | Thiếu trường mục đích và cơ chế cung cấp lịch sử khai thác (khoản 6 Điều 18 mới, tr. 8) | Bổ sung theo đủ 6 thành phần của khoản 6 | O1 |
| P1-2 | Lưu `userInfo` không có thời hạn (O2a) | Ban hành chính sách lưu và xóa; đối chiếu thêm Luật 91/2025 | O2 |
| ~~P1-3~~ **Đã hạ xuống P2-5** | Chưa rõ SmartCA có phải "nền tảng số quốc gia" không (hạn 31/12/2026, đoạn 2 khoản 3 Điều 20, tr. 13) | **Đã tra ngày 13/12/2026** (mục 4.1): trong phần đã đọc của danh mục chính thức đang hiệu lực (QĐ 1132/QĐ-TTg) không thấy SmartCA. Phần còn lại chuyển sang P2-5 | Mục 4.1 |
| P1-4 | **Chưa có** bản hồ sơ kết nối, hồ sơ cấp độ 3 và Giấy xác nhận XT03 (CTO chọn phương án mặc định ngày 13/12/2026: chưa có). Vì vậy chưa rõ kết nối theo khoản 2 hay khoản 5 Điều 18 mới, trong khi NĐ 320 không có chuyển tiếp. Nếu Bộ Công an kiểm tra (khoản 13 Điều 34 mới, tr. 10), SmartCA chưa có sẵn bằng chứng nội bộ | L1 và O4 giữ ở dạng GAP về bằng chứng. Đề nghị CTO giao người đầu mối xin bản sao từ VNPT và lưu vào tài liệu dự án; pháp chế trả lời PC-2 | L1, O4 |
| P2-1 | Bằng chứng eKYC hết giá trị khi tài khoản VNeID bị tự động khóa (khoản 1 Điều 15 mới, tr. 6) | Quyết định có kiểm tra lại trạng thái hay không | T5 |
| P2-2 | Cơ hội: khách nước ngoài và tổ chức có tài khoản định danh (Điều 7 mới, tr. 2) | Giao PM đánh giá thị trường | T6, C3 |
| P2-3 | Danh mục văn bản nội bộ đang ghi sai | Sửa dòng 56 của danh mục; lưu PDF chính thức vào `Phap-ly/` | L4 |
| P2-4 | Bộ KH&CN có thể đưa giao dịch chữ ký số hoặc dịch vụ tin cậy vào danh mục bắt buộc liên kết (khoản 10 Điều 40 mới, tr. 12) | Theo dõi văn bản của Bộ KH&CN | Mục 4 |
| P2-5 | Kết luận "hạn 31/12/2026 chưa áp dụng cho SmartCA" chưa tuyệt đối: Bộ KH&CN chưa công bố (hoặc chưa tìm thấy) danh mục "nền tảng số quốc gia" theo Điều 35 mới (tr. 11); chưa đọc được bản gốc PDF của QĐ 1132/QĐ-TTg; chưa có ý kiến pháp chế về cách hiểu khái niệm (nguồn: mục 4.1) | Lưu bản gốc QĐ 1132 vào `Phap-ly/` khi tải được và đọc nguyên văn Nhóm B; pháp chế trả lời PC-5; theo dõi hằng tháng các công bố của Bộ KH&CN | Mục 4.1 |

---

## 6. Câu hỏi chuyển pháp chế

CTO sẽ tự chuyển các câu dưới đây; báo cáo này không ghi nhận là đã gửi.

- **PC-1 (khoản 7 Điều 18 mới, PDF tr. 8):** SmartCA nhận `userInfo` từ hệ thống định danh rồi trả nguyên văn cho merchant khi merchant gọi `get-transaction` (hiện có 2 merchant; callback chỉ báo mã kết quả, không kèm `userInfo`). Việc công dân xác nhận chia sẻ trên VNeID có được coi là "được yêu cầu chia sẻ bởi chủ thể dữ liệu" cho merchant không? Nếu không, SmartCA phải chuyển sang mô hình nào: chỉ trả kết quả xác thực, hay để merchant tự kết nối qua tổ chức cung cấp dịch vụ xác thực điện tử (khoản 5, tr. 8)?
- **PC-2 (Điều 18 mới, tr. 7–8; Điều 20, tr. 12–14):** NĐ 320 không có điều khoản chuyển tiếp. Hồ sơ kết nối VNeID mà VNPT ký với Bộ Công an trước 28/09/2026 có phải bổ sung theo khoản 2 (văn bản nêu phạm vi, mục đích, tài liệu chứng minh cấp độ 3) hoặc theo phương án ở khoản 5 không?
- **PC-3 (khoản 6 Điều 18 mới, tr. 8):** "Mục đích khai thác" phải ghi ở mức nào (theo từng giao dịch hay theo từng loại dịch vụ)? Lịch sử khai thác được cung cấp theo hình thức nào và với tần suất nào?
- **PC-4 (khoản 2, 3 Điều 7 mới, tr. 2):** tài khoản định danh của người nước ngoài và tổ chức được cấp "không phân biệt theo mức độ". Loại tài khoản này có đáp ứng yêu cầu định danh mức 02 khi cấp chứng thư theo NĐ 23/2025 không?
- **PC-5 (đoạn 2 khoản 3 Điều 20, tr. 13; Điều 35 mới, tr. 11):** hạn 31/12/2026 áp cho "các nền tảng số quốc gia". Hiện danh mục chính thức đang hiệu lực là QĐ 1132/QĐ-TTg ngày 24/06/2026, nhưng QĐ này dùng khái niệm "nền tảng số dùng chung quốc gia trong các cơ quan thuộc hệ thống chính trị", và trong phần đã đọc không thấy SmartCA (nguồn: mục 4.1). Khi Bộ KH&CN chưa công bố danh mục theo Điều 35 mới, có thể kết luận SmartCA không thuộc diện phải tích hợp tài khoản định danh điện tử trước 31/12/2026 không?

## 7. Câu hỏi còn mở (cho CTO)

1. **Bản hồ sơ:** CTO chọn phương án mặc định ngày 13/12/2026: **chưa có** bản hồ sơ kết nối VNeID VNPT–Bộ Công an, hồ sơ cấp độ 3 và Giấy xác nhận XT03. Câu hỏi còn lại: ai sẽ là đầu mối xin bản sao từ VNPT, để đóng bằng chứng cho L1, O4 (P1-4)?
2. **Nền tảng số quốc gia (đã tra, còn phần theo dõi):** đã tra ngày 13/12/2026 (mục 4.1). Trong phần đã đọc của danh mục chính thức đang hiệu lực (QĐ 1132/QĐ-TTg) không thấy SmartCA. Câu hỏi còn lại: anh có tải được bản PDF gốc QĐ 1132 (vanban.chinhphu.vn hoặc Công báo) để em đọc nguyên văn Nhóm B không? Phần cách hiểu khái niệm đã chuyển pháp chế (PC-5), phần theo dõi ở P2-5.

---

## Nguồn đã tham khảo

**Văn bản gốc**
- `/Users/aragorn/Downloads/320_2026_nd-cp_13082026-signed.signed.pdf`: toàn văn chính thức, bản tải từ https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/8/320_2026_nd-cp_13082026-signed.signed.pdf (đã đối chiếu toàn bộ 30 trang)
- https://vanban.chinhphu.vn/?pageid=27160&docid=219189 (thông tin văn bản)

**Danh mục nền tảng số (tra ngày 13/12/2026)**
- https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/11/2279_qdttg_18112026_2-signed.signed.pdf (QĐ 2279/QĐ-TTg; tr. 2 dẫn chiếu QĐ 1132/QĐ-TTg)
- https://mst.gov.vn/ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-197260628124806314.htm (cổng Bộ KH&CN)
- https://luatvietnam.vn/thong-tin/quyet-dinh-1132-qd-ttg-2026-ban-hanh-tieu-chi-danh-muc-nen-tang-so-dung-chung-quoc-gia-438670-d1.html (thứ cấp)
- https://vtv.vn/ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-100260626080620797.htm, https://tapchicongthuong.vn/chinh-thuc-ban-hanh-danh-muc-79-nen-tang-so-dung-chung-quoc-gia-528907.htm, https://vov.vn/cong-nghe/danh-muc-nen-tang-so-dung-chung-quoc-gia-trong-co-quan-thuoc-he-thong-chinh-tri-post1309730.vov (thứ cấp)

**Thứ cấp (chỉ để tham khảo, đã thay bằng bản gốc)**
- https://expertis.vn/van-ban/nghi-dinh-320-2026-nd-cp-dinh-danh-va-xac-thuc-dien-tu/
- https://lsvn.vn/quy-dinh-moi-ve-dinh-danh-va-xac-thuc-dien-tu-a177636.html
- https://vov.gov.vn/chinh-phu-ban-hanh-quy-dinh-moi-ve-dinh-danh-va-xac-thuc-dien-tu-dtnew-1159394
- https://kpmg.com/vn/vi/insights/2026/09/decree-320-on-electronic-identification-and-authentication.html

**Thông tin CTO cung cấp**
- 11/12/2026: hệ thống kết nối ở cấp độ 3; hồ sơ kết nối VNeID do VNPT ký với Bộ Công an; hiện có 2 merchant dùng luồng VNeID; câu hỏi về luồng merchant để CTO tự chuyển pháp chế.
- 13/12/2026 (CTO chọn phương án mặc định cho cả 4 câu): duyệt GAP v2; giao tra danh mục nền tảng số quốc gia; chưa có bản hồ sơ kết nối, hồ sơ cấp độ 3 và Giấy xác nhận XT03 (L1, O4 giữ GAP về bằng chứng); T1–T3 mở thành yêu cầu riêng sau khi CTO chốt.

**Nội bộ**
- `SS2/SignService.Core.VNeID.Api/` (`Controllers/VneIdController.cs`, `VneIdCallbackController.cs`, `UserController.cs`, `Models/Dto/VNeIDCallbackRequestDto.cs`, `Bussiness/AgentGwBusisness.cs`, `Helpers/CoreServiceClient/ICoreClient.cs`, `Startup.cs`, `Program.cs`, `AUDIT_REPORT.md`); số dòng kiểm lại ngày 14/12/2026
- `SS2/SignService.Core.IdentityServer.Entities/Models/VNeIDTransaction.cs`, `VNeIdService.cs`
- `SS2/.archify/sequence-vneid-merchant-20261126-084512/candidate.json`
- `SS2/SignHub.CA/Api/CredentialApi.cs`, `CertificateAuthorityApi.cs`
- `SAM/20.Development/30.Design/10.HighlevelDesign/SAM2.0-Thiet-ke-hop-nhat.md`
- `SAM/30.Reference/20.Technical/Phap-ly/Danh_muc_van_ban.md`
