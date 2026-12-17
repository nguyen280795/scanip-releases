# Scan IP

Ứng dụng Android hỗ trợ quét mạng LAN, quản lý camera và kiểm tra hệ thống mạng tại công trình — dành cho kỹ thuật viên camera, mạng và người dùng cần kiểm tra nhanh các thiết bị trong nhà hoặc cửa hàng.

> Repo này là nơi phát hành file APK chính thức của Scan IP. Tải bản mới nhất tại mục **[Releases](https://github.com/nguyen280795/scanip-releases/releases/latest)**.

## Tính năng chính

### Quét và kiểm tra mạng LAN

- Quét thiết bị trong mạng nội bộ, xem địa chỉ IP, tên thiết bị, hãng sản xuất và các thông tin kỹ thuật liên quan.
- Nhận diện các lưu ý thường gặp như trùng IP, mạng lồng nhau và router phụ.
- Quét được mạng nội bộ ngay cả khi Wi-Fi không có Internet nhưng điện thoại vẫn bật 4G/5G.
- Lọc thiết bị theo loại, sắp xếp danh sách và xuất danh sách thiết bị ra file CSV.

### Quản lý và xem camera

- Quản lý camera theo nhóm, xem ảnh xem trước và trạng thái hoạt động.
- Xem trực tiếp, chụp ảnh, bật/tắt âm thanh, chuyển SD/HD, xem toàn màn hình, cửa sổ nhỏ và điều khiển PTZ (nếu camera hỗ trợ).
- Thêm camera theo từng bước; nhập IP, tài khoản và mật khẩu để app tự dò cổng ONVIF/RTSP, hãng và dòng camera.
- Hỗ trợ các hãng phổ biến như Dahua, Hikvision, Imou, EZVIZ, KBVision và HiLook.
- Thao tác hàng loạt: đồng bộ giờ, đổi mật khẩu và khởi động lại nhiều camera cùng lúc.
- Kiểm tra ổ cứng đầu ghi trong phần quản lý camera và trong báo cáo.

### Khách hàng và báo cáo

- Lưu thông tin khách hàng theo từng mạng/công trình: tên, số điện thoại, địa chỉ và ghi chú.
- Xuất báo cáo tình trạng hệ thống dạng PDF để gửi khách, gồm tổng quan, camera, Internet, thiết bị hay mất kết nối, danh sách thiết bị và sự kiện trong kỳ.
- Đưa thông tin cửa hàng — tên, số điện thoại, địa chỉ, logo — lên báo cáo PDF.

### Công cụ mạng

- Đo tốc độ Internet, xem IP công cộng.
- Bật máy từ xa bằng Wake-on-LAN, kể cả qua Internet bằng IP công cộng/DDNS và cổng đã cấu hình.
- Các công cụ kiểm tra mạng, Wi-Fi, thiết bị và Internet, có ô tìm kiếm gõ không dấu.
- Widget và nút tắt (tile) để quét mạng, bật máy nhanh.

### Cập nhật và báo lỗi

- Từ bản 1.1, app tự kiểm tra và cài bản mới trong **Cài đặt → Cập nhật ứng dụng**, có kiểm tra mã SHA-256 của file tải về.
- Nếu app bị văng, lần mở sau app hiện thông tin lỗi kèm nút **Gửi lỗi** và tự kiểm tra cập nhật ngay.

## Tải và cài đặt

Vào mục **[Releases](https://github.com/nguyen280795/scanip-releases/releases/latest)**, chọn 1 trong 2 bản:

| Bản | File | Khi nào nên dùng |
| --- | --- | --- |
| **Scan IP** (bản chính) | `app-latest-release.apk` | Bản khuyên dùng cho hầu hết điện thoại. Cài được từ Android 7, tối ưu cho Android 16. |
| **Scan IP (MAC)** | `app-mac-release.apk` | Dùng khi cần đọc địa chỉ MAC của thiết bị mà bản chính không hiển thị được trên máy của bạn. |

Hai bản cài song song được với nhau. Chỉ nên cài thêm bản MAC khi thật sự cần xem địa chỉ MAC.

Các bước cài:

1. Tải file APK của bản muốn dùng từ mục Releases.
2. Mở file vừa tải. Nếu Android hỏi, cho phép cài ứng dụng từ trình duyệt hoặc ứng dụng quản lý file đang dùng.
3. Cài xong, mở app và cấp các quyền app yêu cầu để quét mạng và xem thông tin Wi-Fi.
4. Khi có bản mới, cập nhật ngay trong app tại **Cài đặt → Cập nhật ứng dụng**, không cần tải lại thủ công.

## Quyền ứng dụng sử dụng

- **Vị trí**: Android yêu cầu quyền này để đọc tên mạng Wi-Fi (SSID) đang kết nối. App không dùng để theo dõi vị trí của bạn.
- **Wi-Fi và mạng**: quét thiết bị trong mạng LAN, kiểm tra kết nối và đo tốc độ.
- **Thông báo, chạy nền, khởi động cùng máy**: giữ các tác vụ kiểm tra, widget và nút tắt hoạt động ổn định.
- **Cài đặt ứng dụng**: dùng cho chức năng tự cập nhật trong app.

## Lưu ý bảo mật

- Chỉ quét và đăng nhập vào mạng, camera mà bạn sở hữu hoặc được chủ sở hữu cho phép.
- Thông tin khách hàng, camera và mật khẩu được lưu trên điện thoại của bạn. Hãy đặt khóa màn hình cho máy và cân nhắc kỹ trước khi chia sẻ file PDF/CSV, vì các file này có thể chứa thông tin của khách hàng và hệ thống.
- Khi gửi báo lỗi, vui lòng che mật khẩu camera và thông tin riêng của khách hàng nếu có xuất hiện trong nội dung lỗi.
- Chỉ tải APK từ repo này để tránh file bị chỉnh sửa. Bản cập nhật trong app có kiểm tra mã SHA-256 trước khi cài.

## Báo lỗi và góp ý

- Gặp lỗi trong lúc dùng: mở lại app và bấm **Gửi lỗi** nếu app hiển thị thông tin lỗi.
- Góp ý tính năng hoặc báo lỗi khác: tạo mục mới tại **[Issues](https://github.com/nguyen280795/scanip-releases/issues)**. Khi báo lỗi, ghi rõ phiên bản app, dòng điện thoại, phiên bản Android và các bước làm phát sinh lỗi.

## Lịch sử phiên bản

Xem nội dung thay đổi của từng bản tại mục **[Releases](https://github.com/nguyen280795/scanip-releases/releases)**.

---

Phát triển bởi **ĐTDĐ Hoàng Nguyên** — Km134, Ấp Phú Tân, Xã Phú Lâm, Đồng Nai.
