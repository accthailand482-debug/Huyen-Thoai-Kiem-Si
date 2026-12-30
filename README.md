# Mystic Lands – Vùng Đất Bí Ẩn

Game RPG khám phá thế giới mở, bản Android WebView.

## Tính năng
- Di chuyển, khám phá Rừng Khởi Nguyên và Hồ Ánh Trăng.
- NPC, nhiệm vụ thu thập tinh thể, quái vật và boss.
- Chiến đấu, HP, EXP, lên cấp, vàng và bình hồi máu.
- Kiểm tra GitHub Releases để thông báo phiên bản mới.
- Sự kiện theo tháng (bản mẫu).

## Build APK
Yêu cầu JDK 17, Android SDK và Gradle 8.x:
```bash
gradle assembleDebug
```
APK: `app/build/outputs/apk/debug/app-debug.apk`

Hoặc đẩy repo lên GitHub, vào **Actions → Build Android APK → Run workflow**. Tải APK ở phần Artifacts. Tạo tag `v1.0.1` để workflow tạo GitHub Release.

## Bật kiểm tra cập nhật
Trong `app/src/main/assets/index.html`, tìm:
```js
const u='https://api.github.com/repos/REPLACE_OWNER/REPLACE_REPO/releases/latest';
```
Thay `REPLACE_OWNER/REPLACE_REPO` bằng tài khoản và tên repository thực tế. Đổi `1.0.0` trong đoạn so sánh thành version hiện tại khi phát hành.

**Lưu ý:** Android không cho ứng dụng tự cài APK mới âm thầm. Khi có bản mới, game mở trang GitHub Release để người chơi tải và xác nhận cài đặt. Bản APK debug của workflow phù hợp thử nghiệm; phát hành lâu dài nên cấu hình signing key và build release có chữ ký.
