# Thư mục profiles

Đặt các file `.mobileconfig` vào đây.

## Cách thêm cấu hình

1. Upload file `ten-cau-hinh.mobileconfig` vào thư mục này.
2. (Tùy chọn) Tạo file `ten-cau-hinh.json` cùng tên để tùy chỉnh thông tin hiển thị:

```json
{
  "name": "Wi-Fi Văn phòng",
  "description": "Cấu hình kết nối Wi-Fi công ty",
  "category": "Wi-Fi"
}
```

3. Commit & push lên nhánh `main`.
4. GitHub Actions sẽ tự động cập nhật danh sách trên website.

> Nếu không có file `.json`, tên file sẽ được dùng làm tên hiển thị.
