# CUNG TRỜI HÓA LẠC — THIÊN GIỚI SỐ

Website tĩnh một tệp HTML, giao diện tiếng Việt theo chủ đề Thiên Giới. Dự án sử dụng `index.html` làm trang chính và có thể triển khai bằng **GitHub Pages**.

## Nội dung

- Trang chủ Cung Trời Hóa Lạc.
- Đồng hồ và lịch Song Giới: giờ Việt Nam, giờ Thiên Giới và lịch âm Việt Nam.
- Khu vực chức năng và các tiện ích được tích hợp trong `index.html`.
- Giao diện responsive cho máy tính và điện thoại.

> Một số tính năng có thể lưu dữ liệu trong bộ nhớ trình duyệt của thiết bị. Dữ liệu lưu cục bộ không tự đồng bộ giữa các thiết bị.

## Cấu trúc repository

```text
.
├── index.html
├── manifest.webmanifest   # nếu dự án đang sử dụng PWA manifest
└── .github/
    └── workflows/
        └── deploy.yml
```

## Chạy thử trên máy

Mở `index.html` bằng trình duyệt. Để kiểm tra đầy đủ các tính năng PWA hoặc tài nguyên tương đối, nên chạy qua máy chủ web cục bộ hoặc GitHub Pages.

## Triển khai GitHub Pages

1. Tạo repository trên GitHub.
2. Đưa `index.html` vào thư mục gốc repository. Thêm các tài nguyên đi kèm mà trang đang tham chiếu, ví dụ `manifest.webmanifest` và biểu tượng PWA nếu có.
3. Đưa workflow `deploy.yml` vào đúng đường dẫn `.github/workflows/deploy.yml`.
4. Mở **Settings → Pages** của repository.
5. Trong **Build and deployment**, chọn **GitHub Actions**.
6. Đẩy mã nguồn lên nhánh `main`. Workflow sẽ tự động xuất bản trang khi có push lên `main`.
7. Xem địa chỉ website trong **Settings → Pages** sau khi workflow hoàn tất.

## Cập nhật website

Chỉnh sửa `index.html`, commit và push lên nhánh `main`. GitHub Actions sẽ chạy lại quy trình triển khai.

## Ghi chú

- Workflow triển khai website tĩnh, không chạy bước build và không cần Node.js.
- Nếu repository dùng nhánh mặc định khác `main`, hãy sửa điều kiện `on.push.branches` trong workflow.
- Không đưa mật khẩu, khóa truy cập hoặc thông tin bí mật vào mã nguồn công khai.
