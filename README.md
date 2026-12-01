# ULTRA V10 MEGA — Thiên Giới Số

**Phiên bản tài liệu: GitHub 2026**

Website giao diện tĩnh được xây dựng bằng HTML, CSS và JavaScript, có thể triển khai bằng GitHub Pages.

## Tính năng hiện có

- Giao diện ULTRA V10 MEGA theo phong cách Thiên Giới Số.
- Khu vực tài khoản và giao diện quản trị phía trình duyệt.
- Các khu vực chức năng và tiện ích được tích hợp trong `index.html`.
- ULTRA CORE • V8+: quản lý nhiệm vụ, theo dõi thói quen và đồng hồ tập trung.
- Hỗ trợ bố cục responsive cho điện thoại và máy tính.
- Lưu một số dữ liệu bằng `localStorage` trên thiết bị/trình duyệt.

## Cấu trúc repository

```text
.
├── index.html
├── manifest.webmanifest
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

> Đặt `index.html` ở thư mục gốc của repository. Nếu website sử dụng thêm biểu tượng, ảnh, tệp JavaScript/CSS hoặc service worker riêng, hãy đưa các tệp đó vào repository và giữ đúng đường dẫn tương đối mà `index.html` đang tham chiếu.

## Triển khai GitHub Pages

1. Tạo hoặc mở repository GitHub.
2. Đưa `index.html`, `manifest.webmanifest` (nếu dùng), `README.md` và thư mục `.github/workflows/` vào nhánh `main`.
3. Đảm bảo workflow nằm chính xác tại `.github/workflows/deploy.yml`.
4. Mở **Settings → Pages**.
5. Trong **Build and deployment → Source**, chọn **GitHub Actions**.
6. Push thay đổi lên nhánh `main`, hoặc chạy thủ công workflow **Deploy ULTRA V10 MEGA to GitHub Pages** trong tab **Actions**.
7. Chờ workflow hoàn tất; URL website được hiển thị trong job triển khai và phần Pages của repository.

## Kiểm tra trước khi phát hành

- Mở website sau khi triển khai và kiểm tra trên điện thoại lẫn máy tính.
- Kiểm tra các liên kết, manifest, biểu tượng, service worker và mọi tài nguyên phụ thuộc.
- Kiểm tra tab **Actions** nếu triển khai thất bại.
- Không đưa mật khẩu, token, khóa API hoặc dữ liệu riêng tư vào mã nguồn công khai.

## Lưu ý bảo mật và dữ liệu

Phiên bản giao diện tĩnh này không tự cung cấp backend an toàn. Việc ẩn nút quản trị hoặc kiểm tra vai trò trong JavaScript phía trình duyệt **không** thay thế xác thực và phân quyền phía máy chủ. Dữ liệu `localStorage` nằm trên trình duyệt hiện tại, có thể bị người dùng hoặc mã chạy cùng origin đọc/sửa và không tự đồng bộ giữa các thiết bị.

Không dùng dữ liệu cục bộ làm nguồn xác thực cho điểm, chức danh, quyền Thiên Tôn hoặc quyền quản trị quan trọng. Muốn bảo vệ các dữ liệu đó, cần backend, xác thực phía máy chủ, kiểm tra quyền ở mỗi thao tác và cơ sở dữ liệu có kiểm soát truy cập.

## GitHub Actions workflow

Workflow tại `.github/workflows/deploy.yml` triển khai nội dung tĩnh ở thư mục gốc lên GitHub Pages khi có push vào `main`, đồng thời hỗ trợ chạy thủ công (`workflow_dispatch`). Workflow cấp các quyền tối thiểu cần cho quy trình Pages: `contents: read`, `pages: write` và `id-token: write`.

---

Tài liệu triển khai được soạn cho GitHub Pages năm 2026. Kiểm tra hướng dẫn GitHub hiện hành nếu nền tảng thay đổi.
