# Thế Giới Tịnh Độ

Website tĩnh được triển khai bằng **GitHub Pages**.

## Nội dung

- Giao diện website chạy trực tiếp trên trình duyệt.
- Các chức năng và dữ liệu cục bộ được lưu trên thiết bị bằng `localStorage` khi chức năng tương ứng hỗ trợ.
- Không cần bước build hoặc cài đặt package để xuất bản phiên bản HTML tĩnh.

## Chạy website

Mở `index.html` bằng trình duyệt hoặc chạy website qua máy chủ tĩnh cục bộ.

## Triển khai GitHub Pages

1. Đặt `index.html` ở thư mục gốc của repository.
2. Thêm workflow tại `.github/workflows/deploy.yml`.
3. Trên GitHub, mở **Settings → Pages**.
4. Chọn **GitHub Actions** làm Build and deployment source.
5. Push các thay đổi lên nhánh `main` (hoặc chạy workflow thủ công trong tab **Actions**).

Workflow sẽ tải mã nguồn, đóng gói nội dung repository và triển khai lên GitHub Pages. Thư mục `.git` và chính thư mục `.github` không được đưa vào gói website.

## Cấu trúc tối thiểu

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Lưu ý

- Tên file workflow phải là `.github/workflows/deploy.yml`.
- Nếu repository dùng nhánh mặc định khác `main`, hãy sửa `branches` trong workflow cho đúng.
- Dữ liệu lưu bằng `localStorage` nằm trên từng trình duyệt/thiết bị; GitHub Pages không tự đồng bộ dữ liệu giữa người dùng hoặc thiết bị.
