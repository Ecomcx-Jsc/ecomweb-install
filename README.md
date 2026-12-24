# Cài Ecomweb CMS trên Coolify và các panel khác

Kho này chỉ chứa file cài. Máy chủ tải phần mềm đã dựng sẵn về chạy, không phải build.

Máy chủ: nên có 4 GB RAM, 2 CPU, 20 GB đĩa (tối thiểu 2 GB RAM).

## Coolify

Không cần biến môi trường nào: Coolify tự sinh mọi mật khẩu. Tên nút theo Coolify 4.7.

1. Trỏ tên miền về máy chủ Coolify (bản ghi **A**).
2. **Projects** › chọn project › **New Resource** › **Public Git Repository**. Dán link rồi bấm **Check Repository**:

   ```
   https://github.com/ecomcx-jsc/ecomweb-install
   ```

3. Coolify tự nhận ra Docker Compose. Bấm **Continue**.
4. Menu trái › **Domains**. Dòng **proxy** có sẵn một địa chỉ tạm: bấm **⋯** ở cuối dòng › **Edit**, chọn `https`, nhập tên miền của bạn, để trống ô Port › **Save**. Đừng dùng **Add Domain**.
5. Bấm **Deploy**, đợi vài phút đến khi trạng thái là *Running*.
6. Menu trái › **Environment Variables**, gõ `SETUP` vào ô tìm, chép giá trị `SERVICE_PASSWORD_SETUP`. Mở `https://<tên miền>/admin/?setup=<giá trị vừa chép>` để tạo website.

## aaPanel, Dokploy, Portainer

Dán nội dung [`panel/docker-compose.yml`](panel/docker-compose.yml) vào chỗ tạo Compose / Stack của panel, đặt biến `SITE_URL=https://<tên miền>` và `HTTP_PORT=8080`, rồi trỏ tên miền trong panel về `http://127.0.0.1:8080` (Dokploy: chọn dịch vụ `caddy`, cổng `80`). Mã tạo website nằm trong log của dịch vụ `api`.

## 1Panel (bản v2)

Chạy một lần trên máy chủ, rồi vào **Cửa hàng ứng dụng** › **Cập nhật danh sách ứng dụng** › cài **Ecomweb**:

```bash
curl -fsSL https://github.com/ecomcx-jsc/ecomweb-install/archive/refs/heads/main.tar.gz | sudo tar -xz -C /opt/1panel/resource/apps/local --strip-components=2 ecomweb-install-main/1panel
```

Từng bước cho mỗi panel: [store.ecomcx.com, mục Cài CMS](https://store.ecomcx.com/#/install).

## Cập nhật

Cập nhật CMS trong trang quản trị: **Công cụ › Cập nhật**. Giữ biến `CMS_VERSION` là `latest`, trên Coolify đừng xoá các biến `SERVICE_PASSWORD_…` (mất chúng là không mở được cơ sở dữ liệu).

## Cài không dùng panel

Máy chủ Linux trống, có hoặc không có Docker:

```bash
curl -fsSL https://store.ecomcx.com/install.sh | sh
```

---

Các file ở đây được chép tự động mỗi lần phát hành, đừng sửa trực tiếp.
