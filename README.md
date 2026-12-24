# CỔNG THIÊN GIỚI SỐ — V2000 STEEL FORTRESS

Website tĩnh **Cổng Thiên Giới Số** với giao diện GOLDEN DIVINE ULTRA và phân hệ Kết Giới Thiên Giới — STEEL FORTRESS V2000.

## Nội dung

- `index.html` — trang web chính.
- `.github/workflows/deploy.yml` — GitHub Actions workflow triển khai GitHub Pages.

## Triển khai GitHub Pages

1. Đưa `index.html`, `README.md` và thư mục `.github/workflows/` vào thư mục gốc của repository.
2. Đảm bảo workflow nằm đúng tại `.github/workflows/deploy.yml`.
3. Trong GitHub, mở **Settings → Pages**.
4. Ở mục **Build and deployment**, chọn **GitHub Actions** làm nguồn triển khai.
5. Commit và push lên nhánh `main`.
6. Mở tab **Actions** để theo dõi workflow `Deploy GitHub Pages`.

## Cập nhật website

Mỗi lần push thay đổi lên nhánh `main`, workflow sẽ tự động đóng gói và triển khai nội dung repository lên GitHub Pages.

## Lưu ý bảo mật

Kết giới, KEY và các tiện ích lưu Local Storage trong bản HTML là chức năng phía trình duyệt. Chúng không thay thế xác thực phía máy chủ, tường lửa hoặc cơ chế bảo mật backend. Không đưa mật khẩu hay khóa bí mật vào repository công khai.
