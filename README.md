# Hội Khuyến Học Việt Nam — Version 11

Website tĩnh triển khai bằng GitHub Pages.

## Nội dung
- `index.html`: website chính, giữ giao diện và các chức năng hiện có.
- 110 bài viết, với thời gian chuyên đề từ **30/12/2026 đến hết 31/12/2027**.
- `README.md`: hướng dẫn dự án.
- `.github/workflows/deploy.yml`: tự động triển khai GitHub Pages.

## Triển khai
1. Tạo repository trên GitHub.
2. Tải toàn bộ nội dung gói này lên thư mục gốc repository.
3. Vào **Settings → Pages**.
4. Ở **Build and deployment**, chọn **GitHub Actions**.
5. Đẩy commit lên nhánh `main` hoặc chạy workflow thủ công trong tab **Actions**.
6. Mở URL GitHub Pages được hiển thị trong workflow sau khi triển khai thành công.

## Lưu ý
Một số chức năng quản trị và dữ liệu trên website hoạt động cục bộ bằng trình duyệt (`localStorage`). Đây không phải hệ thống đăng nhập an toàn hoặc cơ sở dữ liệu dùng chung. Muốn có đăng nhập thật, phân quyền nhiều người dùng, tải tệp lên máy chủ hoặc đồng bộ dữ liệu cần tích hợp backend và cơ chế bảo mật phù hợp.
