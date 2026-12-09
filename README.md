# Miền Mộng Mị — v1.1

Website tĩnh responsive, giao diện tím vũ trụ, thanh danh mục Mộng Giao, hiệu ứng rơi và sao băng, kho Char, tìm kiếm, lọc và quản trị trực tuyến.

## Quản trị
Vào cuối website, chọn Quản trị và đăng nhập bằng tài khoản quản trị Supabase hiện có của chủ web. Phiên đăng nhập lưu trong bộ nhớ, không lưu mật khẩu vào mã nguồn hay trình duyệt. Tải lại trang cần đăng nhập lại.

## Cơ sở dữ liệu
Dùng chung dự án Supabase với Thánh Vực Tử Nguyệt, nhưng bảng riêng `public.mmm_characters` và `public.mmm_admin_users`. Khách chỉ đọc Char; người có quyền trong bảng admin mới được thêm, sửa, xóa. Chủ web hiện có đã được cấp quyền. Không dùng bảng Char hay bảng phân quyền của website cũ cho các thao tác quản trị Miền Mộng Mị. Không tự động nhập Char demo hoặc dữ liệu cũ trên trình duyệt.

Cấp quyền cho khách khi bàn giao: tạo tài khoản Auth riêng và thêm UID vào `mmm_admin_users`, không thêm vào `admin_users` của website cũ. Không chia sẻ mật khẩu chủ web. Chỉ sử dụng public publishable key trong frontend. `firestore.rules` là tài liệu cấu hình cũ, không còn được sử dụng.

## Triển khai
GitHub Pages: main, root. Dùng hosting phù hợp nếu hoạt động thương mại không phù hợp điều khoản Pages. Không cần build.

## Kiểm thử
Đã kiểm tra RLS bằng giao dịch rollback: anon đọc được; tài khoản không có quyền không ghi được; admin được thêm, sửa, xóa. Cần chủ web kiểm tra đăng nhập thật và thao tác trên trình duyệt sau khi triển khai.
