# Cổng Thiên Giới Số – Ngọc Hoàng Đại Đế

Website HTML tĩnh, giao diện tiếng Việt, có thể triển khai miễn phí bằng GitHub Pages.

## Cấu trúc GitHub

```text
.
├── index_nguyen_than.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Cách đưa website lên GitHub Pages

1. Tạo một repository GitHub mới.
2. Tải lên file website `index_nguyen_than.html` cùng `README.md`.
3. Tạo đúng đường dẫn `.github/workflows/deploy.yml` và tải file workflow vào đó.
4. Vào **Settings → Actions → General**, cho phép workflow có quyền ghi nếu repository đang giới hạn quyền.
5. Vào **Settings → Pages**, chọn **GitHub Actions** làm nguồn triển khai.
6. Đẩy commit lên nhánh `main`. Workflow sẽ tự chạy và xuất bản website.

Workflow tự tạo bản `index.html` từ `index_nguyen_than.html` khi triển khai, vì GitHub Pages cần trang chủ có tên `index.html`.

## Cập nhật website

Mỗi lần cập nhật, thay file `index_nguyen_than.html` trong repository rồi commit/push lên nhánh `main`. GitHub Actions sẽ tự triển khai lại.

## Lưu ý

Website hiện là ứng dụng HTML chạy phía trình duyệt. Các dữ liệu Local Storage chỉ lưu trên thiết bị/trình duyệt đang sử dụng, không tự đồng bộ giữa nhiều thiết bị. Không đưa mật khẩu, KEY bí mật hoặc dữ liệu cá nhân nhạy cảm vào mã nguồn công khai.
