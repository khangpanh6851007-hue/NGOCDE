# Cung Trời Hóa Lạc V5000 – Golden Divine Ultra

Website tĩnh chạy bằng HTML, CSS và JavaScript.

## Triển khai GitHub Pages

1. Tạo repository GitHub.
2. Đưa `index.html` vào thư mục gốc repository.
3. Đưa workflow `deploy.yml` vào thư mục `.github/workflows/`.
4. Commit và push lên nhánh `main`.
5. Vào **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.
6. Sau khi workflow chạy thành công, website sẽ được xuất bản tại địa chỉ GitHub Pages của repository.

## Cấu trúc thư mục

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Liên kết website

- **Sổ Công Đức Và Phước Đức – Đang Phê Duyệt**  
  https://khangpanh6851007-hue.github.io/SoGhiChepCongDucPhuocDuc/

## Lưu ý

Một số dữ liệu của website được lưu cục bộ trên trình duyệt (Local Storage), không tự đồng bộ giữa các thiết bị. Các tính năng xác thực, phân quyền và bảo mật máy chủ thực tế cần backend phù hợp.
