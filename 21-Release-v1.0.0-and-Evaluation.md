# 21. Release v1.0.0 & Đánh giá sản phẩm (Assignment 3)

> Cập nhật: 24/12/2026 · Nhóm `L02_4everYung` (CO3043 - Mobile Application Development, HCMUT)

## 1. Thông tin bản phát hành (Release v1.0.0 & Bản vá v1.0.1)

- **Ứng dụng Android (`v1.0.0`):** `LockIn.apk` tương thích Android 13+ (API Level 33+, đã kiểm tra tương thích ngược trên Android 12 ở `P03`).
  - Release tag: [Lockin-FE v1.0.0](https://github.com/Lockin-4everyung/Lockin-FE/releases/tag/v1.0.0)
  - Direct APK download: [LockIn.apk](https://github.com/Lockin-4everyung/Lockin-FE/releases/latest/download/LockIn.apk)
  - Mobile CI: [GitHub Actions Mobile CI](https://github.com/Lockin-4everyung/Lockin-FE/actions/runs/51539244526) (**7/7 test suites, 41/41 tests passed** + `eslint` + `tsc --noEmit`).
- **Backend Production (`v1.0.0`):**
  - Release tag: [lockin-backend v1.0.0](https://github.com/Lockin-4everyung/lockin-backend/releases/tag/v1.0.0)
  - Base URL: `https://lockin-backend-mgme.onrender.com`
  - Swagger / OpenAPI 3.0: [https://lockin-backend-mgme.onrender.com/api/docs](https://lockin-backend-mgme.onrender.com/api/docs)
  - Hạ tầng: Render Web Service (Singapore, Docker Node.js 22) + Supabase PostgreSQL 17 (IPv4 Pooler) + Mailjet Send API v3.1 (HTTPS :443) + Sentry Cloud (`lockin-26.sentry.io`) + Cron-job.org keep-alive (`/health/live` mỗi 10 phút).
- **Landing Page & Poster A0:**
  - Landing Page: [https://lockin-4everyung.github.io/lockin-landing-page/](https://lockin-4everyung.github.io/lockin-landing-page/)
  - Poster ISO A0 (PDF): [LockIn_A0_Poster.pdf (Google Drive)](https://drive.google.com/file/d/1mL_gDE903sldg2ds9lq7CARZ9D3tbF-W/view?usp=sharing)

## 2. Kết quả User Testing thực tế (22–23/12/2026, N = 5 người dùng ngoài nhóm)

Thu thập từ **5 phiên kiểm thử hợp lệ** (`P02`–`P06` trên Oppo Reno 11F 5G, Samsung A11, Xiaomi 15T Pro, Samsung A51, Oppo Reno 10 Pro+; đã lọc 1 phản hồi spam không hợp lệ):
- **Tỷ lệ hoàn thành 6 tác vụ (`T1`–`T6`):** **30/30 lượt (100%)** — 24 dễ dàng, 6 hơi vướng (chủ yếu ở `T2`–`T3` do email rơi Spam hoặc thao tác lấy link qua email).
- **Điểm trung bình (thang 1–5):** Usability **4,30/5** · Reliability **4,60/5** (0 crash) · Usefulness **4,00/5** · Satisfaction **4,00/5**.
- Bằng chứng: [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSeymKfYuWzOMaqU557EviiTlY2Ij6vxWmzIYd8Z4J3fXWtKWQ/viewform) · [Thư mục Drive `MobileAppp`](https://drive.google.com/drive/folders/1Cf6MeFAtNHUrylF5VjWRe4waSCYhXzD7).

## 3. Giám sát ứng dụng (Sentry & Supabase SQL, 07/12–24/12/2026)

- **Sentry (`lockin-26.sentry.io`, 30D):** **0 lỗi chưa xử lý (`Sample Count: 0`)**, **Crash Free Rate = 100%** trên mọi release (`7894039dde50`, `33d301f98d69`, `93cc515ce2cd`), **~251.000 spans** hoạt động.
- **Supabase PostgreSQL (`usage-metrics-queries.sql`):**
  - `11` tài khoản, `22` buổi tạo mới (`19` kết thúc, `3` hủy, `3` đổi lịch; thời lượng TB `112,7 phút`).
  - `21` lời mời hợp lệ -> `7` nhận (`33,3%`), `2` từ chối, `12` hết hạn (tỷ lệ phản hồi `42,9%`, trung vị `3,1 phút`).
  - Điểm danh: `18/26` lượt (`69,2%`), gồm `17` đúng giờ (`65,4%`) và `1` trễ.
  - Tự báo kết quả: `12/26` lượt (`46,2%`: `7` Học xong, `5` Rời sớm).
  - Người dùng quay lại (`>= 2` buổi): `7/9` (`77,8%`, TB `3,22` buổi/người).
  - Mail Outbox: `61/62` email gửi thành công (`98,4%`), `0` pending, độ trễ TB `1,57 giây`.
  - Command Idempotency: `71/71` lệnh ghi (`100%`) trả về mã `2xx`.
- Thư mục bằng chứng: [Google Drive `Monitoring-Evidence`](https://drive.google.com/drive/folders/1fqgP4Zy8EokjHHTTlLeBLdD8ZOAClSef?usp=sharing).

## 4. Cải tiến sau đánh giá (v1.0.1) & Issue Tracker

- **Đã sửa & kiểm chứng (`v1.0.1`):** [Lockin-FE#1](https://github.com/Lockin-4everyung/Lockin-FE/issues/1) (lỗi nháy mất/hiện dòng thành viên khi nhận lời mời từ `P02`) đã sửa bằng hàm `participantEntries()` chuẩn hóa khóa `membershipId` + `keepPreviousData` + unit test, hợp nhất vào `main` qua [PR #5](https://github.com/Lockin-4everyung/Lockin-FE/pull/5) (`743efcb`, Mobile CI pass 41/41 tests trong 37s).
- **Vấn đề tồn đọng & Lộ trình theo dõi công khai:**
  - [Lockin-FE#2](https://github.com/Lockin-4everyung/Lockin-FE/issues/2) (Ưu tiên cao): Nổi bật hộp thư lời mời trong app & push notification (FCM) để giảm tỷ lệ lời mời hết hạn (`12/21`).
  - [Lockin-FE#3](https://github.com/Lockin-4everyung/Lockin-FE/issues/3) (Ưu tiên cao): Tên miền gửi mail riêng (SPF/DKIM/DMARC) tránh Spam (`P02`, `P06`) và hướng dẫn tắt tối ưu pin Android OEM (`P06`).
  - [Lockin-FE#4](https://github.com/Lockin-4everyung/Lockin-FE/issues/4) (Lộ trình): Tùy biến hình nền cá nhân (`P02`, `P05`), tích hợp **Trợ lý Chatbot AI & Ghi chú buổi học** lưu gắn vào tab Lịch sử, và cân nhắc chế độ học nhóm mở rộng.
