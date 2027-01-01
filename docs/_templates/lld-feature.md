# Tính năng `<tên>`

| | |
|---|---|
| Code | `lib/features/<tên>/` |
| Spec | UC-.., FR-.. |
| Trạng thái | nháp, đã duyệt |
| Người viết, người duyệt | |

## 1. Trách nhiệm

Làm gì, không làm gì. Không quá năm dòng. Luật nghiệp vụ nằm ở API, app chỉ hiện kết quả.

## 2. Ba phần

| Phần | Lớp hoặc file chính | Việc |
|---|---|---|
| `presentation/` | | |
| `domain/` | | |
| `data/` | | |

Gọi tính năng nào khác, qua interface nào. Interface chỉ tạo cho API, WebView và lưu trên máy.

## 3. Màn hình

| Trạng thái | Người dùng thấy gì | Làm gì được tiếp |
|---|---|---|
| Đang tải | | |
| Trống | | |
| Có dữ liệu | | |
| Không có mạng | | |
| Máy chủ lỗi | | |
| Hết phiên, bị khoá | | |

Mỗi lý do lỗi một câu riêng (FR-1.8).

## 4. Trạng thái và vòng đời app

Sơ đồ trạng thái nếu có từ ba trạng thái trở lên. Trả lời đủ bốn câu:

- App xuống nền giữa chừng thì sao?
- Quay lại nền trước thì sao?
- Android tắt app giữa chừng, mở lại thì còn gì?
- Mất mạng giữa chừng thì sao?

## 5. Lưu trên máy

| Dữ liệu | Lưu ở đâu | Xoá khi nào |
|---|---|---|

Token chỉ nằm trong vùng lưu an toàn. Ghi rõ phần nào bị xoá khi đăng xuất hoặc đổi tài khoản (FR-1.17).

## 6. API

Dẫn `operationId` trong `openapi.yaml` của backend. Ghi thêm giờ chờ, có tự gọi lại không, gọi lại hai lần thì sao.

## 7. Quyền Android và dữ liệu không tin được

Quyền nào thêm vào `AndroidManifest.xml`, hỏi lúc nào, bị từ chối thì sao. Dữ liệu nào đến từ mini-app, kiểm ở đâu.

## 8. Kiểm thử

| Phần | Kiểm bằng |
|---|---|
| Luật trong `domain/` | `flutter test` |
| Màn hình | `testWidgets` |
| Cần WebView, camera hoặc thông báo thật | Máy Android thật. Ghi tên máy, bản Android và kết quả vào `design.md` của change |
