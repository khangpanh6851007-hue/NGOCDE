# Cung Trời Hóa Lạc – GitHub Pages

Website tĩnh HTML của dự án Cung Trời Hóa Lạc.

## Triển khai GitHub Pages

1. Tải bản website HTML mới nhất và đổi tên thành `index.html`.
2. Đặt `index.html` ở thư mục gốc repository.
3. Đặt `README.md` ở thư mục gốc repository.
4. Đặt workflow tại `.github/workflows/deploy.yml`.
5. Trên GitHub, mở **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.
6. Commit và push các tệp lên nhánh `main`. Workflow sẽ tự động triển khai GitHub Pages.

## Cấu trúc repository

```text
repository/
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Nội dung và tính năng

Website có các khu vực và tính năng giao diện như hồ sơ nhân vật, lịch Song Giới, liên kết website, 10 giới luật, biểu mẫu phản ánh, Sổ Nam Tào Bắc Đẩu và danh sách quốc gia.

Một số dữ liệu được lưu bằng `localStorage` trên trình duyệt hiện tại. Dữ liệu này không tự đồng bộ giữa các thiết bị và không phải cơ sở dữ liệu máy chủ.

## Lưu ý bảo mật và sử dụng

- Đây là website frontend tĩnh; không có xác thực máy chủ hoặc phân quyền bảo mật thực sự.
- Không lưu mật khẩu, khóa bí mật hoặc dữ liệu cá nhân nhạy cảm trong website.
- Nội dung chức danh và phạm vi Tâm Linh là thiết lập sáng tạo/biểu trưng của website, không thể hiện thẩm quyền pháp lý ngoài đời.
- Phản ánh do người dùng nhập không tự động xác minh hành vi vi phạm; cần kiểm tra khách quan và tránh công khai thông tin riêng tư.
