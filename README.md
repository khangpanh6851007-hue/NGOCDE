# CUNG TRỜI HÓA LẠC — V7000 VẠN GIỚI CHÍ TÔN

Website HTML tĩnh với giao diện Gold Ultra, bao gồm nền tảng Cung Trời Hóa Lạc và module V7000 – Vạn Giới Chí Tôn.

## Tệp cần có

```text
/
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

Đặt file HTML hiện tại của website vào thư mục gốc và đổi tên thành `index.html`.

## Triển khai lên GitHub Pages

1. Tạo một repository trên GitHub.
2. Tải `index.html` lên thư mục gốc.
3. Tải file `README.md` này lên thư mục gốc.
4. Tạo thư mục `.github/workflows/` và đặt file workflow `deploy.yml` vào đó.
5. Vào **Settings → Pages** của repository.
6. Chọn **GitHub Actions** làm nguồn triển khai.
7. Commit hoặc push lên nhánh `main`. Workflow sẽ tự chạy để xuất bản website.

Bạn cũng có thể chạy workflow thủ công tại tab **Actions** bằng lựa chọn **Run workflow**.

## Dữ liệu và khả năng tương thích

- Website chạy phía trình duyệt, không yêu cầu máy chủ ứng dụng riêng.
- Các dữ liệu của những phân hệ được lưu trong Local Storage của trình duyệt.
- Module V7000 sử dụng vùng lưu trữ riêng, không chủ động ghi đè dữ liệu của V6000.
- Dữ liệu Local Storage không tự đồng bộ giữa các thiết bị hoặc trình duyệt.
- Nên xuất bản sao lưu JSON định kỳ trước khi xóa dữ liệu trình duyệt hoặc đổi thiết bị.

## Lưu ý bảo mật

GitHub Pages chỉ lưu trữ website tĩnh. Các tính năng đăng nhập, KEY, phân quyền hoặc ghi nhật ký chạy hoàn toàn ở phía trình duyệt không thể thay thế xác thực và bảo mật máy chủ. Không dùng cơ chế này để bảo vệ dữ liệu nhạy cảm hoặc tài khoản thực tế. Muốn có đăng nhập và phân quyền an toàn cần tích hợp backend, xác thực phía máy chủ và HTTPS.

## Cập nhật website

Sau khi sửa `index.html`, commit và push thay đổi lên nhánh `main`. GitHub Actions sẽ tự triển khai phiên bản mới.
