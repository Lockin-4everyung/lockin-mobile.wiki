# Prototype Updates

> 25/11/2026 · Thay đổi của prototype Figma sau usability test (Assignment 2). Quy tắc chi tiết đã cập nhật vào [MVP Scope](09-MVP-Scope-Impact-Effort), [User Stories](10-User-Stories), [Critical User Flows](11-Critical-User-Flows), [Traceability](14-Traceability-Matrix), [Product Rules](17-Product-Rules-Metrics) và [Project Architecture](19-Project-Architecture).

**File:** [Figma - LockIn_MobileApp](https://www.figma.com/design/7Vm0iAHHDj2LtIL7AGjpC7/LockIn_MobileApp). Mở page “Bắt đầu ở đây” để xem cách dùng và 6 luồng bấm thử. Phiên bản: named version “Mốc T14.1”.

Nguồn góp ý: kết quả kiểm thử với người thật (bảng test prototype của nhóm). Góp ý mô phỏng bằng AI chỉ dùng như góp ý chuyên gia, không tính là dữ liệu người dùng.

## Thay đổi quy tắc

| Chủ đề | Trước (wiki 19–20/10) | Sau (prototype 25/11) | Lý do |
|---|---|---|---|
| Mời bạn | Server tạo link riêng từng người; creator tự chia sẻ; app không gửi email | App gửi email mời đến từng email; mỗi phiên một link chung để sao chép/chia sẻ; Gửi lại cho người chưa trả lời | TC-007: muốn app tự gửi email cho người được mời, không muốn bấm nhiều. Link riêng không an toàn hơn link chung vì người mở vẫn phải đăng nhập đúng email |
| Sửa buổi học | Không sửa; đổi giờ bằng hủy rồi tạo lại | Creator sửa nội dung, ngày, giờ, màu, người được mời đến khi mở check-in; đổi giờ cần xác nhận, mọi người nhận giờ mới; Accepted có thể chọn “Không đi được” | TC-008: không thấy nút chỉnh sửa để thêm người hay sửa |
| Hủy buổi học | Creator hủy trước start | Creator hủy trước khi mở check-in (start − 5 phút); nút Hủy hiện ngay trên Chi tiết | TC-008: nút xóa nằm trong menu “…” khó tìm. Mốc hủy thống nhất với mốc sửa |
| Lịch sử | Danh sách và bộ lọc | Thêm ô tìm theo tên buổi, trạng thái không khớp; mỗi buổi một thẻ; badge “Chưa báo kết quả” | TC-005: các thẻ dính nhau, chưa thấy phân tách; muốn có tìm kiếm |

## Thay đổi giao diện

| Màn | Thay đổi | Nguồn |
|---|---|---|
| Đăng nhập từ link mời | Tiêu đề “Xem lời mời”, nút “Tiếp tục”; màn chào tự chuyển sau 1,5 giây | Màn chào: TC-004. Tiêu đề: góp ý mô phỏng |
| Đã gửi lời mời | Danh sách email “Đã gửi”, nút Sao chép link và Chia sẻ; bảng chia sẻ hệ thống báo đúng thao tác (chia sẻ, sao chép, hoặc chỉ đóng) | TC-007 |
| Chi tiết buổi học | Nút Sửa trên header; khối Chia sẻ link mời và Hủy buổi học; Gửi lại theo từng email; buổi đã hủy ẩn số người đã nhận lời | TC-008; rà nội bộ |
| Điểm danh | Dòng gợi ý “Đến 19:35 vẫn tính Đúng giờ”; nút Rời sớm không còn giống nút bị tắt | Góp ý mô phỏng |
| Sau khi rời sớm | Bỏ đồng hồ, ghi “Bạn đã rời lúc …” và giờ rời trên hàng của mình | Góp ý mô phỏng |
| Hồ sơ | Hộp thoại đăng xuất nói đúng việc mất nhắc giờ trên máy | TC-002 |
| Thông báo ngắn | Toast tự ẩn và tắt khi người dùng bấm tiếp | Rà nội bộ |

## Giới hạn

- Prototype mô phỏng email, thông báo, chia sẻ và sao chép link; nội dung email không vẽ.
- Phần backend cho email mời và sửa phiên là đề xuất trong [Project Architecture](19-Project-Architecture), chưa được T-07 kiểm chứng.
