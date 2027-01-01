# V7000 – Vạn Giới Chí Tôn

Website HTML tĩnh với giao diện Gold Ultra và phân hệ Kho báu Vạn Giới.

## Triển khai GitHub Pages

1. Tạo repository GitHub mới.
2. Tải `index.html` đã cập nhật lên thư mục gốc của repository.
3. Tạo thư mục `.github/workflows/` và đặt `deploy.yml` bên trong.
4. Vào **Settings → Pages**.
5. Ở mục **Build and deployment**, chọn **GitHub Actions**.
6. Push các tệp lên nhánh `main`. Workflow sẽ tự động triển khai website.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Lưu ý bảo mật

Cơ chế KEY trong bản HTML hiện tại chạy ở phía trình duyệt. Việc che placeholder chỉ che nội dung gợi ý trên giao diện; không làm KEY thành bí mật an toàn. Không dùng cơ chế này để bảo vệ dữ liệu nhạy cảm hoặc phân quyền thực tế. Muốn giới hạn một tài khoản duy nhất trên nhiều thiết bị cần backend xác thực và kiểm tra quyền ở máy chủ.
