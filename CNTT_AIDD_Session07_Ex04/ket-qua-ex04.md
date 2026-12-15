# Kết quả Bài tập Ex04: Spec còn bỏ ngỏ quyết định

## 1. Bảng chỗ hở tự lập trước khi hỏi agent

| STT | Câu trong spec gốc (`booking-window.md`) | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | "chỉ cho đặt trong khoảng một tháng tới" | Đổi điều đã chốt | Đổi lại thành **14 ngày kể từ hôm nay, tính cả ngày thứ 14** (theo `team-answers.md`). |
| 2 | "Nếu muốn, thêm màn quản trị để đổi số ngày." | Tự thêm / Đổi điều đã chốt | Bỏ hẳn câu này và đưa **"màn quản trị"** vào mục **Không làm**. |
| 3 | "web từ chối và báo lỗi phù hợp." | Bỏ ngỏ / Thiếu | Chốt rõ: **máy chủ từ chối** và lời báo phải **ghi rõ ngày xa nhất còn đặt được**. |
| 4 | "Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên." | Bỏ ngỏ / Đổi điều đã chốt | Chốt rõ: **giữ nguyên**, kể cả khi xa hơn 14 ngày. |
| 5 | "Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không." | Bỏ ngỏ | Chốt rõ: **tính cả ngày thứ 14** (`hôm nay + 14 ngày` đặt được, ngày thứ 15 bị từ chối). |
| 6 | (Chưa nhắc đến ngày hôm nay) | Thiếu | Bổ sung rõ: **hôm nay đặt được**, ngày đã qua (`hôm nay - 1`) bị từ chối. |
| 7 | "Giới hạn được kiểm ở màn Đặt phòng." | Thiếu / Đổi điều đã chốt | Chốt rõ: **máy chủ bắt buộc phải từ chối**, không chỉ chặn trên màn hình. |
| 8 | "Đặt một ngày quá xa thì hệ thống xử lý hợp lý." | Bỏ ngỏ | Viết lại tiêu chí nghiệm thu cụ thể, đo được (ngày thứ 14 thành công, ngày thứ 15 bị máy chủ từ chối và hiện rõ ngày xa nhất được đặt). |

---

## 2. Kết quả nhờ agent duyệt ở hội thoại mới

- **Chỗ agent tìm thêm được:**
  - Agent chỉ ra thêm rằng câu *"Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi"* trong spec gốc chưa có trong `team-answers.md`, và chưa rõ nếu người dùng **đổi ngày** (chứ không chỉ đổi giờ) thì xử lý ra sao.
  - Agent cũng lưu ý cần chốt mốc tính "hôm nay" (theo giờ máy chủ) để tránh lệch giữa trình duyệt và máy chủ.
- **Chỗ agent bỏ sót hoặc báo nhầm:**
  - Agent bỏ sót việc kiểm tra lại câu *"báo lỗi phù hợp"* ở mục Hành vi (chỉ nhắc ở Tiêu chí nghiệm thu) và chưa tách riêng yêu cầu test gửi thẳng API để chứng minh máy chủ thực sự từ chối.

---

## 3. Các chỗ chưa có trong `team-answers.md` được tự chốt

| Tình huống chưa có câu trả lời | Quyết định tự chốt | Lý do |
|---|---|---|
| Đổi giờ vs đổi ngày của lịch đã đặt | Đổi giờ cùng ngày thì không kiểm giới hạn 14 ngày; đổi sang ngày khác thì kiểm lại giới hạn 14 ngày. | Giữ nhất quán với quyết định "giữ nguyên lịch đã đặt từ trước" (không làm kẹt người dùng cần chỉnh giờ lịch cũ), đồng thời tránh lách luật bằng cách đặt gần rồi đổi sang ngày quá xa. |
| Mốc thời gian xác định "hôm nay" | Tính theo ngày lịch hiện tại của máy chủ. | Vì máy chủ là nơi thực thi kiểm tra bắt buộc, dùng ngày của máy chủ tránh trường hợp người dùng chỉnh giờ máy tính cá nhân để vượt rào. |

---

## 4. Kiểm tra lại sau khi giao agent sửa spec (không viết code)

- Đã đọc lại toàn bộ `docs/specs/booking-window.md` sau khi sửa:
  - Không còn từ ngữ hai đường ("hoặc", "nếu muốn", "phù hợp", "hợp lý").
  - Đủ 100% 6 điều đã chốt trong `docs/team-answers.md`.
  - Không viết bất kỳ dòng code nào theo đúng yêu cầu bài tập.
