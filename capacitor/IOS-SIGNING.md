# Ký app iOS để cài được lên iPhone thật (build-ios-signed.yml)

Apple bắt buộc mọi app cài lên iPhone thật phải được **ký** bằng chứng chỉ của 1 tài khoản
Apple Developer. Workflow `build-ios-signed.yml` làm việc ký này tự động trên máy macOS của GitHub,
nhưng cần bạn chuẩn bị trước 5 "secret" (thông tin bí mật) rồi thêm vào repo. Việc chuẩn bị này
**bắt buộc phải làm trên 1 máy Mac** (chỉ 1 lần, sau đó build lại bao nhiêu lần cũng không cần Mac nữa).

## Yêu cầu
- 1 máy Mac (mượn tạm cũng được, chỉ cần cho bước chuẩn bị 1 lần).
- 1 tài khoản [Apple Developer Program](https://developer.apple.com/programs/) — **$99/năm** (nếu
  chỉ muốn cài thử lên đúng iPhone của bạn, không có cách nào né khoản phí này — đây là yêu cầu của
  Apple để ký app thật, khác với tài khoản Apple ID miễn phí chỉ cho test 7 ngày qua Xcode trực tiếp
  trên máy Mac cắm dây, không áp dụng được cho build từ GitHub Actions).

## Bước 1 — Tạo chứng chỉ ký (Certificate) → ra secret BUILD_CERTIFICATE_BASE64 và P12_PASSWORD

1. Trên Mac, mở app **Keychain Access** → menu Keychain Access → Certificate Assistant →
   Request a Certificate From a Certificate Authority → điền email, chọn "Saved to disk" → lưu ra
   file `CertificateSigningRequest.certSigningRequest`.
2. Vào [developer.apple.com/account/resources/certificates](https://developer.apple.com/account/resources/certificates/list)
   → bấm (+) → chọn **Apple Distribution** (hoặc **iOS App Development** nếu chỉ test) → upload file
   `.certSigningRequest` vừa tạo → tải file chứng chỉ `.cer` về → double-click để nó tự thêm vào
   Keychain Access.
3. Trong Keychain Access, tìm đúng chứng chỉ vừa thêm (mục "My Certificates") → chuột phải →
   **Export** → lưu dạng `.p12` → đặt 1 mật khẩu bất kỳ khi được hỏi (**đây chính là giá trị cho
   secret P12_PASSWORD**, nhớ lại để dùng ở bước 3 bên dưới).
4. Mở Terminal, chạy:
   ```bash
   base64 -i Certificates.p12 | pbcopy
   ```
   → nội dung đã được copy vào clipboard, đây là giá trị cho secret **BUILD_CERTIFICATE_BASE64**.

## Bước 2 — Tạo Provisioning Profile → ra secret BUILD_PROVISION_PROFILE_BASE64

1. Vào [developer.apple.com/account/resources/identifiers](https://developer.apple.com/account/resources/identifiers/list)
   → (+) → tạo **App ID** mới với Bundle ID đúng = `com.yourname.plisteditor` (hoặc đổi theo đúng
   `appId` bạn đã sửa trong `capacitor/capacitor.config.json`).
2. Nếu định cài trực tiếp lên iPhone của bạn (không qua App Store): vào
   [developer.apple.com/account/resources/devices](https://developer.apple.com/account/resources/devices/list)
   → thêm UDID của iPhone bạn (xem UDID: cắm iPhone vào Mac → mở Finder → chọn iPhone → bấm vào dòng
   thông tin serial number sẽ hiện UDID).
3. Vào [developer.apple.com/account/resources/profiles](https://developer.apple.com/account/resources/profiles/list)
   → (+) → chọn **iOS App Development** (cài trực tiếp lên thiết bị đã đăng ký) hoặc
   **Ad Hoc** (chia sẻ cho vài người) → chọn đúng App ID vừa tạo → chọn chứng chỉ ở bước 1 → chọn
   thiết bị ở bước 2 → đặt tên (nhớ tên này, dùng ở bước `ios-export-options.plist`) → Generate →
   tải file `.mobileprovision` về.
4. Trong Terminal:
   ```bash
   base64 -i ten_file.mobileprovision | pbcopy
   ```
   → giá trị cho secret **BUILD_PROVISION_PROFILE_BASE64**.

## Bước 3 — Thêm secret vào repo GitHub

Vào repo trên GitHub → **Settings** → **Secrets and variables** → **Actions** → **New repository
secret**, tạo lần lượt đủ 5 secret:

| Tên secret | Giá trị |
|---|---|
| `BUILD_CERTIFICATE_BASE64` | chuỗi base64 từ Bước 1.4 |
| `P12_PASSWORD` | mật khẩu bạn đặt khi export .p12 ở Bước 1.3 |
| `BUILD_PROVISION_PROFILE_BASE64` | chuỗi base64 từ Bước 2.4 |
| `KEYCHAIN_PASSWORD` | 1 mật khẩu bất kỳ bạn tự nghĩ ra (chỉ dùng tạm thời trong lúc build, không cần nhớ) |
| `APPLE_TEAM_ID` | Team ID 10 ký tự, xem ở developer.apple.com → Membership |

## Bước 4 — Sửa file `capacitor/ios-export-options.plist`

Mở file này trên GitHub (Edit), thay:
- `THAY_TEAM_ID_CUA_BAN` → đúng Team ID (giống `APPLE_TEAM_ID` ở trên)
- `TEN_PROVISIONING_PROFILE_CUA_BAN` → đúng tên bạn đặt ở Bước 2.3
- `com.yourname.plisteditor` (cả 2 chỗ: file này và `capacitor.config.json`) → Bundle ID thật nếu bạn đổi khác

## Bước 5 — Chạy workflow

Tab **Actions** → chọn **"Build iOS .ipa (đã ký, cài được lên iPhone thật)"** → **Run workflow**.
Build xong, vào mục Artifacts tải file `.ipa` về.

## Cài .ipa lên iPhone

File `.ipa` build theo kiểu "development/ad-hoc" này **không** cài trực tiếp bằng cách bấm đúp như
.exe/.apk — cần 1 trong các cách:
- Dùng **Apple Configurator** (Mac) hoặc **Xcode → Window → Devices and Simulators** → kéo thả file
  `.ipa` vào khi iPhone đang cắm dây.
- Hoặc dùng dịch vụ OTA install (vd Diawi, TestFlight — TestFlight cần method "app-store" và có quy
  trình riêng phức tạp hơn, không nằm trong phạm vi hướng dẫn này).
