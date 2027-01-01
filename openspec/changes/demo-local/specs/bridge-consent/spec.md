# Spec Delta

## Purpose

Nhận lời gọi SDK từ mini-app qua một cổng duy nhất, kiểm quyền mỗi lần và chỉ trả dữ liệu khi người dùng đã đồng ý.

## ADDED Requirements

### Requirement: Một cổng duy nhất
App MUST chỉ nhận lời gọi qua một cổng, từ khung chính của trang nằm trong gói, lúc app ở nền trước (FR-2.1, FR-2.21, một phần).

#### Scenario: App đang ở nền (AC-03.17, một phần)
- **WHEN** mini-app gọi lấy thông tin người dùng lúc app ở nền
- **THEN** lời gọi trả lỗi `not_foreground`

#### Scenario: Hàm không có
- **WHEN** mini-app gọi hàm `camera.takePhoto`, chưa có trong bản demo
- **THEN** lời gọi trả lỗi `unsupported_method`

### Requirement: Kiểm quyền mỗi lần gọi
App MUST kiểm quyền trong phiên bản đang chạy ở mỗi lời gọi. Quyền không khai thì trả `permission_not_declared` và không hiện hộp hỏi (FR-2.2).

#### Scenario: Không khai user.profile
- **WHEN** mini-app không khai `user.profile` nhưng gọi lấy thông tin người dùng
- **THEN** lời gọi trả `permission_not_declared` và không có hộp hỏi

### Requirement: Hỏi trước khi trả thông tin
Ở lần đầu mini-app đọc thông tin người dùng, app MUST hỏi trước, với tên mini-app, tên đội, loại dữ liệu và lý do. Demo chưa có chỗ tắt quyền nên hộp hỏi không hứa điều đó (FR-2.8, FR-2.9, một phần).

#### Scenario: Đồng ý (AC-03.3)
- **WHEN** hộp hỏi hiện và An chọn đồng ý
- **THEN** lựa chọn được lưu lên máy chủ, rồi mini-app nhận mã, tên hiển thị và nhóm, không có token

#### Scenario: Lần mở sau
- **WHEN** An đã đồng ý, đóng và mở lại mini-app với lý do không đổi
- **THEN** mini-app nhận thông tin mà không có hộp hỏi

### Requirement: Nhớ lựa chọn từ chối
Khi người dùng đã từ chối và lý do không đổi, app MUST trả `permission_denied` mà không hỏi lại (FR-2.14).

#### Scenario: Gọi lại nhiều lần (AC-03.6)
- **WHEN** An đã từ chối và mini-app gọi 10 lần liên tiếp
- **THEN** cả 10 lần trả `permission_denied`, không có hộp hỏi và mini-app vẫn chạy

### Requirement: Đóng hộp hỏi mà không chọn
Nếu người dùng đóng hộp hỏi mà không chọn, app MUST trả `permission_no_choice`, không lưu lựa chọn và không hỏi lại tới lần mở sau (FR-2.13).

#### Scenario: Đóng rồi gọi lại (AC-03.7)
- **WHEN** An đóng hộp hỏi, rồi mini-app gọi lại ngay
- **THEN** cả hai lời gọi trả `permission_no_choice` và không có hộp hỏi thứ hai

### Requirement: Hỏi lại khi lý do đổi
Khi phiên bản đang chạy có lý do khác với lý do đã lưu, sau khi bỏ khoảng trắng và dấu câu, app MUST hỏi lại, kể cả khi lựa chọn cũ là từ chối (FR-2.10).

#### Scenario: Bản mới đổi lý do (AC-03.5)
- **WHEN** An đã đồng ý ở 1.0.0 và 1.1.0 ghi lý do khác
- **THEN** hộp hỏi hiện lại với lý do mới

### Requirement: Không lưu được thì không trả
Nếu người dùng đồng ý mà không lưu được lên máy chủ, app MUST trả `consent_not_saved` và không đưa thông tin cho mini-app (FR-2.18).

#### Scenario: API lỗi lúc lưu (AC-03.15)
- **WHEN** An bấm đồng ý lúc API lưu lựa chọn đang lỗi
- **THEN** mini-app nhận `consent_not_saved`, và lần gọi sau hộp hỏi hiện lại
