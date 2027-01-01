# Sơ đồ của app chủ

Chỉ vẽ phần bên trong app. Luồng đi qua nhiều phần của hệ thống có ở `../superapp-backend/specs/diagrams/sequences.md`. Luật vẽ ở `../superapp-backend/specs/diagrams/README.md`.

**Các hình dưới là thiết kế, chưa có code.** Nguồn: kiến trúc v0.2 mục 5.1 và 5.2, FR nhóm R1 và R2.

## Các tính năng và chiều gọi

```mermaid
flowchart TD
  home["home<br>danh sách mini-app"] --> runtime["runtime<br>tải, kiểm, mở, hỏi trạng thái"]
  runtime --> bridge["bridge<br>nhận lời gọi, kiểm quyền"]
  bridge --> consent["consent<br>hộp hỏi, lựa chọn quyền"]
  runtime --> telemetry["telemetry<br>lượt mở và lỗi"]
  bridge --> telemetry
  auth["auth<br>phiên, token"] -->|"xoá dữ liệu web<br>khi đổi người dùng"| runtime
  runtime -->|"MiniAppWebView"| webview["flutter_inappwebview"]
  bridge --> device["Camera, thông báo"]
  classDef ours fill:#e6f5e9,stroke:#222,color:#111
  classDef other fill:#fff,stroke:#222,color:#111
  class home,runtime,bridge,consent,telemetry,auth ours
  class webview,device other
```

Việc của từng ô lấy từ kiến trúc. **Mũi tên giữa các tính năng là đề xuất, chưa duyệt.** Chỉ `runtime` được chạm thư viện WebView (QD-60). Các tính năng gọi API qua `data/` của chính nó, không vẽ ở đây.

## Một mini-app từ lúc bấm tới lúc đóng

```mermaid
stateDiagram-v2
  state "Hỏi phiên bản" as asking
  state "Tải gói" as loading
  state "Kiểm mã băm, chữ ký" as checking
  state "Đang chạy" as running
  state "Ở nền, đã dừng mã" as paused
  state "Đang hỏi lại, che mini-app" as resuming
  state "Đã đóng" as closed
  [*] --> asking: bấm mini-app
  asking --> closed: mất mạng, không được mở
  asking --> loading: máy chưa có gói
  asking --> checking: máy đã có gói
  loading --> checking: tải xong
  loading --> closed: tải lỗi
  checking --> running: đúng
  checking --> closed: sai, xoá gói
  running --> paused: app xuống nền
  paused --> resuming: app trở lại
  resuming --> running: được chạy tiếp
  resuming --> closed: không được chạy tiếp
  running --> closed: người dùng đóng, hoặc app đóng
  closed --> [*]
```

Trạng thái trên máy, khác với chín trạng thái của phiên bản. Tên các trạng thái là đề xuất, luật lấy từ FR:

| Lúc nào | App làm gì | Yêu cầu |
|---|---|---|
| Hỏi phiên bản mà không có mạng | Không mở, kể cả khi đã có gói | FR-1.13 |
| App chủ cũ hơn `minHostVersion` | Không mở, nhắc cập nhật | FR-1.16 |
| Tải lỗi | Xoá phần đã tải, báo đúng nguyên nhân, cho thử lại | FR-1.22 |
| Đang chạy | Hỏi trạng thái mỗi 60 giây | FR-1.9 |
| Bị thu hồi | Đóng, xoá gói | FR-1.7, FR-1.10 |
| Hết phiên, bị khoá, không còn trong nhóm | Đóng | FR-1.14 |
| Bị thay thế hoặc gỡ phát hành | Chạy tiếp tới khi người dùng đóng | FR-1.15 |
| Quá 5 phút không hỏi được | Đóng, báo mất kết nối | FR-1.11 |
| Xuống nền | Dừng mã và kết nối mạng | FR-1.20 |
| Trở lại nền trước | Chặn thao tác, hỏi trong tối đa 5 giây. Không hỏi được thì áp dụng mốc 5 phút | FR-1.12 |
| Treo hoặc sập | Chỉ đóng mini-app đó, cho bấm "Thử lại" | FR-1.24 |

## Bridge xử lý một lời gọi

```mermaid
flowchart TD
  call["Thông điệp từ WebView"] --> origin{"Khung chính,<br>đúng origin?"}
  origin -->|"không"| drop["Bỏ qua"]
  origin -->|"có"| front{"Ở nền trước?"}
  front -->|"không"| e1["not_foreground"]
  front -->|"có"| shape{"Đúng mẫu,<br>có hàm này?"}
  shape -->|"không"| e2["invalid_request,<br>unsupported_method"]
  shape -->|"có"| declared{"Quyền đã khai?"}
  declared -->|"không"| e3["permission_not_declared"]
  declared -->|"có"| saved{"Lựa chọn đã lưu,<br>lý do không đổi?"}
  saved -->|"từ chối hoặc tắt"| e4["permission_denied"]
  saved -->|"đồng ý"| run["Gọi tính năng,<br>trả kết quả"]
  saved -->|"chưa có, hoặc lý do đổi"| ask["Hộp hỏi"]
  ask -->|"từ chối"| e4
  ask -->|"đóng, không chọn"| e5["permission_no_choice"]
  ask -->|"đồng ý"| store{"Lưu được lên<br>máy chủ?"}
  store -->|"không"| e6["consent_not_saved"]
  store -->|"có"| run
  classDef err fill:#fff3c4,stroke:#222,color:#111
  class drop,e1,e2,e3,e4,e5,e6 err
```

Thứ tự theo mục 4 của `openspec/changes/demo-local/design.md`. Ô vàng là kết quả lỗi, tên mã lỗi có bản gốc ở `superapp-web`. "Bỏ qua" khi sai origin là đề xuất. Android từ chối quyền thì trả một mã riêng (FR-2.19), giao thức phiên bản 1 chưa có tên cho mã này.
