# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho phép đặt phòng từ hôm nay đến tối đa 14 ngày kể từ hôm nay (tính cả ngày thứ 14); kiểm tra và từ chối tại máy chủ; hiển thị lời báo ghi rõ ngày xa nhất còn đặt được khi vượt giới hạn.
- Không làm: hạn mức theo người; duyệt ngoại lệ; màn quản trị đổi số ngày.

## Hành vi
Khoảng ngày hợp lệ để đặt phòng là từ hôm nay đến hết ngày thứ 14 kể từ hôm nay (tính theo ngày lịch tại múi giờ của hệ thống, bao gồm cả hôm nay và ngày thứ 14).

Khi người dùng đặt phòng với ngày vượt quá ngày thứ 14 hoặc ngày đã qua, máy chủ phải từ chối yêu cầu (không chỉ chặn trên màn hình) và giao diện hiển thị thông báo lỗi tương ứng:
- Nếu chọn ngày quá xa (từ ngày thứ 15 trở đi): từ chối và ghi rõ ngày xa nhất còn đặt được.
- Nếu chọn ngày đã qua: từ chối và thông báo không thể đặt ngày trong quá khứ (nêu rõ khoảng hợp lệ từ hôm nay đến ngày xa nhất còn đặt được).

Các lịch đã đặt từ trước được giữ nguyên, kể cả khi ngày đặt xa hơn 14 ngày.

## Trường hợp biên
- Ngày đầu và ngày cuối của khoảng cho phép: hôm nay đặt được; ngày thứ 14 kể từ hôm nay **được tính** (đặt được). Ngày đã qua và từ ngày thứ 15 trở đi không đặt được.
- Sửa lịch đã đặt:
  - Đổi giờ (ngày không đổi): không kiểm tra giới hạn 14 ngày, giúp các lịch đã đặt từ trước vượt quá 14 ngày vẫn giữ nguyên được trạng thái hợp lệ khi điều chỉnh giờ.
  - Đổi ngày: máy chủ bắt buộc kiểm tra giới hạn từ hôm nay đến ngày thứ 14 như đặt mới để tránh lách giới hạn.
- Nơi kiểm tra: giới hạn được kiểm tra bắt buộc ở máy chủ (API/backend), đồng thời hiển thị chặn và báo lỗi sớm ở màn hình Đặt phòng (và màn hình sửa lịch).
- Múi giờ tính ngày: "hôm nay" và "ngày thứ 14" tính theo ngày lịch tại múi giờ chuẩn của hệ thống (không tính theo 14 × 24 giờ và không phụ thuộc múi giờ thiết bị của người dùng).

## Tiêu chí nghiệm thu
1. Đặt phòng cho ngày hôm nay thành công.
2. Đặt phòng cho ngày trong khoảng từ ngày thứ 1 đến đúng ngày thứ 14 kể từ hôm nay thành công.
3. Đặt phòng cho ngày thứ 15 trở đi bị từ chối ở cả màn hình và máy chủ; lời báo ghi rõ ngày xa nhất còn đặt được.
4. Đặt phòng cho ngày đã qua bị từ chối ở cả màn hình và máy chủ kèm thông báo lỗi rõ ràng.
5. Gửi yêu cầu đặt phòng hoặc đổi ngày sang ngoài khoảng cho phép trực tiếp lên máy chủ (bỏ qua giao diện) vẫn bị máy chủ từ chối.
6. Lịch đã đặt từ trước có ngày xa hơn 14 ngày vẫn được giữ nguyên (không bị hủy); khi chỉ đổi giờ trên cùng ngày đó vẫn hợp lệ.
7. Không có màn hình quản trị để cấu hình số ngày giới hạn.
