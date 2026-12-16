SMS Desk — PWA starter
=======================

Đây là bản soạn SMS an toàn, không phải công cụ spam:
- Mỗi lần chỉ soạn cho một số.
- Yêu cầu xác nhận người nhận đã đồng ý.
- Mở ứng dụng Tin nhắn để người dùng tự kiểm tra và bấm Gửi.
- Không tự động gửi, không gửi vô hạn, không tải danh bạ lên máy chủ.
- Lịch sử thao tác lưu cục bộ trong trình duyệt.

Cách chạy / cài trên iPhone:
1. Giải nén thư mục.
2. Đưa các file lên một hosting có HTTPS (ví dụ GitHub Pages hoặc hosting riêng).
3. Mở URL bằng Safari trên iPhone.
4. Chọn Chia sẻ > Thêm vào Màn hình chính.

Lưu ý:
- PWA và service worker cần HTTPS (localhost cũng được khi thử trên máy tính).
- Hành vi điền sẵn nội dung qua liên kết sms: có thể khác nhau theo phiên bản iOS.
- Không có chức năng gửi SMS nền. Để gửi SMS tự động hợp pháp cần nhà cung cấp SMS, xác thực thương hiệu/người gửi, sự đồng ý của người nhận và cơ chế hủy đăng ký phù hợp.
