# Spec Delta

## Purpose

Cho người dùng vào app bằng tài khoản mẫu và giữ dữ liệu của hai người dùng chung một máy tách nhau.

## ADDED Requirements

### Requirement: Đăng nhập một lần bằng tài khoản mẫu
App MUST cho chọn một tài khoản mẫu, ghi rõ đây là đăng nhập tạm, và giữ phiên để mở mọi mini-app mà không hỏi lại (FR-1.1, một phần).

#### Scenario: Mở hai mini-app (AC-01.1)
- **WHEN** An đăng nhập một lần, mở một mini-app, đóng, rồi mở mini-app khác
- **THEN** không có màn hình đăng nhập nào hiện lại

#### Scenario: Không kết nối được máy chủ
- **WHEN** app không gọi được API lúc đăng nhập
- **THEN** app báo không có kết nối và có nút thử lại

### Requirement: Đăng xuất
Khi người dùng đăng xuất, app MUST xoá phiên trên máy, yêu cầu máy chủ huỷ phiên và về màn hình đăng nhập (FR-1.2).

#### Scenario: Đăng xuất
- **WHEN** An đăng xuất
- **THEN** app về màn hình đăng nhập và không mở được mini-app nào

### Requirement: Xoá dữ liệu mini-app khi đổi người
Khi người dùng đăng xuất, hoặc khi người đăng nhập khác với người trước, app MUST xoá dữ liệu web của mọi mini-app trên máy (FR-1.17).

#### Scenario: Người khác dùng cùng máy (AC-01.6)
- **WHEN** An lưu một đơn trong mini-app rồi đăng xuất, và một người khác cùng nhóm đăng nhập, mở mini-app đó
- **THEN** người kia không thấy đơn của An
