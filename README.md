# CỔNG THIÊN GIỚI SỐ V5000 – GOLDEN DIVINE ULTRA

Website HTML tĩnh, hỗ trợ GitHub Pages.

## Cách triển khai

1. Tạo repository GitHub mới.
2. Tải `index_tiger.html` lên thư mục gốc.
3. Tải workflow trong gói này lên đúng đường dẫn `.github/workflows/deploy.yml`.
4. Tải `README.md` lên thư mục gốc.
5. Push lên nhánh `main`. GitHub Actions sẽ tự triển khai website.
6. Nếu cần, vào **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.

Workflow tự sao chép `index_tiger.html` thành `index.html` trước khi xuất bản.

## Cấu trúc

```text
.
├── index_tiger.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Lưu ý

Đây là website frontend tĩnh. Dữ liệu Local Storage chỉ nằm trên trình duyệt hiện tại, không tự đồng bộ giữa các thiết bị. Xác thực và phân quyền an toàn cần backend riêng.
