# Thiết kế: demo local, app Android

## Context

Repo đang trống. QD-60 đã chọn Flutter với `flutter_inappwebview` 6.1.5 sau interface `MiniAppWebView`, nhưng chưa ai dựng thử. Bản này lỗi build với Android Gradle Plugin 9.

## Goals / Non-Goals

**Goals**

- Biết sớm nhất có thể WebView có chạy được mini-app theo thiết kế hay không.
- Cài được lên một điện thoại Android thật.

**Non-Goals**

- Bản phát hành lên cửa hàng. Demo dùng bản debug.

## Decisions

### 1. Thử WebView trước mọi việc khác

Dựng một app nhỏ nhất, chưa có đăng nhập và API, mở một thư mục mini-app có sẵn trong app. Đạt khi đủ sáu điều:

| Số | Điều cần đạt | Yêu cầu |
| --- | --- | --- |
| 1 | Build được với `flutter_inappwebview` 6.1.5 và AGP 8, cài được lên máy Android | QD-60 |
| 2 | Trang mở ở `https://<mã>.invalid`, CSS và JavaScript trong gói đều chạy | FR-1.5 |
| 3 | Đóng rồi mở lại vẫn đọc được `localStorage` | GD-8 |
| 4 | Mini-app khác không đọc được `localStorage` và cookie đó | FR-1.5 |
| 5 | `fetch`, ảnh và script tới domain không khai đều bị chặn | FR-1.19, FR-1.23 |
| 6 | Trang gửi và nhận được thông điệp qua một cổng, app biết origin và khung chính | FR-2.1 |

Không đạt điều 1, 2 hoặc 6 thì thử lớp Kotlin trên `androidx.webkit` theo QD-60. Nếu tới hết Chủ nhật 03/01/2027 vẫn không đạt thì dùng mockup cho phần app. Không đạt điều 3, 4 hoặc 5 thì vẫn demo được, nhưng phải báo Phúc và ghi vào đây.

### 2. Nạp nội dung từ gói

App trả nội dung cho từng yêu cầu của WebView từ thư mục đã giải nén. Yêu cầu tới đúng tên miền ảo thì trả file, file không có thì trả 404. App tự đặt `Content-Type` theo đuôi file và gắn chính sách:

    default-src 'none'; script-src 'self'; style-src 'self' 'unsafe-inline';
    img-src 'self' data:; font-src 'self'; media-src 'self';
    connect-src 'self' <các domain trong manifest>;
    frame-src 'none'; object-src 'none'; base-uri 'none'; form-action 'none'

Ngoài ra, app chặn WebView chuyển sang trang khác và từ chối mọi yêu cầu xin quyền của trang.

### 3. Tải và giữ gói

Tải vào file tạm, so SHA-256 với giá trị API trả, rồi mới giải nén vào thư mục riêng của phiên bản. Đường dẫn trong gói trỏ ra ngoài thư mục thì từ chối.

App giữ lại file `.zip` và so mã băm trước mỗi lần mở. Khi bộ nhớ trên máy bị sửa, thư mục giải nén cũng không đáng tin, nên app giải nén lại từ file vừa kiểm. Mất thêm chút thời gian nhưng luật đơn giản.

### 4. Cổng bridge

Dùng `WebMessageListener` với đúng một origin được phép. Xử lý theo thứ tự: khung chính và origin đúng, app ở nền trước, mẫu thông điệp đúng, hàm có hỗ trợ, quyền có khai, lựa chọn đã lưu, hỏi người dùng, lưu lên máy chủ, trả kết quả.

Mỗi lúc chỉ hiện một hộp hỏi. Lời gọi cùng quyền tới trong lúc đó dùng chung kết quả. Từ chối mà không lưu được lên máy chủ thì app vẫn coi là từ chối tới hết lần mở đó, chưa gửi lại sau.

### 5. Kết nối API

Địa chỉ mặc định là `http://localhost:8000`, đổi được lúc build. Máy thật và máy ảo đều dùng `adb reverse tcp:8000 tcp:8000`. App chỉ cho HTTP thường với `localhost`, mọi địa chỉ khác phải là HTTPS. Token giữ trong vùng lưu an toàn của Android.

### 6. Cấu trúc

Chia theo tính năng `auth`, `home`, `runtime`, `bridge`, `consent` như kiến trúc mục 5.1. Chỉ `runtime` được gọi thư viện WebView, sau interface `MiniAppWebView`. Giao diện theo `design-system.md` và `mockup-mobile.html`.

## Risks / Trade-offs

- Cáp USB hoặc `adb reverse` rớt giữa buổi demo: chuẩn bị máy ảo và một video quay sẵn.
- Máy cloud không chạy được máy ảo Android: test tự động chạy trên cloud, còn phần WebView phải thử trên máy của Phúc hoặc Kiệt.
- WebView trên điện thoại quá cũ không có `WebMessageListener`: app kiểm lúc mở và báo cần cập nhật Android System WebView.

## Open Questions

- Phúc chốt GD-4 và GD-9. Điện thoại dùng để demo là máy nào, Android bao nhiêu?
