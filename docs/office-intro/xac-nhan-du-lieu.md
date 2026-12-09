# T2' Xác nhận `data.json`

- **Người làm:** Chung (Dev backend)
- **Ngày:** 09/12/2026 (việc #9)
- **Kết luận:** Đã xác nhận `docs/office-intro/data.json`. **Không sửa.**

## 1. Đối chiếu `team` với `.office/team/*.yaml`

| id | nickname | role | engine | skills | autonomy | hiredAt | retiredAt | Kết quả |
|---|---|---|---|---|---|---|---|---|
| anna | ✔ | ✔ BA Lead | ✔ | ✔ (3) | ✔ | ✔ | ✔ null | Khớp |
| annie | ✔ | ✔ BA | ✔ | ✔ (1) | ✔ | ✔ | ✔ 07:49:00.669Z | Khớp |
| chung | ✔ | ✔ Dev backend | ✔ | ✔ (1) | ✔ | ✔ | ✔ null | Khớp |
| soi | ✔ | ✔ Dev Frontend | ✔ codex | ✔ [] | ✔ run_commands | ✔ | ✔ null | Khớp |

Trường `status` (`active`/`retired`) là trường suy ra: `retiredAt` khác `null` thì `retired`. Cả 4 người đều đúng.

## 2. Đối chiếu `timeline` với git log

Lấy từ reflog của worktree văn phòng (giờ commit, UTC):

| Commit | Giờ commit (UTC) | Mốc trong `data.json` | Kết quả |
|---|---|---|---|
| `office: tuyển Annie` | 06:51:08 | 06:51:07.876Z hire annie | Khớp |
| `office: Annie nghỉ việc` | 07:49:01 | 07:49:00.669Z retire annie | Khớp |
| `office: tuyển Anna` | 07:49:56 | 07:49:56.162Z hire anna | Khớp |
| `office: tuyển Chung` | 08:31:00 | 08:31:00.620Z hire chung | Khớp |
| `office: tuyển Sói` | 08:31:36 | 08:31:36.591Z hire soi | Khớp |

Giờ commit lệch dưới 1 giây so với yaml, do commit được tạo ngay sau khi ghi yaml. `data.json` dùng giờ trong yaml (chính xác tới mili giây). Thứ tự các mốc đúng theo thời gian.

## 3. Trả lời câu hỏi của BA về cách viết role

Chung chọn **giữ `Dev backend` đúng như `chung.yaml`**. Lý do: `data.json` phải khớp nguyên văn với yaml, và sửa yaml thì cần CTO đồng ý.

Lưu ý: hiện yaml viết hoa không đồng đều (`Dev backend` và `Dev Frontend`). Nếu CTO muốn thống nhất thành `Dev Backend` thì sửa `chung.yaml` trước, sau đó Chung cập nhật `data.json` (2 chỗ: `team[chung].role` và `timeline` mốc hire chung). Anna sửa `ke-hoach.md` mục 1 cho khớp.

## 4. Ghi chú cho Sói (T3')

- Giờ trong `data.json` là UTC (`Z`). Khi hiển thị cần đổi sang giờ Việt Nam (UTC+7). Ví dụ Annie vào làm lúc 13:51 ngày 09/12/2026.
- Mục Đội ngũ lọc theo `status === "active"`. Annie chỉ hiện ở `timeline`.
