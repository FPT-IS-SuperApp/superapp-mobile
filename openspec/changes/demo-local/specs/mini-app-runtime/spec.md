# Spec Delta

## Purpose

Tải, kiểm và chạy mini-app trong vùng cô lập, và nói đúng lý do khi không mở được.

## ADDED Requirements

### Requirement: Kiểm gói trước khi chạy
App MUST so mã băm SHA-256 của gói với giá trị từ máy chủ trước mỗi lần chạy. Lệch thì không chạy, xoá gói và báo gói không hợp lệ (FR-1.4, một phần: chưa có chữ ký).

#### Scenario: Sửa một byte (AC-02.1)
- **WHEN** gói trên máy bị sửa một byte và An mở mini-app
- **THEN** mini-app không chạy, app báo gói không hợp lệ và gói bị xoá

### Requirement: Luôn hỏi máy chủ khi mở
App MUST hỏi máy chủ phiên bản đang phát hành mỗi lần mở mini-app. Không hỏi được thì không mở, kể cả khi máy đã có gói (FR-1.6, FR-1.13).

#### Scenario: Có bản mới (AC-02.2)
- **WHEN** máy có gói 1.0.0, Dung vừa phát hành 1.1.0 và An mở mini-app
- **THEN** mini-app chạy 1.1.0

#### Scenario: Mất kết nối (AC-02.6)
- **WHEN** máy có gói nhưng không gọi được API và An mở mini-app
- **THEN** mini-app không mở và app báo không có kết nối

### Requirement: Không mở bản đã thu hồi
Khi máy chủ báo phiên bản đã bị thu hồi, app MUST không mở, báo "Mini-app đã bị thu hồi" và xoá gói khỏi máy (FR-1.7, FR-1.8).

#### Scenario: Bấm từ danh sách cũ (AC-02.13)
- **WHEN** mini-app vừa bị thu hồi, màn hình còn danh sách cũ và An bấm vào
- **THEN** app báo "Mini-app đã bị thu hồi" và gói không còn trên máy

### Requirement: Thông báo riêng cho từng lý do
App MUST có thông báo khác nhau cho năm trường hợp: mất kết nối, gói không hợp lệ, đã thu hồi, không còn quyền mở, và app chủ quá cũ (FR-1.8, FR-1.16).

#### Scenario: App chủ quá cũ (AC-02.11)
- **WHEN** app chủ là 0.1.0 và phiên bản khai `minHostVersion` là 0.2.0
- **THEN** mini-app không mở và app nhắc cập nhật

#### Scenario: Không còn trong nhóm (AC-02.24)
- **WHEN** An không còn thuộc nhóm nào được cấp và bấm từ danh sách cũ
- **THEN** app báo không còn quyền mở

### Requirement: Tải dở dang
Nếu tải gói lỗi giữa chừng, app MUST xoá phần đã tải, không chạy gói và cho thử lại (FR-1.22, một phần).

#### Scenario: Ngắt kết nối khi đang tải (AC-02.25, một phần)
- **WHEN** kết nối ngắt khi gói tải được một nửa
- **THEN** phần đã tải bị xoá, app báo lỗi tải và có nút thử lại

### Requirement: Dữ liệu riêng cho từng mini-app
App MUST chạy mỗi mini-app ở một tên miền ảo riêng, để mini-app này không đọc được dữ liệu của mini-app khác (FR-1.5).

#### Scenario: Đọc dữ liệu chéo (AC-02.8)
- **WHEN** mini-app A lưu khoá `k` vào cookie, localStorage, IndexedDB và Cache Storage, rồi mini-app B đọc khoá đó
- **THEN** B không nhận được giá trị nào

### Requirement: Chỉ chạy mã trong gói
App MUST chặn mã nạp từ ngoài gói, mã tạo từ chuỗi và iframe trang ngoài (FR-1.19, một phần).

#### Scenario: Ba đường nạp mã (AC-02.19, một phần)
- **WHEN** mini-app nạp script từ Internet, chạy một chuỗi bằng `eval` và mở iframe tới trang ngoài
- **THEN** không đoạn mã nào chạy và iframe không tải trang

### Requirement: Chặn domain không khai
App MUST chặn kết nối của mini-app tới domain không có trong phiên bản đang chạy (FR-1.23, một phần).

#### Scenario: Gọi domain lạ (AC-02.26, một phần)
- **WHEN** mini-app không khai domain nào, rồi gọi API, tải ảnh, mở WebSocket và chuyển trang tới một domain lạ
- **THEN** domain đó không nhận được kết nối nào

### Requirement: Thanh tên và nút đóng
Trong lúc mini-app đang mở, app MUST luôn hiện tên mini-app lấy từ CMS và nút đóng ở vùng mini-app không vẽ được (FR-1.18, FR-1.21).

#### Scenario: Mini-app vẽ kín màn hình (AC-02.18)
- **WHEN** mini-app vẽ kín vùng hiển thị của nó
- **THEN** tên mini-app và nút đóng vẫn hiện, bấm nút đóng thì về danh sách
