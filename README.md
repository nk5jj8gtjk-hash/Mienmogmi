# Miền Mộng Mị — v1.0

Website tĩnh responsive, gồm giao diện tím vũ trụ, thanh danh mục, hiệu ứng rơi và sao băng, menu tùy chỉnh, kho Char, tìm kiếm, lọc và trang quản trị demo.

## Triển khai
Phiên bản này gộp HTML, CSS, JavaScript và SVG vào index.html, không cần build.
Với website phù hợp điều khoản GitHub Pages, vào Settings > Pages > Deploy from a branch > main > / (root) > Save.
Nếu dùng cho mục đích thương mại không phù hợp điều khoản Pages, kết nối repository với dịch vụ hosting phù hợp, thư mục publish là root.
Không lưu mật khẩu hoặc khóa bí mật trong repository.

## Chế độ demo
Khi chưa kết nối Firebase, Admin và dữ liệu Char chỉ lưu trong localStorage trên trình duyệt. Không có xác thực Admin thật và không đồng bộ giữa các thiết bị. Đây là bản xem thử, chưa sẵn sàng bàn giao quản trị trực tuyến.

## Cấu hình Admin trực tuyến
1. Tạo dự án Firebase và Web App. Bật Email/Password trong Authentication và tạo tài khoản quản trị bằng mật khẩu mạnh.
2. Tạo Firestore Database ở chế độ production; kiểm tra và publish nội dung firestore.rules.
3. Tạo collection admins, document ID đúng UID tài khoản quản trị. Quyền dựa vào sự tồn tại của document; xóa document để thu hồi quyền. Không cho ứng dụng tự cấp quyền.
4. Trong index.html, thay window.MMM_FIREBASE=null; bằng cấu hình Web App Firebase. Không sử dụng service account hoặc private key.
5. Thêm domain hosting vào Authorized domains nếu cần.
6. Kiểm thử xác thực, quyền ghi và đồng bộ giữa thiết bị trước khi bàn giao. Kho trực tuyến ban đầu trống; dữ liệu mẫu local không tự đồng bộ.
7. Theo dõi hạn mức Firebase và không bật dịch vụ trả phí nếu chưa có sự đồng ý.

Nội dung giới thiệu, Char mẫu và hình minh họa là bản mẫu; chưa có lượt xem, thả tim hoặc upload ảnh trực tiếp.
