# CUNG TRỜI HÓA LẠC — ULTRA V20 AI MEGA

Website một tệp HTML, tích hợp các hệ thống V17–V20 trên nền tảng ULTRA V16.

## Thành phần

- **V17 — THIÊN ĐÌNH CONTROL CENTER:** Trung tâm quản trị tài khoản cục bộ, cấp bậc và nhật ký hoạt động.
- **V18 — SONG GIỚI PRO:** Lịch, sự kiện, nhắc nhở, ghi chú và khu vực cấu hình đồng bộ.
- **V19 — THIÊN GIỚI SECURITY:** Công cụ kiểm tra phiên, xem nhật ký, phân quyền phía trình duyệt và sao lưu/khôi phục.
- **V20 — THIÊN ĐÌNH AI MEGA:** Trợ lý hướng dẫn ngoại tuyến, tìm kiếm chức năng và bảng thông báo.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

Đặt tệp `index.html` ULTRA V20 cùng cấp với `README.md`. GitHub Actions workflow nằm tại `.github/workflows/deploy.yml`.

## Triển khai GitHub Pages

1. Tạo một repository trên GitHub.
2. Tải `index.html`, `README.md` và thư mục `.github/workflows/` lên repository.
3. Vào **Settings → Pages**.
4. Trong **Build and deployment**, chọn **GitHub Actions** làm nguồn triển khai.
5. Push lên nhánh `main`. Workflow sẽ tự động xuất bản website.
6. Mở **Actions** để xem trạng thái triển khai. Địa chỉ website sẽ hiển thị trong phần Pages của repository.

Workflow được cấu hình cho nhánh `main`. Nếu repository dùng nhánh mặc định khác, hãy sửa `branches` trong `deploy.yml`.

## Lưu ý quan trọng về dữ liệu và bảo mật

- Đây là ứng dụng HTML chạy phía trình duyệt; dữ liệu cục bộ được lưu trong trình duyệt/thiết bị của người dùng.
- Đăng nhập và phân quyền hiện tại là cơ chế phía trình duyệt, **không phải xác thực hoặc kiểm soát truy cập an toàn phía máy chủ**.
- Cấu hình URL API trong giao diện không tự tạo máy chủ hoặc kích hoạt đồng bộ. Muốn đồng bộ đa thiết bị cần backend/API thực tế.
- Trợ lý V20 hiện là trợ lý hướng dẫn ngoại tuyến, chưa kết nối mô hình AI trực tuyến.
- Không dùng bản HTML đơn lẻ này để lưu dữ liệu nhạy cảm hoặc làm hệ thống quản trị công khai có yêu cầu bảo mật cao.
- Sao lưu dữ liệu từ giao diện trước khi xóa dữ liệu trình duyệt hoặc đổi thiết bị.

## Cập nhật website

Mỗi lần cập nhật, thay `index.html` bằng phiên bản mới rồi commit/push lên `main`. GitHub Actions sẽ tự động triển khai lại.

## Giấy phép

Chưa chỉ định giấy phép. Nếu muốn cho phép người khác sử dụng, chỉnh sửa hoặc phân phối mã nguồn, hãy thêm tệp LICENSE phù hợp.
