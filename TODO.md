# TODO.md — THEO DÕI TIẾN ĐỘ WORKSPACE

> **Cập nhật lần cuối:** 01/12/2026

---

## [Đang làm]
- [ ] **Vận hành & quét QR duy trì phiên Zalo Auto-Responder** (`zalo-ai-autoresponder/`): Đăng nhập lại mã QR tại `http://localhost:3000` khi phiên Zalo Web hết hạn và kiểm tra luồng trả lời không phân biệt giới tính, khóa chat nhóm 100%.
- [ ] **Hoàn thiện đồng bộ & kiểm tra hệ thống Persistent Memory trong workspace**: Sử dụng bộ 4 file (`AGENT.md`, `.cursorrules`, `MEMORY.md`, `TODO.md`) + `USER_CONTEXT_PROFILE.md` xuyên suốt các phiên tiếp theo.
- [ ] **Rà soát & dọn dẹp các script tạm ở thư mục gốc (`scratch/*.py`, `*.ps1`)**: Phân loại các script lẻ từ các đợt xử lý sao kê tháng 10–11/2026 nếu cần đóng gói thành thư mục chuẩn theo dự án.

## [Sắp tới]
- [ ] **Tự động hóa học E-Learning Agribank trên Saba** (`elearning.agribank.com.vn/Saba/Web/Cloud`): Nghiên cứu luồng chuyển bài và hỗ trợ ôn tập (mới khởi tạo ý tưởng ở phiên `fc166b02`).
- [ ] **Chuẩn hóa 6 file đặc tả cho các dự án chưa có đủ bộ tài liệu**: Bổ sung `PRD.md` -> `PROGRESS.md` cho `quan_ly_tin_dung/`, `risk-rating-app/`, `bao_cao_tk235/`, `insurance_reporting_app/`, `trac_nghiem_assistant/` khi có đợt nâng cấp tiếp theo.
- [ ] **Áp dụng quy chuẩn nút Macro tím (`#7030A0`) & căn cột vừa chữ** khi chỉnh sửa hoặc tạo mới các tool `.xlsm` (DPRR hàng ngày, Báo cáo lãi suất/NIM, Dịch vụ CBTD, TK 235).
- [ ] **Bổ sung thông tin cá nhân còn thiếu vào `USER_CONTEXT_PROFILE.md`**: Mục tiêu dài hạn cá nhân, công cụ tự động hóa di động (nếu có), sở thích thể thao/kỹ thuật thủ công/thiết bị phần cứng.

## [Đã xong]
- [x] **Thiết lập hệ thống Persistent Memory & Rules tại workspace** (`AGENT.md`, `.cursorrules`, `MEMORY.md`, `TODO.md`, `USER_CONTEXT_PROFILE.md`) — *01/12/2026*.
- [x] **Cập nhật quy chuẩn nút bấm Macro tím chữ trắng & căn cột/dòng vừa chữ** vào cấu hình toàn cục (`AGENTS.md`, `setup-software-specs/SKILL.md`) — *01/12/2026*.
- [x] **Khảo sát & chuẩn hóa Agribank Web Design System** (`agribank-web-design-system/` + Skill `agribank-web-design-system`) — *27/11/2026*.
- [x] **Lập Kế hoạch Trích lập DPRR 2027 bản chuẩn gốc TSC 15%** (`ke_hoach_trich_lap_dprr_2027/`) — *27/11/2026*.
- [x] **Kết nối & vận hành Telegram Remote Commander** (`telegram-remote-commander/` — tìm và gửi file từ ổ `I:\` về điện thoại < 4s) — *30/11/2026*.
- [x] **Lập Báo cáo 7 chỉ tiêu Thủ Thừa ĐLA & Sáng kiến 2026** (`agribank_sang_kien_2026/`) — *17/11/2026*.
- [x] **Phân tích & lập HDSD phần mềm Rà soát trích lập DPRR hàng ngày v3** (`ra_soat_trich_lap_hang_ngay/`) — *11–12/2026*.
- [x] **Xây dựng các công cụ nghiệp vụ & AI đã bàn giao:** `quan_ly_tin_dung/`, `insurance_reporting_app/`, `risk-rating-app/`, `bao_cao_tk235/`, `trac_nghiem_assistant/`, `bai_thi_xay_dung_dang/`, `tech_market_analysis/`, `zalo-ai-autoresponder/`.
