# Ceramic Studio — Hệ thống Thương mại Điện tử & Đặt lịch Workshop

Website bán đồ gốm thủ công và đặt lịch trải nghiệm Workshop làm gốm được đóng gói bằng **Docker**, xây dựng trên nền tảng **WordPress + WooCommerce** với các module tùy biến chuyên sâu: thanh toán **VietQR** tự động qua **Webhook**, giữ chỗ workshop theo thời gian thực, luồng email giao dịch theo sự kiện, **Redis Object Cache** và quy trình **CI/CD với GitHub Actions**.

> **Lưu ý dành cho Nhà tuyển dụng / Người đánh giá kỹ thuật:**  
> Do image PHP (`php:8.1-fpm-alpine`) mount trực tiếp thư mục mã nguồn mà không đóng gói sẵn lõi WordPress, repo có bao gồm WordPress core để có thể chạy ngay bằng một lệnh Docker. **Toàn bộ mã nguồn nghiệp vụ, hạ tầng và tự động hóa do mình tự thiết kế và phát triển** nằm tại:
> - [`wp-content/themes/hello-elementor-child/`](wp-content/themes/hello-elementor-child/) — Các module backend PHP tùy biến, REST API Webhook, WooCommerce hooks và JS/CSS
> - [`.docker/`](.docker/) — `Dockerfile` và cấu hình tối ưu cho Nginx, PHP-FPM (`OPcache` + `redis`), MariaDB, Redis
> - [`.github/workflows/`](.github/workflows/) — Pipeline kiểm thử tự động (CI) và triển khai Production (CD)
> - [`scripts/`](scripts/) — Script sao lưu database tự động (`backup-db.sh`) và tiện ích quản lý Docker

---

## Kiến trúc hệ thống

```text
                    ┌──────────────────────────────┐
                    │ Người dùng / SePay Webhook   │
                    └──────────────┬───────────────┘
                                   │ HTTP / HTTPS
                                   ▼
                    ┌──────────────────────────────┐
                    │       Nginx (Reverse Proxy)  │
                    │  Cache file tĩnh & FastCGI   │
                    └──────────────┬───────────────┘
                                   │ :9000
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                 PHP 8.1-FPM (OPcache + phpredis)                    │
│  • Cổng VietQR tùy biến & REST Webhook (/wp-json/sepay/v1/webhook)  │
│  • Đặt lịch Workshop & Tự động giải phóng chỗ quá hạn 10 phút       │
│  • Điều phối Email giao dịch SMTP theo trạng thái thanh toán        │
└──────────────┬───────────────────────────────────┬──────────────────┘
               │                                   │
               ▼                                   ▼
   ┌───────────────────────┐           ┌───────────────────────┐
   │   MariaDB Database    │           │   Redis Object Cache  │
   └───────────────────────┘           └───────────────────────┘
```

---

## Điểm nhấn kỹ thuật (Engineering Highlights)

### 1. Cổng thanh toán VietQR & Xử lý Webhook ngân hàng tự động
* **Cổng thanh toán tùy biến** ([`class-wc-gateway-vietqr.php`](wp-content/themes/hello-elementor-child/inc/class-wc-gateway-vietqr.php)): Sinh mã VietQR động kèm đúng số tiền và nội dung chuyển khoản theo mã đơn; giữ đơn chưa thanh toán ở trạng thái `on-hold` / `pending` thay vì xác nhận đặt hàng sớm.
* **Webhook Listener** ([`class-wc-vietqr-webhook.php`](wp-content/themes/hello-elementor-child/inc/class-wc-vietqr-webhook.php)): Cung cấp REST API (`/wp-json/sepay/v1/webhook` và `/wp-json/bv-vietqr/v1/webhook`) tương thích payload của SePay/Casso:
  * Xác thực request qua `Authorization: Bearer` / `X-API-Key` bằng hàm `hash_equals()` chống timing attack.
  * Tách mã đơn hàng từ nội dung chuyển khoản bằng Regex, đối soát số tiền thực nhận với tổng đơn hàng và tự động chuyển trạng thái sang `processing` (đơn hàng vật lý) hoặc `completed` (vé workshop).

### 2. Đặt lịch Workshop & Cơ chế tự động nhả chỗ (Timeout Reservation)
* **Quản lý lịch & sức chứa** ([`workshop-booking.php`](wp-content/themes/hello-elementor-child/inc/workshop-booking.php), [`admin-workshop-schedule.php`](wp-content/themes/hello-elementor-child/inc/admin-workshop-schedule.php)): Theo dõi số chỗ trống theo từng ngày/ca học và giao diện quản trị lịch cho xưởng.
* **Giải phóng chỗ quá hạn**: Giữ chỗ ngay khi khách tạo mã QR thanh toán và lên lịch tác vụ nền (`wp_schedule_single_event` + cron quét định kỳ) để tự động hủy giữ chỗ nếu đơn `pending` quá **10 phút** chưa thanh toán.

### 3. Luồng Email giao dịch theo trạng thái thanh toán
* **Thông báo chính xác theo sự kiện** ([`emails.php`](wp-content/themes/hello-elementor-child/inc/emails.php)):
  * Chặn gửi email **Đơn hàng mới (`new_order`)** tới admin khi đơn VietQR mới chỉ đang chờ thanh toán (`on-hold`), tránh báo đơn ảo.
  * Gửi khách **Email 1 (Chờ thanh toán)** lúc tạo đơn; chỉ khi Webhook xác nhận đã nhận tiền mới gửi **Email 2 (Thanh toán & Đặt hàng thành công)** cho khách và **Email Đơn hàng mới** cho shop.
  * Tách riêng 2 mẫu giao diện email HTML chuyên nghiệp cho **Đơn hàng gốm** và **Vé Workshop**.

### 4. Hạ tầng Docker, Tối ưu hiệu năng & CI/CD
* **Docker Dev/Production** ([`docker-compose.yml`](docker-compose.yml), [`docker-compose.prod.yml`](docker-compose.prod.yml)): Tách biệt công cụ phát triển (`phpMyAdmin`) khỏi cấu hình Production, thiết lập `healthcheck`, giới hạn tài nguyên container và quản lý biến môi trường qua `.env.example`.
* **Tối ưu hiệu năng** ([`performance.php`](wp-content/themes/hello-elementor-child/inc/performance.php)): Kết hợp **Redis Object Cache**, **PHP OPcache**, và gắn version tự động bằng `filemtime()` cho CSS/JS để tận dụng cache trình duyệt.
* **Pipeline CI/CD với GitHub Actions**:
  * **CI** ([`ci.yml`](.github/workflows/ci.yml)): Tự động kiểm tra cú pháp toàn bộ file PHP (`php -l`), kiểm tra script backup (`bash -n`), validate cấu hình Docker Compose (Dev & Prod) và build thử image `wordpress`, `nginx`.
  * **CD** ([`deploy.yml`](.github/workflows/deploy.yml)): Triển khai an toàn lên VPS Production qua SSH (chạy `./scripts/backup-db.sh` sao lưu database trước khi cập nhật container bằng `docker-compose.prod.yml`).

---

## Công nghệ sử dụng (Tech Stack)

| Thành phần | Công nghệ |
| :--- | :--- |
| **Backend & CMS** | PHP 8.1 (FPM + OPcache), WordPress, WooCommerce, Custom REST API |
| **Frontend** | HTML5, CSS3, Vanilla JS / jQuery (AJAX Cart, Shopping Panels, Responsive UI) |
| **Database & Cache** | MariaDB, Redis (Object Cache) |
| **Web Server & Container** | Nginx, Docker, Docker Compose (Dev & Production) |
| **Tích hợp bên thứ 3** | VietQR API, SePay Bank Webhook, SMTP (`FluentSMTP`) |
| **CI/CD & Công cụ** | GitHub Actions, Bash Backup Script, Makefile |

---

## Cấu trúc mã nguồn tùy biến

```text
├── .docker/
│   ├── nginx/                       # Dockerfile & cấu hình Virtual Host Nginx
│   ├── php/                         # Dockerfile PHP 8.1-FPM, local.ini, www.conf
│   ├── mariadb/                     # Cấu hình MariaDB
│   └── redis/                       # Cấu hình Redis Cache
├── .github/workflows/
│   ├── ci.yml                       # CI: Lint PHP/Bash & test build Docker images
│   └── deploy.yml                   # CD: Backup DB & deploy lên VPS Production qua SSH
├── scripts/
│   ├── backup-db.sh                 # Script sao lưu MariaDB tự động
│   └── docker.ps1                   # Script hỗ trợ Docker trên Windows PowerShell
├── wp-content/themes/hello-elementor-child/
│   ├── inc/
│   │   ├── class-wc-gateway-vietqr.php    # Cổng thanh toán VietQR tùy biến
│   │   ├── class-wc-vietqr-webhook.php    # REST API nhận Webhook SePay/Casso
│   │   ├── workshop-booking.php           # Đặt lịch Workshop & tự nhả chỗ sau 10 phút
│   │   ├── admin-workshop-schedule.php    # Trang quản trị lịch & sức chứa Workshop
│   │   ├── emails.php                     # Điều phối & mẫu Email giao dịch SMTP
│   │   ├── commerce.php                   # Tùy biến giỏ hàng & thanh toán WooCommerce
│   │   ├── shopping-panels.php            # Giỏ hàng trượt & panel mua nhanh
│   │   ├── product-detail.php             # Trang chi tiết sản phẩm & biến thể
│   │   └── performance.php                # Tối ưu tải trang & cache tài nguyên
│   └── assets/                            # CSS & JS tùy biến (version bằng filemtime)
├── docker-compose.yml               # Cấu hình Docker môi trường phát triển (Dev)
├── docker-compose.prod.yml          # Cấu hình ghi đè cho môi trường Production
├── Makefile                         # Các lệnh tắt (make up, down, logs, ...)
└── .env.example                     # File mẫu biến môi trường
```

---

## Hướng dẫn chạy nhanh (Local Development)

1. **Tạo file cấu hình biến môi trường:**
   ```bash
   cp .env.example .env
   ```
2. **Build và khởi động toàn bộ các service:**
   ```bash
   docker compose up -d --build
   # Hoặc dùng Make:
   make up
   ```
3. **Kiểm tra trạng thái các container:**
   ```bash
   docker compose ps
   ```
   * Website: `http://localhost:8080`
   * phpMyAdmin *(chỉ bật ở Dev)*: `http://localhost:8081`
