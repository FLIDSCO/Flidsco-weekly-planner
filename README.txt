# ISALCO WEEK PLAN — bản kết nối Supabase

## 1. Cấu hình Supabase
Mở `index.html`, tìm hai dòng:
- `const SUPABASE_URL = 'PASTE_PROJECT_URL_HERE';`
- `const SUPABASE_PUBLISHABLE_KEY = 'PASTE_PUBLISHABLE_KEY_HERE';`

Thay bằng Project URL và Publishable Key lấy trong Supabase. Không đặt Secret Key hoặc Service Role Key trong file HTML.

## 2. Tạo người dùng
Trong Supabase Dashboard → Authentication → Users → Add user → Create new user.
Tạo tài khoản cho nhân viên. Trigger đã tạo ở SQL ban đầu sẽ tự tạo `profiles` với role `viewer`.
Tài khoản Admin đầu tiên đã được nâng role `admin`.

## 3. Bảo mật
- Chỉ người đã đăng nhập mới xem được lịch.
- Chỉ `profiles.role = 'admin'` mới được thêm/sửa/xóa.
- Giữ RLS bật trên `profiles` và `work_events`.
- Không bật public sign-up nếu chỉ Admin được tạo tài khoản. Có thể tắt signups tại Authentication → Settings/Providers.
- Khi cấp quyền Admin cho tài khoản khác, chỉ thực hiện qua SQL Editor bởi chủ dự án.

## 4. Chạy thử
Có thể mở `index.html` bằng trình duyệt để thử. Nếu trình duyệt chặn ES modules khi mở file trực tiếp, chạy bằng local web server (ví dụ VS Code Live Server) hoặc deploy lên Cloudflare Pages.

## 5. Deploy Cloudflare Pages
1. Tạo GitHub repository riêng cho website.
2. Upload `index.html` vào thư mục gốc.
3. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git.
4. Chọn repository. Framework preset: None; Build command để trống; Build output directory: `/` hoặc `.` theo giao diện.
5. Deploy.

Lưu ý: GitHub repository có thể public vì đây là mã giao diện; không commit Secret Key, mật khẩu hoặc dữ liệu lịch nhạy cảm.

## 6. Database compatibility patch
Before connecting the website, open Supabase → SQL Editor → New query, paste and run `supabase_patch.sql`. This adds the `updated_at` field expected by the website.
