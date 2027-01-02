# Demo chạy local: app Android

## Why

Buổi họp thứ Tư 06/01/2027 cần cho thấy app chủ mở được một mini-app thật vừa được duyệt trên CMS. Đây cũng là lần đầu nhóm thử chạy mini-app trong WebView của Flutter, rủi ro lớn nhất mà tài liệu kiến trúc v0.2 đã nêu.

## What Changes

- Thêm app Flutter cho Android với đăng nhập mẫu và danh sách mini-app.
- Tải gói, kiểm mã băm, giải nén và chạy trong WebView ở tên miền ảo riêng.
- Nhận lời gọi SDK qua một cổng duy nhất, hỏi quyền người dùng trước khi trả dữ liệu.
- Báo đúng lý do khi mini-app bị thu hồi hoặc không mở được.

## Giả định đã chốt

Bảng đầy đủ GD-1 đến GD-7 nằm ở change `demo-local` trong `superapp-backend`. Repo này phụ thuộc GD-1, GD-2, GD-4 và GD-5, thêm một giả định riêng. Phúc đã chốt tất cả (QD-107), GD-9 theo QD-68:

| Mã | Giả định | Lệch so với tài liệu |
| --- | --- | --- |
| GD-9 | Tên miền ảo đổi dấu chấm thành gạch ngang, ví dụ `https://vn-fpt-demo-reimbursement.invalid`. | Không, theo QD-68 |

## Không làm trong change này

- Kiểm chữ ký gói. Demo chỉ so mã băm (FR-1.4, một phần).
- Hỏi trạng thái mỗi 60 giây. Thu hồi có hiệu lực ở lần mở kế tiếp, mini-app đang mở thì chưa bị đóng (FR-1.9 đến FR-1.12, FR-1.14).
- Dừng mini-app khi app xuống nền, xử lý mini-app treo (FR-1.20, FR-1.24).
- Camera, thông báo, token danh tính, trang tắt quyền (FR-2.5, FR-2.6, FR-2.15, FR-2.17).
- Ghi lượt mở và lỗi (FR-4).
- iOS.

## Capabilities

### New Capabilities

- `auth`: đăng nhập mẫu, đăng xuất và xoá dữ liệu khi đổi người.
- `mini-app-list`: danh sách mini-app của người dùng.
- `mini-app-runtime`: tải, kiểm, chạy và cô lập mini-app.
- `bridge-consent`: nhận lời gọi SDK, kiểm quyền và hỏi người dùng.

### Modified Capabilities

Không có.

## Impact

- Phụ thuộc hợp đồng API của `superapp-backend` và giao thức bridge của `superapp-web`, cùng ở change `demo-local`.
- Nếu thử WebView không đạt, phần app của buổi demo quay về `mockup-mobile.html`. CMS và backend vẫn chạy thật.
