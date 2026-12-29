# Cung Trời Hóa Lạc

Website tĩnh triển khai bằng GitHub Pages.

## Nội dung cập nhật

- Khu vực **🛡️ BẢO VỆ DANH DỰ CUNG TRỜI HÓA LẠC** có màn hình khóa/mở khóa bằng KEY `Khangpanh68`.
- Khu vực **👑 THÔNG TIN MỚI • NGỌC HOÀNG ĐẠI ĐẾ** có màn hình khóa/mở khóa bằng KEY `Khangpanh68`.
- Mỗi khu vực có nút khóa lại riêng.
- Trạng thái mở khóa được lưu trong `localStorage` của trình duyệt đang sử dụng.

> Lưu ý bảo mật: KEY được kiểm tra ở phía trình duyệt trong JavaScript. Đây chỉ là lớp khóa giao diện, không phải xác thực an toàn phía máy chủ. Không dùng để bảo vệ dữ liệu bí mật.

## Cấu trúc repository

Đặt website HTML mới nhất tại thư mục gốc repository và đổi tên thành `index.html`.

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
2. Đổi tên file thành `index.html` và đặt ở thư mục gốc repository.
3. Thêm `README.md` và workflow tại `.github/workflows/deploy.yml`.
4. Đẩy các thay đổi lên nhánh `main`.
5. Mở **Settings → Pages** trong repository.
6. Ở mục **Build and deployment**, chọn **GitHub Actions**.
7. Workflow sẽ tự chạy khi có push lên `main`. Có thể chạy thủ công tại tab **Actions**.

## Ghi chú

Gói tải xuống README và workflow này chỉ chứa hai tệp cấu hình/tài liệu. Hãy thêm `index.html` website riêng vào repository để trang có nội dung hiển thị.
