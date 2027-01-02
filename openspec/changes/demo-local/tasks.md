# Tasks

Các giả định trong `proposal.md` đã chốt ngày 02/01/2027 (QD-107), được bắt đầu làm.

## 1. Thử WebView

- [ ] 1.1 Tạo app Flutter chỉ cho Android, ghim bản Flutter, AGP 8 và `flutter_inappwebview` 6.1.5; `flutter build apk --debug` chạy được
- [ ] 1.2 Mở một mini-app mẫu có sẵn trong app ở tên miền ảo và thử sáu điều trong `design.md` trên máy Android thật; ghi kết quả từng điều, tên máy và bản Android vào `design.md`
- [ ] 1.3 Quyết định đi tiếp, đổi sang lớp Kotlin, hoặc dùng mockup; báo Phúc kết quả

## 2. Đăng nhập và danh sách

- [ ] 2.1 Viết lớp gọi API và nơi giữ phiên; test lỗi mất kết nối và 401
- [ ] 2.2 Làm đăng nhập, đăng xuất và xoá dữ liệu khi đổi người; test đủ kịch bản của spec `auth`
- [ ] 2.3 Làm danh sách mini-app; test đủ kịch bản của spec `mini-app-list`

## 3. Chạy mini-app

- [ ] 3.1 Viết tải gói, so mã băm, giải nén an toàn; test gói sửa một byte, tải dở dang và đường dẫn trỏ ra ngoài
- [ ] 3.2 Viết màn hình chạy mini-app sau interface `MiniAppWebView`; thử trên máy thật các kịch bản cô lập của spec `mini-app-runtime`
- [ ] 3.3 Làm năm thông báo lỗi; test mỗi mã lỗi ra đúng một thông báo

## 4. Bridge và hỏi quyền

- [ ] 4.1 Viết phần xử lý lời gọi theo giao thức phiên bản 1; test đủ kịch bản của spec `bridge-consent`
- [ ] 4.2 Làm hộp hỏi quyền; widget test kiểm đủ tên mini-app, tên đội, loại dữ liệu và lý do

## 5. Kiểm tra chung

- [ ] 5.1 Chạy trọn luồng trên máy Android thật với backend và CMS thật, từ nộp gói tới thu hồi; quay video dự phòng
- [ ] 5.2 `dart format`, `flutter analyze` và `flutter test` đều đạt; `README.md` có đúng các lệnh đã chạy, gồm `adb reverse`
