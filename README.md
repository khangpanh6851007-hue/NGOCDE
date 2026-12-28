# Cung Trời Hóa Lạc – 10 Giới Luật

Website tĩnh HTML có mục **🚫 10 Giới Luật Cung Trời Hóa Lạc**.

## Triển khai GitHub Pages

1. Đưa tệp website `index_10_gioi_luat.html` vào repository và đổi tên thành `index.html`.
2. Đặt `README.md` tại thư mục gốc repository.
3. Đặt `deploy.yml` tại `.github/workflows/deploy.yml`.
4. Mở **Settings → Pages**, chọn **GitHub Actions** làm nguồn triển khai.
5. Commit và push lên nhánh `main`. Workflow sẽ tự động triển khai website.

## Cấu trúc repository

```text
repository/
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Tính năng

- Hiển thị 10 giới luật Cung Trời Hóa Lạc.
- Nút truy cập nhanh đến phần giới luật.
- Xác nhận đã đọc và hiểu.
- Trạng thái xác nhận được lưu trong `localStorage` trên trình duyệt hiện tại.

## Lưu ý

Đây là website tĩnh chạy phía trình duyệt. Dữ liệu `localStorage` chỉ lưu trên trình duyệt/thiết bị hiện tại, không tự đồng bộ lên máy chủ.
