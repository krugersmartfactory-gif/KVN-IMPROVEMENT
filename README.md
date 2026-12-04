# KVN Improvement — Employee Form on GitHub Pages

## Phạm vi giai đoạn 1
Chỉ chuyển **form nhân viên** sang GitHub Pages. Giao diện Manager và các luồng quản lý/phê duyệt vẫn giữ trên Apps Script hiện tại.

## Backend Apps Script
https://script.google.com/a/macros/krugersf.com/s/AKfycbxJ-EXnT0_nLz2rP7jVj2JivzYJ2uapBvPQBOehos1Q5_U6CsWZcjMTAwaAFOKXtkPiIg/exec

`Code.gs` giữ nguyên các nghiệp vụ sẵn có và bổ sung API:
- Đọc danh mục từ `DANH_MUC`
- Đọc danh sách nhân viên từ `MANV`
- Tra cứu nhân viên
- Nhận phiếu qua `doPost` và gọi lại hàm `submitProposal` gốc

Các nghiệp vụ lưu vào `DE_XUAT`, upload Drive, email queue và các hàm Manager/email xử lý vẫn được giữ nguyên trong mã nguồn.

## Triển khai
1. Sao lưu toàn bộ Apps Script project hiện tại trước khi thay đổi.
2. Thay nội dung `Code.gs` trong Apps Script bằng file `Code.gs` trong gói này.
3. Giữ nguyên các file HTML hiện có trong Apps Script, đặc biệt `Manager`; chưa cần xóa file `Index`.
4. Save → Deploy → Manage deployments → Edit Web App → chọn **New version** → Deploy. Giữ nguyên quyền truy cập đang áp dụng cho nhân viên công ty và không thay URL `/exec`.
5. Upload `index.html` và `404.html` lên thư mục gốc của repository GitHub Pages (nhánh `main`).
6. Settings → Pages → Deploy from a branch → `main` → `/(root)`.
7. Kiểm thử bằng dữ liệu thử trước khi thông báo cho nhân viên.

## Ghi chú truy cập
Apps Script vẫn áp dụng quyền truy cập của Web App. Nhân viên có thể cần đăng nhập tài khoản Google công ty. Giao diện form sẽ được tải từ GitHub Pages nên banner “This application was created by a Google Apps Script user” không nằm trên trang form nữa.

## Checklist kiểm thử
- Danh sách nhân viên tải đúng (ví dụ số lượng hiện tại).
- Tìm theo mã hoặc tên, chọn nhân viên và tự điền thông tin.
- Danh mục tải từ `DANH_MUC`.
- Bắt buộc nhập các trường giống form hiện tại.
- Kiểm tra upload tối đa 5 ảnh, mỗi ảnh tối đa 4 MB.
- Gửi thử và kiểm tra dữ liệu trong `DE_XUAT`.
- Kiểm tra file ảnh trong Google Drive.
- Kiểm tra email trong `MAIL_QUEUE` và trigger gửi mail.
- Mở lại Manager bằng URL Apps Script cũ.

## Cơ chế kết nối
GET dùng JSONP; POST dùng form gửi vào iframe ẩn và nhận kết quả bằng `postMessage` để tránh CORS preflight khi trang nằm trên GitHub Pages.
