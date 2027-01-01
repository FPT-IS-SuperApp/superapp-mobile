# docs: thiết kế của app chủ

Nghiệp vụ gốc ở `../superapp-backend/specs/`. Thư mục này chỉ giữ phần riêng của app Flutter.

| Cần viết | Mẫu | Đặt ở |
|---|---|---|
| Thay đổi (proposal, spec, design, tasks) | `openspec/schemas/superapp/templates/`, skill `/openspec-propose` tự dùng | `openspec/changes/<tên>/` |
| Thiết kế một tính năng | [tính năng](_templates/lld-feature.md) | `docs/architecture/<tính năng>.md` |
| Sơ đồ | `../superapp-backend/specs/diagrams/_template.md` | [diagrams.md](diagrams.md), hoặc ngay trong file dùng nó |
| Báo cáo review, pentest, hiệu năng, đối chiếu spec | [HTML](audit-report/_template.html) | [audit-report/](audit-report/README.md) |
| Hàm SDK, giao thức bridge | `../superapp-web/docs/_templates/lld-sdk-function.md` | `superapp-web`, người làm mobile cùng duyệt |
| R, UC, AC, entity, ADR, kiến trúc hệ thống, chiến lược kiểm thử | Bảng ở `../superapp-backend/docs/README.md` | `superapp-backend` |

Chưa có nội dung thật thì không tạo file. Một thay đổi lẻ thì `design.md` của change là đủ. Mục nào của mẫu không dùng tới thì xoá.
