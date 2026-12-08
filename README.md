# Đạt Ma Tổ Sư — Cung Trời Hóa Lạc

Website GitHub Pages của dự án **Đạt Ma Tổ Sư**.

## Truy cập website

https://khangpanh6851007-hue.github.io/Datmatosu/

## Cấu trúc cần có

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

GitHub Pages sẽ xuất bản nội dung trong thư mục gốc của repository. Tệp `index.html` là trang chủ.

## Cập nhật website

1. Đặt phiên bản website muốn xuất bản vào repository với tên `index.html`.
2. Đặt workflow tại `.github/workflows/deploy.yml`.
3. Đưa `README.md` vào thư mục gốc.
4. Commit và push các thay đổi lên nhánh `main`.
5. Mở **Settings → Pages** trong repository và chọn **GitHub Actions** làm Build and deployment source nếu chưa thiết lập.
6. Vào tab **Actions** để xem trạng thái triển khai.

Workflow sẽ tự chạy khi có push lên nhánh `main`; cũng có thể chạy thủ công bằng **Actions → Deploy GitHub Pages → Run workflow**.

## Lưu ý về dữ liệu

Các tính năng được lưu bằng bộ nhớ trình duyệt (local storage) chỉ lưu dữ liệu trên trình duyệt/thiết bị đang sử dụng. Chúng không tự đồng bộ giữa nhiều người dùng hoặc nhiều thiết bị. Muốn có dữ liệu dùng chung trực tuyến cần tích hợp máy chủ hoặc cơ sở dữ liệu.

## Công nghệ

- HTML
- CSS
- JavaScript
- GitHub Pages
- GitHub Actions
