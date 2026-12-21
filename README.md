# CUNG TRỜI HÓA LẠC --- V1000

Giao diện web **CUNG TRỜI HÓA LẠC • THIÊN GIỚI VĨNH HẰNG**.

## Chạy thử

1.  Tải hoặc clone repository về máy.
2.  Mở `index.html` bằng trình duyệt hiện đại.

## Triển khai lên GitHub Pages

1.  Đưa `index.html` vào thư mục gốc của repository.
2.  Đưa workflow `deploy.yml` vào `.github/workflows/`.
3.  Trên GitHub, mở **Settings → Pages**.
4.  Chọn **GitHub Actions** làm nguồn triển khai.
5.  Push thay đổi lên nhánh `main`; workflow sẽ tự triển khai trang web.

## Cấu trúc đề xuất

``` text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Ghi chú

-   Đây là website tĩnh; workflow triển khai thư mục gốc lên GitHub
    Pages.
-   Nếu repository dùng nhánh mặc định khác `main`, hãy sửa điều kiện
    `push.branches` trong workflow.
