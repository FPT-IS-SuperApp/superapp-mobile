# Báo cáo soát

Mỗi lần soát một file, tên `YYYY-MM-DD-<loại>.md`, ví dụ `2027-03-25-pentest.md`.

| Loại | Dùng khi | Nội dung chính |
|---|---|---|
| `review` | Soát code hoặc kiến trúc ngoài phạm vi một PR | Lỗi theo mức, vị trí `file:dòng`, cách sửa |
| `pentest` | Thử tấn công app, bridge, WebView | Đường tấn công, kết quả, cách tái hiện |
| `hieu-nang` | Đo thời gian mở, bộ nhớ, dung lượng | Máy đo, bản Android, số đo, mã PERF được đối chiếu |
| `doi-chieu-spec` | So app đang chạy với UC và AC | AC nào đạt, chưa đạt, chưa kiểm được |

- Đầu mỗi báo cáo ghi commit hoặc tag được soát, người soát, và phần chưa kiểm được.
- Hai báo cáo cùng loại trong một ngày thì thêm hậu tố: `2027-03-25-pentest-bridge.md`.
- Không chép token, khoá hay dữ liệu cá nhân vào báo cáo. Ghi vị trí và loại.
- Báo cáo không phải nơi sửa yêu cầu. Lỗi cần đổi hành vi thì mở spec PR.
