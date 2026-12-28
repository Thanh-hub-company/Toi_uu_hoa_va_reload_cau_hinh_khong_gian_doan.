# Bài 4: Vận dụng chuyên sâu - "Tối ưu hóa và Reload cấu hình không gián đoạn"

- **Ngữ cảnh:** Hệ thống E-commerce (`api.my-ecommerce.com`)
- **Mục tiêu:** Khắc phục lỗi `413 Request Entity Too Large` khi upload Avatar (3MB -> hỗ trợ tối đa 10MB), bật nén Gzip cho tài nguyên văn bản, và áp dụng cấu hình không gián đoạn (Zero-downtime).

---

## 1. Cấu hình Nginx tối ưu (`client_max_body_size` & `gzip`)

Xem chi tiết file cấu hình mẫu tại `nginx_optimize.conf`:

- `client_max_body_size 10m;`: Tăng giới hạn kích thước request body lên 10MB (đặt ở cấp `http` hoặc ghi đè theo `location` upload).
- Khối `gzip`: Bật nén cho `text/plain`, `text/css`, `text/javascript`, `application/javascript`, `application/json`, `application/xml`, `image/svg+xml` với `gzip_comp_level 5` và `gzip_min_length 1024`.

---

## 2. Quy trình kiểm tra & áp dụng an toàn trên production

1. **Kiểm tra cú pháp trước tiên:**
   ```bash
   sudo nginx -t
   ```
   Kỳ vọng: `syntax is ok` và `test is successful`.

2. **Nạp lại cấu hình không gián đoạn:**
   ```bash
   sudo systemctl reload nginx
   ```

3. **Kiểm chứng nhanh:**
   ```bash
   sudo systemctl status nginx
   curl -sI -H "Accept-Encoding: gzip" https://api.my-ecommerce.com/assets/app.js | grep -i content-encoding
   ```

---

## 3. Bẫy chí mạng: `systemctl reload nginx` vs `systemctl restart nginx`

Trên production, **luôn dùng `systemctl reload nginx`**.

- **`systemctl reload nginx` (Zero-downtime):** Gửi tín hiệu `SIGHUP` tới master process để đọc cấu hình mới và khởi tạo worker mới, trong khi worker cũ hoàn tất các kết nối/request đang mở rồi mới thoát. Khách hàng đang online ít bị rớt kết nối hoặc đứt phiên upload/thanh toán.
- **`systemctl restart nginx` (Có downtime):** Dừng toàn bộ worker và đóng socket (`stop` rồi `start`). Khách hàng đang online có thể gặp rớt TCP, lỗi `502`/`503` hoặc timeout; nếu cấu hình mới có lỗi sau khi đã dừng tiến trình cũ, toàn bộ dịch vụ sẽ gián đoạn cho đến khi khắc phục xong.
- **Lưu ý đồng bộ backend:** Nếu tầng ứng dụng (Node.js, Spring Boot, PHP, NestJS...) hoặc proxy phía trước (Ingress/Cloudflare) giới hạn body nhỏ hơn 10MB, vẫn có thể phát sinh lỗi `413` hoặc lỗi upload.