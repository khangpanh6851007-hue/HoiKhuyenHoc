# Hội Khuyến Học Việt Nam – MEGA ULTRA 7.0

Website tĩnh tiếng Việt được xây dựng bằng HTML, Tailwind CSS CDN, Font Awesome và JavaScript thuần.

## Tính năng

- Giao diện responsive cho điện thoại, máy tính bảng và máy tính.
- Khu vực giới thiệu, tin tức, học bổng, mô hình học tập và liên hệ.
- 10 bài viết chuyên đề dự kiến từ ngày 24/11/2026 đến 31/12/2026.
- Tìm kiếm, lọc chủ đề và sắp xếp bài viết.
- Lưu bài viết yêu thích cục bộ trên trình duyệt (`localStorage`).
- Chế độ sáng/tối, điều chỉnh cỡ chữ, thanh tiến trình đọc và nút lên đầu trang.
- Chia sẻ bài viết bằng Web Share API (nếu trình duyệt hỗ trợ).
- In trang / lưu thành PDF qua chức năng in của trình duyệt.
- Câu hỏi thường gặp và biểu mẫu giao diện.

## Cấu trúc dự án

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Chạy thử trên máy

Có thể mở trực tiếp `index.html` bằng trình duyệt. Để có trải nghiệm ổn định hơn, chạy một máy chủ tĩnh cục bộ, ví dụ:

```bash
python -m http.server 8000
```

Sau đó mở `http://localhost:8000`.

## Triển khai GitHub Pages

1. Tạo repository trên GitHub.
2. Đưa `index.html`, `README.md` và thư mục `.github/workflows/` lên nhánh `main`.
3. Vào **Settings → Pages**.
4. Trong **Build and deployment**, chọn **Source: GitHub Actions**.
5. Push commit lên nhánh `main`. Workflow `deploy.yml` sẽ tự động build và deploy GitHub Pages.
6. Xem tiến trình tại tab **Actions**. Khi workflow thành công, URL website sẽ xuất hiện trong **Settings → Pages**.

### Lệnh Git mẫu

```bash
git init
git add .
git commit -m "Deploy Hội Khuyến Học MEGA ULTRA 7.0"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

Thay `USERNAME` và `REPOSITORY` bằng thông tin repository thật của bạn.

## Lưu ý quan trọng

- Nội dung bài viết trong lịch cuối năm 2026 là nội dung biên tập minh họa, cần được kiểm duyệt và cập nhật dữ kiện trước khi công bố.
- Các con số, hotline, email, thông tin tổ chức và nội dung giới thiệu có trong giao diện cần được chủ sở hữu website xác minh.
- Tra cứu học bổng, đăng ký học bổng và biểu mẫu liên hệ hiện là giao diện demo; chưa kết nối máy chủ, cơ sở dữ liệu, xác thực người dùng hoặc dịch vụ gửi email.
- Không nhập CCCD, dữ liệu học sinh hoặc thông tin cá nhân nhạy cảm vào bản demo.
- Tailwind CSS, Font Awesome, Google Fonts và ảnh minh họa được tải từ CDN/dịch vụ bên ngoài; cần có kết nối Internet để hiển thị đầy đủ.
- GitHub Pages chỉ lưu trữ website tĩnh. Muốn dùng đăng nhập, quản trị, lưu hồ sơ hoặc tra cứu dữ liệu thật cần bổ sung backend/API và các biện pháp bảo mật phù hợp.

## Công nghệ

- HTML5
- Tailwind CSS CDN
- Font Awesome
- JavaScript (vanilla)
- GitHub Actions
- GitHub Pages

## Giấy phép

Chỉ định giấy phép phù hợp trước khi phân phối hoặc tái sử dụng nội dung, hình ảnh và thương hiệu trong dự án.
