# CUNG TRỜI HÓA LẠC — ULTRA V120 THIÊN GIỚI

Website tĩnh chạy trực tiếp bằng trình duyệt. Gói này chỉ gồm cấu hình triển khai GitHub Pages (`deploy.yml`) và tài liệu hướng dẫn (`README.md`). Hãy giữ file `index.html` của website ở thư mục gốc repository.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Đưa website lên GitHub Pages

1. Tạo hoặc mở repository GitHub muốn dùng để đăng website.
2. Đặt `index.html` ở thư mục gốc repository.
3. Đặt `README.md` ở thư mục gốc.
4. Đặt file workflow tại `.github/workflows/deploy.yml` (GitHub Actions chỉ nhận workflow trong thư mục này).
5. Commit và push các file lên nhánh `main` hoặc `master`.
6. Mở **Settings → Pages** trong repository; chọn **GitHub Actions** làm Build and deployment source nếu GitHub yêu cầu.
7. Mở tab **Actions**, chọn workflow **Deploy GitHub Pages** và đợi job triển khai hoàn tất.
8. URL website sẽ xuất hiện trong **Settings → Pages** hoặc ở phần environment của lần chạy workflow.

Workflow tự chạy khi có push lên `main`/`master`; cũng có thể chạy thủ công bằng **Actions → Deploy GitHub Pages → Run workflow**.

## Lưu ý về dữ liệu và bảo mật

- Đây là website tĩnh; các dữ liệu lưu bằng `localStorage`/`sessionStorage` nằm trong trình duyệt và thiết bị hiện tại, không tự đồng bộ sang thiết bị khác.
- Không coi kiểm tra đăng nhập hoặc KEY chỉ chạy ở JavaScript phía trình duyệt là bảo mật thực sự. Không đưa mật khẩu, khóa bí mật, token hoặc dữ liệu riêng tư vào mã nguồn công khai.
- Muốn có tài khoản dùng chung nhiều thiết bị, phân quyền đáng tin cậy hoặc dữ liệu đồng bộ, cần bổ sung dịch vụ backend và xác thực phía máy chủ.

## Cập nhật website

Chỉnh sửa `index.html`, commit và push lên `main`/`master`. GitHub Actions sẽ tự triển khai phiên bản mới.
