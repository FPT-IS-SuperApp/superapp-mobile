# Spec Delta

## Purpose

Cho người dùng thấy đúng các mini-app dành cho nhóm của mình và mở chúng.

## ADDED Requirements

### Requirement: Danh sách theo nhóm
App MUST hiện các mini-app mà API trả cho người đang đăng nhập, với tên và biểu tượng lưu trong CMS (FR-1.3, FR-1.21).

#### Scenario: Mini-app vừa phát hành
- **WHEN** Dung phát hành mini-app cho nhóm Kinh doanh, rồi An kéo để tải lại danh sách
- **THEN** An thấy mini-app đó

#### Scenario: Chưa có mini-app nào
- **WHEN** người dùng không thuộc nhóm nào được cấp mini-app
- **THEN** app ghi "Chưa có mini-app nào dành cho bạn"

### Requirement: Lỗi khi tải danh sách
Khi không tải được danh sách, app MUST báo không có kết nối và cho thử lại, không hiện như thể danh sách trống (FR-1.8, một phần).

#### Scenario: API không trả lời
- **WHEN** An mở app lúc API đang dừng
- **THEN** app báo không có kết nối và có nút thử lại
