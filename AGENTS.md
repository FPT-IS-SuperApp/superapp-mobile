# superapp-mobile

App chủ của Super App: app Flutter để nhân viên đăng nhập, mở và chạy mini-app trong WebView. Chỉ làm Android 10 trở lên, chưa làm iOS (UX-1, còn chờ mentor trả lời M1, xem MT-5).
Cần clone `superapp-backend` cạnh repo này, vì bản gốc nghiệp vụ nằm ở đó.

Repo chưa có app. Khung Flutter được dựng ở change `demo-local`, việc 1.1. Không tự chạy `flutter create` trước việc đó.

## Đọc gì khi nào

- Trước khi viết proposal hoặc đổi hành vi: đọc UC liên quan trong `../superapp-backend/specs/use-cases/`, R trong `../superapp-backend/specs/business-requirements/`, và luật trong `../superapp-backend/specs/entities/<context>.md`.
- Chưa biết story thuộc UC nào: tìm mã story trong frontmatter, `rg "S21\b" ../superapp-backend/specs/use-cases`. Trường `repos` của UC không có repo này thì dừng và báo người giao.
- Gặp mã QD, CH, RR, hoặc định chọn khác với cách đang làm: tìm trong `../superapp-backend/docs/decisions.md` và `../superapp-backend/docs/adr/README.md`.
- Gặp `[MÂU THUẪN: MT-n]` trong spec: hỏi người dùng, không tự chọn một bên. Bảng gom ở cuối `../superapp-backend/docs/decisions.md`.
- Đặt tên trong code hoặc trên màn hình: theo `../superapp-backend/specs/glossary.md`.
- Mở nhánh, mở PR, hoặc không chắc ai duyệt: đọc `../superapp-backend/docs/workflow.md`.
- Đưa bản mới lên, hoặc quay lại bản cũ: đọc `../superapp-backend/docs/shipping.md`.
- Cài máy từ đầu: đọc `../superapp-backend/docs/onboarding.md`.
- Gọi API: theo `openapi.yaml` của `superapp-backend`. Thiếu route thì đổi ở repo đó trước, không tự đoán kiểu dữ liệu.
- Đụng bridge: đọc mục 3 trong `../superapp-web/openspec/changes/demo-local/design.md`, và SDK ở repo đó khi đã có. Bản gốc nằm ở đó, không tự đổi tên hàm, mã lỗi hay mẫu thông điệp ở đây.
- Thiết kế tính năng, vòng đời mini-app, bridge: xem hình ở `docs/diagrams.md`, lấy mẫu theo bảng ở `docs/README.md`.
- Vẽ hoặc sửa sơ đồ, kể cả trong `design.md`: đọc `../superapp-backend/specs/diagrams/README.md`. Chỉ dùng Mermaid trong `.md`.
- Viết báo cáo review, pentest, hiệu năng, đối chiếu spec: file HTML trong `docs/audit-report/`, đọc `README.md` ở đó.

## Kiến trúc và chỗ đặt code

Chia theo tính năng: `lib/features/<tên>/`, mỗi tính năng có ba phần.

| Phần | Chứa | Luật |
|---|---|---|
| `presentation/` | Màn hình, trạng thái màn hình | Chỉ gọi `domain/`, không gọi API hay thư viện máy |
| `domain/` | Kiểu dữ liệu, interface, luật của riêng app | Chỉ Dart thuần |
| `data/` | Gọi API, WebView, đọc ghi trên máy | Cài interface khai ở `domain/` |

| Tính năng | Việc |
|---|---|
| `auth` | Đăng nhập, đăng xuất, giữ token, xoá dữ liệu web khi đổi người dùng |
| `home` | Danh sách mini-app |
| `runtime` | Tải gói, kiểm gói, mở WebView, hỏi trạng thái, đóng mini-app, chặn domain lạ |
| `bridge` | Nhận lời gọi từ mini-app, kiểm quyền, gọi tính năng của máy |
| `consent` | Hộp hỏi quyền, trang thông tin mini-app, gửi lựa chọn còn chờ |
| `telemetry` | Ghi lượt mở và lỗi, gửi lại khi mất mạng |

- Luật nghiệp vụ nằm ở API, trong `domain/` của `superapp-backend`. Ai được mở, được duyệt, được phát hành là API quyết, app chỉ hiện kết quả.
- Interface chỉ tạo cho ba thứ ở rìa: gọi API, WebView, lưu trên máy. Không thêm lớp use case hay repository cho phần còn lại.
- WebView nằm sau interface `MiniAppWebView`. Chỉ `runtime` được import `flutter_inappwebview` (QD-60).
- Không nâng Flutter và Android Gradle Plugin tới 30/04/2027: `flutter_inappwebview` 6.1.5 lỗi build với AGP 9. `flutter create` của Flutter 3.47.7 sinh sẵn AGP 9.1 (thử ngày 01/01/2027), nên phải hạ về AGP 8, từ 8.11.1 trở lên.
- Mini-app không bao giờ nhận token của app chủ (QD-62). Token không đi qua bridge, không vào URL, không vào nhật ký. Mini-app chỉ nhận token danh tính riêng do API cấp.
- Mỗi mini-app một origin `https://<mã>.invalid`, dấu chấm trong mã đổi thành gạch ngang: `https://vn-fpt-demo-leave.invalid`. Giữ dấu chấm thì mini-app khác đọc được cookie (QD-68).
- Bridge lấy mã mini-app từ origin mà WebView báo, không tin mã do JavaScript gửi. Kiểm quyền ở mỗi lời gọi.

Giao diện: chỉ dùng skill `impeccable`. `PRODUCT.md` và `DESIGN.md` chưa có, tạo sau khi YC-07 xong. Trước lúc đó không chạy `/impeccable init` và không tự đặt hệ màu, chữ.

## Đường đi của một thay đổi

| Loại việc | Spec PR và change | Tiêu đề code PR |
|---|---|---|
| Hành vi mới hoặc đổi | Có. Nhánh `spec/UC-xx-<tên>`, rồi `feat/UC-xx-<tên>` từ `main` sau khi spec PR đã gộp | `feat(UC-04): ...` |
| Sửa bug cho đúng spec đang có | Không. Test tái hiện bug, tên test ghi mã AC | `fix(UC-04): ...` |
| Refactor, công cụ, tài liệu, bug kỹ thuật không thuộc UC nào | Không | `refactor: ...`, `chore: ...`, `docs: ...` |
| Sửa gấp có đổi hành vi | Code trước, gắn nhãn `needs-spec`, spec PR trong 24 giờ | `fix(UC-04): ...` |

- Tạo change bằng `/openspec-propose`, làm bằng `/openspec-apply-change`, xong thì `/openspec-archive-change` (Codex: `$openspec-...`). Tên change viết thường, không dấu: `uc-04-nop-goi-zip`.
- Code PR chỉ sửa `tasks.md` và `design.md` trong thư mục change. Cần đổi spec thì dừng, mở spec PR.
- Mỗi AC có ít nhất một test. AC không có test thì `tasks.md` ghi `Không test AC-04.3: <lý do>`.
- Nội dung AC chỉ viết đầy đủ ở UC. Nơi khác dẫn mã.
- UC, AC, R, entity chỉ sửa ở `superapp-backend`, bằng spec PR của repo đó. Story đụng nhiều repo thì mỗi repo một change, cùng tên. Code PR của backend gộp trước, mobile gộp sau.

## Test

- Test theo UC: `test/use_cases/<context>/uc_04_nop_goi_test.dart`, mỗi UC một file. `<context>` lấy từ trường `context` ở đầu file UC.
- Tên: `group("UC-04 Nộp gói")`, `test("AC-04.3 ...")` hoặc `testWidgets("AC-04.3 ...")`.
- Test không thuộc UC nào: `test/features/<tính năng>/`. Không tạo file test rỗng.
- AC cần WebView thật thì `flutter test` không kiểm được. Thử trên máy Android thật, ghi kết quả, tên máy và bản Android vào `design.md`, rồi thêm dòng `Không test AC-xx.y: đã thử trên máy thật` vào `tasks.md`.

## Kiểm tra trước khi báo xong

```powershell
# Ba lệnh này có sau change demo-local việc 1.1
dart format --output=none --set-exit-if-changed lib test
flutter analyze
flutter test

npx -y @fission-ai/openspec@2.5.0 validate --all --strict
node scripts/check-trace.mjs
node --test scripts/*.test.mjs
```

Code PR có change thì thêm `node scripts/check-trace.mjs --change <tên>`. Trước khi mở PR, chạy skill `review-pr`.
CI của repo này không có `specs/`, nên mã chỉ được đối chiếu đủ khi chạy trên máy có `../superapp-backend`. Thấy "CHƯA KIỂM được mã" thì chưa xong.
`scripts/check-trace.mjs`, `.github/workflows/spec-check.yml`, `.agents/roles/`, `openspec/schemas/superapp/`, `docs/audit-report/_template.html`, skill `review-pr` và `ship-sprint` có bản gốc ở `superapp-backend`. Sửa ở đó rồi chép sang.

## graphify

Cần hiểu quan hệ giữa nhiều file thì chạy `graphify query "<câu hỏi>"` trước khi đọc từng file. Đồ thị cũ thì chạy `graphify update .`. Máy không có lệnh `graphify` thì tìm bằng cách thường.

## Ranh giới

- Không commit khoá ký app (`key.properties`, `*.jks`, `*.keystore`), token, mật khẩu, số điện thoại hay email thật. Thấy trong diff thì dừng và báo.
- Hỏi trước khi: thêm package vào `pubspec.yaml`, thêm quyền vào `AndroidManifest.xml`, đổi bản Flutter, AGP hoặc Gradle.
- Không tự tạo tag, GitHub Release hay gửi APK cho người khác. Người giữ vai đưa bản mới lên bấm.
- Không sửa `openspec/specs/` bằng tay. Thư mục đó chỉ đổi khi archive một change.
