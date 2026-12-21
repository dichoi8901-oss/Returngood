# Parts Flow — Quản lý & chỉnh sửa Excel trên web

Ứng dụng web **giao diện sáng, dễ nhìn**, mở trực tiếp bằng trình duyệt (**không cần cài Node.js hay build**).

## Cách sử dụng ngay (Offline / Lưu tại máy)
1. Mở file `index.html` bằng Chrome hoặc Edge.
2. Nhấn **Mở ngay trên trình duyệt (Lưu tại máy)**.
3. Kéo thả file `.xlsx` / `.xls` vào khung bên trái, hoặc bấm **Tạo file mẫu linh kiện (thử ngay)** để dùng thử ngay lập tức.
4. Chỉnh sửa trực tiếp trên bảng:
   - Cột **Trạng thái (K)** có gợi ý nhanh nhưng vẫn nhập tự do được.
   - Cột **Ghi chú (L)** và checkbox **Xác nhận** lưu tự động sau 0.4 giây.
   - Admin có thể bật **Sửa tất cả cột** để sửa mọi ô, thêm dòng hoặc xóa dòng trực tiếp trên web.
   - Có tìm kiếm nhanh, lọc theo trạng thái, điền hàng loạt, chế độ **Thoáng / Gọn** và **Toàn màn hình**.
5. Nhấn **Xuất Excel (.xlsx)** để tải về file đã cập nhật (giữ nguyên định dạng gốc nhờ ExcelJS).

## Kết nối Supabase (Online đa người dùng)
1. Mở Supabase Dashboard → **SQL Editor**, chạy toàn bộ nội dung file `supabase/schema.sql`.
   - Tài khoản đầu tiên đăng ký sẽ tự động có quyền **Admin**.
2. Trong `index.html`, nhấn **⚙ Cấu hình Supabase**, nhập:
   - **Project URL** (`https://<project-ref>.supabase.co`)
   - **Anon Public Key** (lấy tại **Project Settings → API**)
3. Nhấn **Kiểm tra** rồi **Lưu cấu hình** để đăng nhập và đồng bộ dữ liệu, phân quyền Admin / Nhân viên và nhận thông báo thời gian thực.

> **Lưu ý:** Trong đoạn code cũ bạn dán có `SUPABASE_URL` trỏ tới `tfomjsyhvezmwzvotxiu.supabase.co` nhưng `SUPABASE_KEY` lại mang mã project `jhtgqbwgpbfgrlczzjnf` — hai giá trị này không cùng một project. Hãy lấy đúng cặp URL và Anon Key từ cùng một project trong Supabase Dashboard.
