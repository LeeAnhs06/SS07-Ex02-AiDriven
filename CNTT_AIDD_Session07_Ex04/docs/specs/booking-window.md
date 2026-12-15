# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt phòng trong khoảng từ **hôm nay** đến hết **ngày thứ 14 kể từ hôm nay** (tính cả ngày thứ 14); từ chối đặt ngày đã qua hoặc ngày vượt quá ngày thứ 14; kiểm tra bắt buộc ở **máy chủ** (có thể kết hợp hiển thị gợi ý/chặn trên giao diện) và hiện lời báo ghi rõ **ngày xa nhất còn đặt được**.
- Không làm: màn quản trị để đổi số ngày; hạn mức theo người; duyệt ngoại lệ.

## Hành vi
- Ngày **hôm nay** được phép đặt; các **ngày đã qua** (trước hôm nay) bị từ chối.
- Ngày xa nhất được phép đặt là `hôm nay + 14 ngày` (**tính cả** ngày thứ 14). Ngày từ `hôm nay + 15 ngày` trở đi bị từ chối.
- Việc kiểm tra giới hạn **bắt buộc thực hiện ở máy chủ** (API), không chỉ chặn trên màn hình.
- Khi bị từ chối do quá xa, hệ thống không lưu lịch và trả về lời báo lỗi **ghi rõ ngày xa nhất còn đặt được** (ví dụ: `"Chỉ được đặt phòng trước tối đa 14 ngày (xa nhất đến ngày DD/MM/YYYY)."`).
- Các lịch đã đặt từ trước được **giữ nguyên**, kể cả khi ngày đặt xa hơn 14 ngày so với hôm nay.

## Trường hợp biên
- Ngày thứ 14 (`hôm nay + 14 ngày`): **được phép** đặt.
- Ngày thứ 15 (`hôm nay + 15 ngày`): **bị từ chối**.
- Ngày hôm nay: **được phép** đặt; ngày hôm qua (`hôm nay - 1 ngày`): **bị từ chối**.
- Đổi giờ một lịch đã đặt (không đổi ngày): không kiểm giới hạn 14 ngày để không làm hỏng lịch cũ đã đặt từ trước; nếu đổi sang ngày khác thì áp dụng lại đầy đủ quy tắc đặt trong khoảng từ hôm nay đến ngày thứ 14.
- Mốc "hôm nay" được tính theo ngày lịch hiện tại của máy chủ.

## Tiêu chí nghiệm thu
1. Đặt phòng cho ngày **hôm nay** và ngày thứ **14** kể từ hôm nay (`hôm nay + 14 ngày`) đều thành công.
2. Đặt phòng cho ngày **hôm qua** (`hôm nay - 1 ngày`) bị máy chủ từ chối và không lưu vào dữ liệu.
3. Đặt phòng cho ngày thứ **15** (`hôm nay + 15 ngày`) bị máy chủ từ chối (kể cả khi gửi thẳng request tới API bỏ qua giao diện), không lưu vào dữ liệu, và lời báo lỗi ghi rõ ngày xa nhất còn đặt được.
4. Lịch đã tồn tại sẵn trong cơ sở dữ liệu có ngày xa hơn 14 ngày vẫn được giữ nguyên, không bị xóa hay hủy.
5. Không tồn tại màn hình quản trị cấu hình số ngày giới hạn.
