# Cung Trời Hóa Lạc

Website tĩnh triển khai trên GitHub Pages.

## Nội dung website

- Khu vực **🛡️ BẢO VỆ DANH DỰ CUNG TRỜI HÓA LẠC** được khóa bằng KEY `Khangpanh68`.
- Khu vực **👑 THÔNG TIN MỚI • NGỌC HOÀNG ĐẠI ĐẾ** được khóa bằng KEY `Khangpanh68`.
- Mỗi khu vực có nút khóa lại riêng.
- Biểu mẫu phản ánh có các lựa chọn mức xử lý biểu trưng:
  - 🚫 Bị đày xuống Trần Gian — mức nhắc nhở / cảnh báo biểu trưng.
  - 🚫 Bị đày xuống Âm Phủ — mức cảnh cáo nghiêm khắc biểu trưng.
  - 🚫 Bị đày xuống Cõi U Minh — mức xử lý cao nhất mang tính biểu trưng.
  - 🚫 Bị Đày Xuống Hóa Thành Cây, Cối — mức xử lý biểu trưng.
  - 🚫 Bị Đày Xuống Hóa Thành Súc Vật — mức xử lý biểu trưng.

## Cấu trúc repository

Đặt file HTML website mới nhất ở thư mục gốc và đổi tên thành `index.html`.

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Triển khai GitHub Pages

1. Tải file HTML website mới nhất từ cuộc trò chuyện.
2. Đổi tên file đó thành `index.html` và đặt ở thư mục gốc repository.
3. Thêm `README.md` và workflow tại `.github/workflows/deploy.yml`.
4. Push các thay đổi lên nhánh `main`.
5. Vào **Settings → Pages** của repository.
6. Chọn **GitHub Actions** trong phần **Build and deployment**.
7. Workflow tự chạy khi có push lên `main`; cũng có thể chạy thủ công ở tab **Actions**.

## Lưu ý

Gói tải xuống này chỉ gồm `README.md` và `.github/workflows/deploy.yml`, không kèm `index.html`.

KEY hiện được kiểm tra ở phía trình duyệt bằng JavaScript và trạng thái mở khóa được lưu trong `localStorage`. Đây là khóa giao diện, không phải xác thực an toàn phía máy chủ. Các mức xử lý nêu trên là nội dung biểu trưng trong website, không phải hình phạt có hiệu lực ngoài đời thực.
