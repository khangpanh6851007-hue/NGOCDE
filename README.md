# THIÊN GIỚI VĨNH HẰNG — GOLD ULTRA 5.0

Giao diện web tiếng Việt theo phong cách hoàng gia – thiên giới, triển khai dưới dạng website tĩnh.

## Chức năng chính

- **Trung tâm điều hành:** truy cập nhanh các phân hệ.
- **GOLD ULTRA 5.0:** hiệu ứng ánh vàng chuyển động và giao diện kính mờ.
- **Kho báu vật phẩm:** tìm kiếm vật phẩm trong túi đồ.
- **Cấp bậc Thiên Tôn:** hệ thống điểm và các mốc danh hiệu.
- **Nhật ký an ninh:** xem và lọc nhật ký theo nội dung.
- **Quản lý KEY:** giao diện kiểm tra và quản lý quyền truy cập phía trình duyệt.

## Chạy trên máy

1. Đặt `index.html` ở thư mục gốc của repository.
2. Mở `index.html` bằng trình duyệt hiện đại.

## Triển khai GitHub Pages

1. Tạo repository GitHub và đưa `index.html`, `README.md` cùng thư mục `.github/workflows/` lên nhánh `main`.
2. Vào **Settings → Pages**.
3. Ở **Build and deployment**, chọn **GitHub Actions**.
4. Push lên nhánh `main` hoặc chạy workflow **Deploy to GitHub Pages** trong tab **Actions**.

Workflow tại `.github/workflows/deploy.yml` sẽ tự động xuất bản nội dung repository lên GitHub Pages.

## Lưu ý bảo mật

Đây là website tĩnh. Dữ liệu lưu trong trình duyệt (ví dụ `localStorage`) và kiểm tra KEY ở phía client không phải cơ chế xác thực an toàn. Không đặt mật khẩu, API key, token, hoặc dữ liệu bí mật trong mã nguồn công khai. Muốn xác thực thực sự cần backend và kiểm tra quyền ở phía máy chủ.

## Năm phát hành

2026
