# Plist Editor — bản đóng gói Android (.apk) và nguồn iOS (.ipa) bằng Capacitor

Thư mục này đóng gói `plist-editor.html` (đã nằm sẵn ở `www/index.html`) thành dự án Android Studio
(ra .apk) và dự án Xcode (ra .ipa — **phải build trên máy Mac**).

## Bước 1 — cài công cụ & tải khung native (cần mạng, làm 1 lần)

```bash
cd capacitor
npm install
npx cap add android     # tạo thư mục android/ (dự án Android Studio)
npx cap add ios         # tạo thư mục ios/ (dự án Xcode) — chỉ cần nếu có máy Mac để build iOS
npx cap sync            # chép www/index.html + cấu hình vào 2 dự án native trên
```

## Bước 2A — Build .apk (Android)

Yêu cầu: cài **Android Studio** (đã kèm sẵn Android SDK + Gradle).

```bash
npx cap open android
```
Android Studio sẽ tự mở dự án `android/`. Trong Android Studio:
1. Đợi Gradle sync xong (lần đầu có thể mất vài phút).
2. Vào menu **Build → Generate Signed Bundle / APK…** → chọn **APK**.
3. Tạo (hoặc chọn) 1 **keystore** để ký app (bắt buộc với Android, giống chứng chỉ ký mobileconfig
   nhưng đây là của riêng Android, không liên quan).
4. Chọn **release** → Build. File `.apk` nằm ở `android/app/release/app-release.apk`.

Muốn build nhanh bằng dòng lệnh (không mở Android Studio):
```bash
cd android
./gradlew assembleDebug      # ra file debug, cài thử ngay được, không cần ký
# hoặc
./gradlew assembleRelease    # ra file release, cần cấu hình keystore ký trước (xem tài liệu Capacitor)
```

## Bước 2B — Build .ipa (iOS) — **bắt buộc phải có máy Mac**

Đây là giới hạn của Apple, không máy nào khác làm thay được:
- Cần máy **Mac** có cài **Xcode**.
- Cần tài khoản **Apple Developer** (có phí, trừ khi chỉ chạy thử trên thiết bị của chính bạn qua
  Xcode với tài khoản Apple ID miễn phí — vẫn cài được lên iPhone của bạn, chỉ không xuất được .ipa
  để phát tán rộng rãi nếu không có gói Developer Program trả phí).

Trên máy Mac, sau khi đã có dự án `ios/` (từ bước `npx cap add ios` ở trên, hoặc copy cả thư mục
`capacitor/` này sang Mac rồi chạy lại bước 1):
```bash
npx cap open ios
```
Xcode mở dự án `ios/App/App.xcworkspace`. Trong Xcode:
1. Chọn **Signing & Capabilities** → chọn Team (tài khoản Apple của bạn).
2. Chọn thiết bị/Generic iOS Device → **Product → Archive**.
3. Trong cửa sổ Organizer hiện ra, chọn **Distribute App** để xuất `.ipa`.

## Về tính năng "tải file" (.plist/.mobileconfig/.p12...) trên di động

Trình duyệt trong app di động (WebView) đôi khi không tự mở hộp thoại "Lưu file" giống trên máy
tính khi bấm nút tải trong Plist Editor. Nếu gặp tình trạng này:
- Trên Android: file tải xong thường tự nằm trong thư mục Downloads của WebView — có thể cần bật
  thêm quyền lưu trữ, hoặc nâng cấp thêm bằng plugin `@capacitor/filesystem` để lưu đúng vào bộ nhớ
  máy (phần này cần viết thêm code gọi plugin, ngoài phạm vi bản đóng gói cơ bản ở đây — báo tôi nếu
  cần làm tiếp phần này).
- Trên iOS: tương tự, có thể cần plugin Filesystem + Share Sheet để lưu/chia sẻ file đúng cách.

Ngoài phần tải file nói trên, mọi tính năng khác (sửa cây plist, tự lưu phiên bằng IndexedDB, tạo
chứng chỉ, ký mobileconfig bằng WebCrypto...) chạy bình thường trong WebView vì đều là API web chuẩn.
