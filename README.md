# Phát triển ứng dụng thương mại điện tử

Repository này chứa trang portfolio cá nhân của Kim Nguyen cùng khu vực dành
cho các bài thực hành HTML/CSS.

## Cấu trúc thư mục

```text
.
├── Các bài thực hành trước đó/  # Bài tập cũ; hiện chưa có nội dung
├── CSS-CoBan/
│   ├── index.html               # Trang khởi đầu cho phần CSS cơ bản
│   └── css/                     # CSS dùng chung cho phần CSS-CoBan
├── Lab04/
│   ├── Exercise01/
│   ├── Exercise02/
│   ├── Exercise03/
│   ├── Exercise04/
│   ├── Exercise05/
│   ├── Exercise06/
│   ├── Exercise07/
│   ├── Exercise08/
│   ├── Exercise09/
│   ├── Exercise10/
│   ├── Exercise11/
│   ├── Exercise12/
│   └── Exercise13/
├── images/                      # Hình ảnh dùng chung
├── index.html                   # Portfolio cá nhân (trang chính)
└── README.md
```

Các thư mục bài thực hành và `images/` hiện được tạo sẵn để bổ sung nội dung
sau này; chúng chưa chứa bài tập hay tài nguyên được chuyển từ nơi khác.

## Trang portfolio

Trang [index.html](./index.html) ở thư mục gốc là portfolio độc lập, gồm HTML,
CSS và JavaScript trong cùng tệp. Nội dung hiện có được giữ nguyên.

Để xem portfolio, mở `index.html` trong trình duyệt hoặc chạy máy chủ tĩnh tại
thư mục gốc:

```bash
python -m http.server 8000
```

Sau đó truy cập <http://localhost:8000>.

Portfolio tải Tailwind CSS và phông chữ Inter/DM Mono từ CDN, vì vậy cần kết nối
Internet để hiển thị đầy đủ kiểu chữ và giao diện. Các liên kết nội bộ trong
portfolio hiện là liên kết đến từng mục trên cùng trang; không có đường dẫn ảnh,
CSS hoặc JavaScript cục bộ cần cập nhật.

## Bài thực hành

- `CSS-CoBan/index.html`: trang khởi đầu cho phần CSS cơ bản. Có thể đặt CSS
  dùng chung trong `CSS-CoBan/css/`.
- `Lab04/Exercise01/` đến `Lab04/Exercise13/`: thư mục riêng cho từng bài
  thực hành Lab04.
- `Các bài thực hành trước đó/`: nơi lưu các bài thực hành cũ nếu được bổ sung.
- `images/`: nơi lưu hình ảnh dùng chung cho các bài thực hành.
