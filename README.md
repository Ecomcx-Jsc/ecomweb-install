# Cài Ecomweb CMS trên Coolify

Kho này chỉ chứa file cài. Máy chủ tải phần mềm đã dựng sẵn về chạy, không phải build.

Máy chủ: nên có 4 GB RAM, 2 CPU, 20 GB đĩa (tối thiểu 2 GB RAM).


## Cập nhật

Cập nhật CMS trong trang quản trị: **Công cụ › Cập nhật**. Giữ biến `CMS_VERSION` là `latest`, đừng xoá các biến `SERVICE_PASSWORD_…` (mất chúng là không mở được cơ sở dữ liệu).

## Cài không dùng Coolify

Máy chủ Linux trống, có hoặc không có Docker:

```bash
curl -fsSL https://store.ecomcx.com/install.sh | sh
```

---

Các file ở đây được chép tự động mỗi lần phát hành, đừng sửa trực tiếp.
