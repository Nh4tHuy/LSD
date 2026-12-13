# WikyLive Android APK

Mã nguồn Android (Kotlin + WebView + WorkManager) tự động build file `.apk` bằng GitHub Actions.

## Tính năng chính
- Đóng gói `index.html` (WikyLive) chạy trực tiếp như ứng dụng Android gốc.
- Đồng bộ danh sách mốc giá vàng & chu kỳ quét từ giao diện web sang Android `WorkManager`.
- Chạy ngầm ngay cả khi đã thoát app (chu kỳ tối thiểu 15 phút theo chuẩn Android `WorkManager`), tự động đẩy thông báo hệ thống khi giá chạm mốc.
