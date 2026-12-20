# VND Capital – Website

Website tĩnh của Công ty TNHH VND Capital (MSDN 0202358493), chạy trên GitHub Pages, tên miền `vndc.622.vn` (file `CNAME`).

## Sửa nội dung
Mọi trang được sinh ra từ `tools/`:
- `tools/data.js`: danh sách lĩnh vực, dịch vụ, quy trình, hình minh họa.
- `tools/build.js`: thông tin công ty, đầu trang, chân trang, dữ liệu cho Google.
- `tools/style.css`: màu sắc, bố cục.

Sau khi sửa: `node tools/build.js .` rồi commit.

Kho không chứa mật khẩu hay khóa bí mật nào. Web không có biểu mẫu và không chạy JavaScript.
