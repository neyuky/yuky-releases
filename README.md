# yuky cho Android

Quản gia cho nhóm Messenger, chạy trên điện thoại của người vận hành. Thành viên nhóm có thể gọi `yuky` hoặc `/ai` khi bot được bật và họ được cấp quyền. Chỉ người vận hành cần cài APK.

[Trang giới thiệu](https://neyukydey.cv/projects/yuky/) · [Tải APK và xem SHA-256](https://github.com/neyuky/yuky-releases/releases/latest)

## Trước khi cài

- Android 8.0 trở lên, hệ điều hành hỗ trợ ARM64 (`arm64-v8a`). Bản thử nghiệm tự cấu hình có mã gói `com.neyuky.bot.community`.
- Mỗi người tự quản lý tài khoản, khóa AI, quyền truy cập, chi phí và hạn mức. Bản cài không dùng chung tài khoản của Neyuky.
- Tài khoản vận hành bản cá nhân từng nhận cảnh báo và đang tạm nghỉ. Kết nối Messenger không chính thức có thể ngừng hoạt động hoặc khiến tài khoản bị hạn chế. Chỉ dùng khi được phép và nhóm đồng ý.
- Dùng bản phát hành tại đây. Nếu thiết bị báo ứng dụng không an toàn, dừng cài đặt và kiểm tra nguồn. Không cần tắt Play Protect.

## Thiết lập lần đầu

1. Trong **Releases**, chọn bản muốn cài và tải tệp APK ở phần **Assets**. Có thể đối chiếu mã SHA-256 với `SHA256SUMS.txt`. Mở APK trên thiết bị phù hợp.
2. Mở **Người dùng → Owner (chủ bot) → Sửa ID**. Nhập ID của chính bạn, chọn **Lưu Owner ID** và kiểm tra quyền quản trị.
3. Vào **Cài đặt → Khóa AI, máy chủ, model**. Chọn dịch vụ và nhập khóa của bạn. Kiểm tra địa chỉ máy chủ trước khi lưu.
4. Trong **Cài đặt → Bảng thử nghiệm**, thử `yuky hello` với nội dung mẫu. Lệnh AI có thể gọi dịch vụ bên ngoài và tính vào hạn mức. Không cần gửi thử vào nhóm thật.
5. Xem **Hướng dẫn** trong app để lựa chọn kết nối và quyền phù hợp. Kiểm tra tính năng tự tải video trước khi bật bot. Tắt những tính năng bạn không dùng và chỉ kết nối tài khoản do bạn quản lý.

## Dữ liệu và quyền

- Không gửi cookie, khóa API, dữ liệu nhóm hoặc ảnh có thông tin riêng vào Issues. Dữ liệu đăng nhập có thể cho phép truy cập tài khoản. Giữ khóa và thiết bị của bạn an toàn.
- Chat, ảnh hoặc nội dung cần xử lý có thể được chuyển đến máy chủ AI, tra cứu hoặc giọng nói mà bạn cấu hình. Tránh thử bằng dữ liệu nhạy cảm. Nhật ký và trí nhớ có thể được lưu trên máy.
- Tùy tính năng, app có thể yêu cầu quyền thông báo, đọc thông báo, trợ năng hoặc quản trị thiết bị. Quyền đọc thông báo và trợ năng có phạm vi rộng. Chỉ bật khi đã hiểu rõ và có nhu cầu.
- Để dừng, tắt bot trong app, thu hồi quyền đã cấp và ngắt phiên tài khoản. Nếu đã cấp quyền quản trị thiết bị, tắt quyền này trong cài đặt Android trước khi gỡ ứng dụng.

## Cập nhật

Tải APK mới từ cùng repo này để giữ đúng chữ ký. Chữ ký SHA-256 của chứng chỉ phát hành là `6D:AB:3B:3E:73:C3:CD:6D:66:B8:52:AC:CB:47:E3:C0:EF:5E:29:63:6D:E6:9A:B2:E7:F6:60:87:B6:AD:EA:A1`.

Repo này cung cấp bản cài và hướng dẫn. Mã nguồn ứng dụng được quản lý riêng.
