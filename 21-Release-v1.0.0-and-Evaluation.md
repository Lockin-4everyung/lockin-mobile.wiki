# 21. Release v1.0.0 & Đánh giá sản phẩm (Assignment 3)

> Cập nhật: 23/12/2026 · Nhóm `L02_4everYung` (CO3043 - Mobile Application Development, HCMUT)

## 1. Thông tin bản phát hành (Release v1.0.0)

- **Ứng dụng Android:** `LockIn.apk` tương thích Android 13+ (API Level 33+).
  - Release tag: [Lockin-FE v1.0.0](https://github.com/Lockin-4everyung/Lockin-FE/releases/tag/v1.0.0)
  - Direct APK download: [LockIn.apk](https://github.com/Lockin-4everyung/Lockin-FE/releases/latest/download/LockIn.apk)
- **Backend Production:**
  - Release tag: [lockin-backend v1.0.0](https://github.com/Lockin-4everyung/lockin-backend/releases/tag/v1.0.0)
  - Base URL: `https://lockin-backend-mgme.onrender.com`
  - Swagger / OpenAPI 3.0: [https://lockin-backend-mgme.onrender.com/api/docs](https://lockin-backend-mgme.onrender.com/api/docs)
  - Hạ tầng: Render Web Service (Singapore, Docker Node.js 22) + Supabase PostgreSQL 17 (IPv4 Pooler) + Mailjet Send API v3.1 (HTTPS :443) + Sentry Cloud + Cron-job.org keep-alive (`/health/live` mỗi 10 phút).
- **Landing Page:** [https://lockin-4everyung.github.io/lockin-landing-page/](https://lockin-4everyung.github.io/lockin-landing-page/)

## 2. Phạm vi MVP đã hoàn thiện trong v1.0.0

1. **Xác thực không mật khẩu (Email OTP):** Gửi mã OTP 6 chữ số qua Mailjet HTTPS API, lưu phiên JWT an toàn trong Expo SecureStore.
2. **Quản lý lịch & tạo buổi tự học:** Xem lịch theo ngày/tuần, tạo, sửa, hủy buổi học kèm múi giờ và ghi chú mục tiêu.
3. **Mời bạn học & RSVP qua Deep Link:** Gửi lời mời qua email hoặc sao chép liên kết `lockin://invite/<token>` / HTTPS redirect, cho phép người được mời nhận hoặc từ chối.
4. **Nhắc nhở cục bộ (`expo-notifications`):** Tự động lên lịch thông báo trước giờ học, hỗ trợ tắt nhắc theo từng buổi hoặc tắt toàn cục.
5. **Điểm danh (Check-in) & trạng thái chung:** Mở cửa sổ điểm danh đồng bộ theo `X-Server-Time` (tránh lệch đồng hồ thiết bị), hiển thị trạng thái Đúng giờ / Trễ / Rời sớm cho tất cả thành viên.
6. **Tự báo kết quả & Lịch sử:** Ghi nhận kết quả cuối buổi (Học xong / Chưa xong) và tra cứu lịch sử có lọc và phân trang con trỏ (cursor pagination).
7. **Khả năng chịu lỗi di động:** Banner offline qua NetInfo, retry giữ nguyên `Idempotency-Key`, và thông báo trạng thái chờ khi backend đang cold start.

## 3. Phân phối, User Testing & Giám sát

- **Phân phối:** Cập nhật Landing Page, thiết kế Poster A0 (PDF) kèm mã QR tải APK trực tiếp.
- **User Testing (đang thực hiện):** Thu thập phản hồi từ tối thiểu 5 người dùng ngoài nhóm thông qua bộ kịch bản tác vụ thực tế trên thiết bị Android cá nhân và [Google Form khảo sát](https://docs.google.com/forms/d/e/1FAIpQLSeymKfYuWzOMaqU557EviiTlY2Ij6vxWmzIYd8Z4J3fXWtKWQ/viewform).
- **Giám sát vận hành:** Tích hợp Sentry trên `lockin-backend` (lọc ẩn token lời mời thành `[REDACTED]`) để theo dõi tỷ lệ lỗi API, ngoại lệ và thời gian phản hồi.

## 4. Hướng phát triển sau v1.0.0

- **Trợ lý Chatbot AI & Ghi chú buổi học:** Tích hợp chatbot AI ngay trong màn hình buổi học để ghi chú nhanh, hỏi đáp kiến thức, tóm tắt trọng tâm cuối buổi và lưu thành kho ôn tập theo lịch sử.
- **Tối ưu trải nghiệm đăng nhập & hiệu năng:** Cân nhắc bổ sung đăng nhập nhanh (Google/mật khẩu) song song OTP và nâng cấp gói hosting để loại bỏ hoàn toàn cold start.
- **Đẩy thông báo từ xa (Remote Push / FCM):** Thông báo tức thì khi bạn học nhận lời mời hoặc điểm danh.
