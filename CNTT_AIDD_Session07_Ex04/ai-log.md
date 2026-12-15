# Nhật ký giao việc - Ex04

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đọc `docs/team-answers.md` và `docs/specs/booking-window.md`, liệt kê tất cả chỗ bỏ ngỏ, tự thêm, đổi điều đã chốt hoặc còn thiếu trong spec. Không sửa file, không viết code." | Agent trả về danh sách các lỗi: sai 1 tháng vs 14 ngày, tự thêm màn quản trị, bỏ ngỏ ngày thứ 14, bỏ ngỏ lịch cũ, chỉ kiểm ở màn Đặt phòng, thiếu quy định đổi ngày và mốc giờ "hôm nay". | Đối chiếu với bảng 8 chỗ hở tự lập trước đó; ghi nhận 2 điểm agent tìm thêm được và 1 điểm agent sót ở mục Hành vi. |
| 2 | "Sửa `docs/specs/booking-window.md` theo đúng 6 điều đã chốt trong `docs/team-answers.md` và 2 quyết định bổ sung về đổi giờ/đổi ngày và mốc giờ máy chủ. Loại bỏ mọi câu mơ hồ. Không viết code." | Agent cập nhật toàn bộ `docs/specs/booking-window.md` với 5 mục rõ ràng và 5 tiêu chí nghiệm thu kiểm thử được. | Đọc lại từng dòng trong `booking-window.md` đối chiếu 1-1 với `team-answers.md`, xác nhận không có code nào được tạo/sửa. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đổi giờ / đổi ngày lịch cũ | Đổi giờ cùng ngày không kiểm lại; đổi sang ngày khác phải kiểm giới hạn 14 ngày. | Không làm hỏng lịch cũ đã đặt từ trước nhưng chặn việc lách giới hạn bằng thao tác đổi ngày. |
| Mốc tính "hôm nay" | Theo ngày lịch hiện tại của máy chủ. | Đảm bảo nhất quán khi máy chủ thực thi kiểm tra, không bị phụ thuộc đồng hồ trình duyệt. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:** Ở bản spec gốc do agent viết trước đó, agent tự đổi 14 ngày thành "một tháng", tự thêm "Nếu muốn, thêm màn quản trị", và để ngỏ nhiều câu kiểu "bị hủy hoặc giữ nguyên", "có thể được tính hoặc không". Ở lần duyệt mới, agent hơi sót chi tiết "ghi rõ ngày xa nhất còn đặt được" ngay trong mục Hành vi.
- **Phát hiện bằng cách nào:** Tự đọc kỹ đối chiếu từng dòng giữa `team-answers.md` và `booking-window.md` trước khi hỏi agent.
- **Đã xử lý và kiểm lại ra sao:** Yêu cầu agent sửa lại toàn bộ `booking-window.md`, đọc lại từng mục để chắc chắn không còn câu hai đường và khớp hoàn toàn với `team-answers.md`.
