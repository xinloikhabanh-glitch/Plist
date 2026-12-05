# Plist Editor — bản đóng gói Windows (.exe) bằng Electron

Thư mục này đóng gói file `plist-editor.html` (đã nằm sẵn ở `app/index.html`) thành 1 ứng dụng
Windows cài đặt được, có **wizard cài đặt** (màn hình chọn thư mục cài, tạo shortcut Desktop/Start Menu...).

## Yêu cầu trên máy bạn để build (chỉ cần làm 1 lần)
- Cài [Node.js](https://nodejs.org) bản LTS (18 trở lên) — có sẵn npm.
- Hệ điều hành Windows (để build ra .exe cho Windows; nếu build trên Linux/Mac vẫn ra được file .exe
  nhờ electron-builder tải sẵn phần Windows runtime, nhưng build ngay trên Windows là chắc chắn nhất).

## Các bước build

```bash
cd electron
npm install          # tải Electron + electron-builder (cần có mạng ở bước này)
npm run dist          # build ra file cài đặt .exe
```

Sau khi chạy xong, file cài đặt nằm ở:
```
electron/dist/PlistEditor-Setup-1.0.0.exe
```

Chạy thử trước khi đóng gói (không cần build ra .exe):
```bash
npm start
```

## Về "wizard cài đặt"
File `package.json` đã cấu hình mục `"nsis"` với `"oneClick": false` — đây chính là thứ tạo ra
**trình cài đặt dạng wizard nhiều bước** (không phải kiểu "cài 1 click"):
1. Màn hình chào mừng
2. Cho người dùng **chọn thư mục cài đặt** (`allowToChangeInstallationDirectory: true`)
3. Tự tạo **shortcut Desktop + Start Menu**
4. Màn hình hoàn tất, có thể tự mở app ngay sau khi cài (`runAfterFinish: true`)

Muốn đổi tên hiển thị, tên file, hay thêm trang "Chấp nhận điều khoản sử dụng" (license), có thể
sửa thêm trong mục `"nsis"` của `package.json` (xem thêm: electron-builder NSIS options).

## Icon
Đã có sẵn `build/icon.ico` (icon mẫu màu tím). Muốn đổi icon riêng: thay file `build/icon.ico`
bằng icon của bạn (khuyến khích 256x256, định dạng .ico nhiều kích thước) rồi build lại.

## Lưu ý
- Toàn bộ tính năng (mở/sửa/xuất plist, tự lưu phiên làm việc, tạo chứng chỉ & ký mobileconfig...)
  chạy hoàn toàn trong trình duyệt Chromium nhúng sẵn trong Electron — không cần mạng, không cần
  cài thêm gì khác.
- Nếu Windows cảnh báo "Unknown Publisher" khi cài: đó là vì file .exe chưa được ký bằng chứng chỉ
  code-signing hợp lệ (loại chứng chỉ mua từ CA như DigiCert/Sectigo, khác với chứng chỉ test tự ký
  mà tính năng "Chứng chỉ & Ký mobileconfig" trong app tạo ra — hai thứ không liên quan tới nhau).
  Đây là điều bình thường với app tự build, không ảnh hưởng chức năng.
