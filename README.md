# CUNG TRỜI HÓA LẠC — ULTRA V120 THIÊN GIỚI

Website tĩnh chạy trực tiếp trên trình duyệt, giao diện tiếng Việt, thiết kế responsive cho điện thoại và máy tính.

## Nội dung

- `index.html` — trang web chính.
- `.github/workflows/deploy.yml` — GitHub Actions tự động triển khai lên GitHub Pages.

## Chạy thử

Mở `index.html` bằng trình duyệt hoặc dùng máy chủ tĩnh tại thư mục gốc dự án.

Một số nội dung 3D tải Three.js từ jsDelivr nên cần kết nối Internet khi sử dụng tính năng đó.

## Đưa dự án lên GitHub

1. Tạo repository GitHub.
2. Đưa `index.html`, `README.md` và thư mục `.github/workflows/` lên nhánh `main`.
3. Vào **Settings → Pages**.
4. Trong **Build and deployment**, chọn **GitHub Actions**.
5. Push commit lên `main` (hoặc chạy workflow thủ công trong tab **Actions**).

Sau khi workflow chạy thành công, địa chỉ GitHub Pages sẽ xuất hiện trong **Settings → Pages**.

## Lưu ý kỹ thuật

- Đây là website tĩnh; workflow triển khai trực tiếp nội dung repository, không cần Node.js hay bước build.
- Dữ liệu ứng dụng được lưu cục bộ trong trình duyệt bằng `localStorage`; không tự đồng bộ giữa các thiết bị.
- README và workflow không tạo backend, cơ sở dữ liệu, xác thực máy chủ hoặc dịch vụ chat trực tuyến.
- Không đưa mật khẩu, token, khóa bí mật hoặc dữ liệu cá nhân vào repository công khai.

## Phiên bản tài liệu

GitHub deployment files — 2026.
