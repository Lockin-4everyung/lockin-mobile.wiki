# LockIn - Tài liệu dự án (Assignment 1, 2 & 3)

> Cập nhật 24/12/2026 · **LockIn v1.0.0 đã phát hành trên Android 13+ (API 33+)** · Đã hoàn tất kiểm thử 5 người dùng ngoài nhóm (`P02`-`P06`), giám sát Sentry + Supabase SQL và hợp nhất bản vá `v1.0.1` (`Lockin-FE#5`).

**Product direction:** lời hẹn tự học với 1-3 bạn quen -> giờ rõ -> RSVP -> nhắc cục bộ -> điểm danh (check-in) -> tự báo kết quả (outcome) và lưu lịch sử cá nhân.

## Bản phát hành v1.0.0 & Deliverables Assignment 3

| Hạng mục | Liên kết | Trạng thái |
|---|---|---|
| **Android APK (v1.0.0)** | [LockIn-FE Release v1.0.0](https://github.com/Lockin-4everyung/Lockin-FE/releases/tag/v1.0.0) ([Tải trực tiếp LockIn.apk](https://github.com/Lockin-4everyung/Lockin-FE/releases/latest/download/LockIn.apk)) | Đã phát hành |
| **Backend Production** | [https://lockin-backend-mgme.onrender.com](https://lockin-backend-mgme.onrender.com) · [Swagger API Docs](https://lockin-backend-mgme.onrender.com/api/docs) | Đang hoạt động |
| **Landing Page** | [https://lockin-4everyung.github.io/lockin-landing-page/](https://lockin-4everyung.github.io/lockin-landing-page/) | Public |
| **Poster giới thiệu A0 (PDF)** | [LockIn_A0_Poster.pdf (Google Drive - ISO A0)](https://drive.google.com/file/d/1mL_gDE903sldg2ds9lq7CARZ9D3tbF-W/view?usp=sharing) | Hoàn tất |
| **Figma Prototype & Behance** | [Figma LockIn_MobileApp](https://www.figma.com/design/7Vm0iAHHDj2LtIL7AGjpC7/LockIn_MobileApp) · [Behance Case Study](https://www.behance.net/gallery/258989129/LockIn-Mobile-App-UIUX-Case-Study) | Hoàn tất |
| **User Testing & Monitoring** | [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSeymKfYuWzOMaqU557EviiTlY2Ij6vxWmzIYd8Z4J3fXWtKWQ/viewform) · [Thư mục Drive `MobileAppp`](https://drive.google.com/drive/folders/1Cf6MeFAtNHUrylF5VjWRe4waSCYhXzD7) · [Thư mục `Monitoring-Evidence`](https://drive.google.com/drive/folders/1fqgP4Zy8EokjHHTTlLeBLdD8ZOAClSef?usp=sharing) | Hoàn tất (N=5) |
| **Tổng quan Release & Đánh giá** | [21 Release v1.0.0 & Evaluation](21-Release-v1.0.0-and-Evaluation) | Đã cập nhật |

### Các kho mã nguồn trong Organization

- [Lockin-FE](https://github.com/Lockin-4everyung/Lockin-FE): Ứng dụng di động Android (Expo SDK 58 / React Native 0.88 / TypeScript).
- [lockin-backend](https://github.com/Lockin-4everyung/lockin-backend): REST API Backend (NestJS 11 / Prisma 6 / Supabase PostgreSQL 17 / Mailjet HTTPS / Sentry).
- [lockin-landing-page](https://github.com/Lockin-4everyung/lockin-landing-page): Trang giới thiệu sản phẩm và hướng dẫn cài đặt APK (GitHub Pages).
- [lockin-mobile](https://github.com/Lockin-4everyung/lockin-mobile): Tài liệu kiến trúc, hợp đồng API và GitHub Wiki dự án.

## Mục lục Assignment 1 & 2 (Product Discovery & Design)

| Yêu cầu | Trang |
|---|---|
| 2.1 Project Direction | [Problem, users, context và hướng đi](01-Project-Direction) |
| 2.2 Mobile Product Rationale | [Task, capabilities, constraints và alternatives](02-Mobile-Product-Rationale) |
| 2.3 Critical Assumptions | [A1–A8, riskiest assumption H1](03-Critical-Assumptions) |
| 2.4 Evidence Plan | [Câu hỏi, chọn mẫu, method và decision rules](04-Evidence-Plan) |
| 2.5 User / Market Research | [19 phản hồi (cập nhật 10/11/2026), findings, contradictions và limitations](05-User-Market-Research) |
| 2.6 Existing Solutions & Alternatives | [6 dịch vụ và một workflow offline, lessons](06-Existing-Solutions-Alternatives) |
| 2.7 Evidence Evaluation & Product Decisions | [Decision theo assumption và thay đổi scope](07-Evidence-Evaluation-Product-Decisions) |
| 2.8 Business Canvas | [Canvas 3×3 và quan hệ các ô](08-Business-Canvas) |
| 2.9 Impact–Effort Matrix & MVP Scope | [Core path, scope, effort và exclusions](09-MVP-Scope-Impact-Effort) |
| 2.10 User Stories | [10 stories và acceptance criteria](10-User-Stories) |
| 2.11 Critical User Flows | [Hai sơ đồ Mermaid có failure paths](11-Critical-User-Flows) |
| 2.12 Project Foundation & Project Plan | [Organization, roles, milestones, backlog và tiến độ](13-Project-Foundation-Plan) |
| Required traceability | [Evidence → Need → Requirement → Story → Feature → Flow → Task](14-Traceability-Matrix) |
| Submission / rubric | [Checklist và phần chưa hoàn tất](15-Submission-Checklist) |

## Evidence và tài liệu hỗ trợ

- [Evidence Register: nguồn, evidence ID và giới hạn](16-Evidence-Register).
- [Research summary ẩn danh](Survey-Summary) và [aggregate JSON](Survey-Aggregates).
- [References và trạng thái nghiên cứu](12-Research-Review-References).
- [Product rules / metric definitions](17-Product-Rules-Metrics).
- [Follow-up protocol và mẫu ghi chép trống](18-Research-Protocol).
- [Project Architecture: stack, modules, dữ liệu, quyền và đồng bộ](19-Project-Architecture).
- [Figma - LockIn_MobileApp](https://www.figma.com/design/7Vm0iAHHDj2LtIL7AGjpC7/LockIn_MobileApp), Hùng (Hungg101) phụ trách; bản prototype mới nhất (25/11/2026, sau usability test), bắt đầu từ page “Bắt đầu ở đây”.
- [Prototype Updates: thay đổi sau usability test](20-Prototype-Updates).

## Điểm truy cập và tình trạng thực tế

[Organization](https://github.com/Lockin-4everyung) · [Repository](https://github.com/Lockin-4everyung/lockin-mobile) · [GitHub Project](https://github.com/orgs/Lockin-4everyung/projects/1/views/1).

Project #1 có 24 issue (20 task kế hoạch trong `lockin-mobile` và 4 issue cải tiến hậu kiểm thử trong `Lockin-FE`) và [All Tasks table](https://github.com/orgs/Lockin-4everyung/projects/1/views/2); giữ trạng thái Backlog, Todo, In Progress, In Review, Done. Đến ngày **24/12/2026**, **19/20 task** trong `lockin-mobile` đã chuyển sang **Done** (chỉ còn `T-20` ở **In Progress** cho bước nộp báo cáo cuối kỳ), đồng thời issue bug `Lockin-FE#1` đã được sửa và đóng qua [PR #5](https://github.com/Lockin-4everyung/Lockin-FE/pull/5) (`v1.0.1`), còn 3 issue lộ trình (`Lockin-FE#2`–`#4`) nằm ở **Todo**. [GitHub Wiki](https://github.com/Lockin-4everyung/lockin-mobile/wiki) là bản xuất bản công khai. [Danh sách việc còn lại](15-Submission-Checklist).

Số liệu survey là retrospective self-report, không phải quan sát sản phẩm. HCMUT là bối cảnh theo ZIP, chưa xác minh affiliation từng người. Kế hoạch follow-up [P] không được đọc như kết quả đã có.
