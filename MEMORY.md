# MEMORY.md — BỘ NHỚ BỀN VỮNG & KIẾN TRÚC HỆ THỐNG

> **Cập nhật lần cuối:** 01/12/2026  
> **Hồ sơ đầy đủ dùng cho AI mới:** Xem [USER_CONTEXT_PROFILE.md](USER_CONTEXT_PROFILE.md)

---

## 1. HỒ SƠ NGƯỜI DÙNG & NGỮ CẢNH NGHIỆP VỤ
- **Chủ sở hữu:** Nguyễn Việt Hiếu (`Hiếu nè` – SĐT/Zalo: `0933464456`, nhóm tuổi > 35).
- **Chức vụ & Đơn vị:** Trưởng phòng Khách hàng – **Agribank Chi nhánh Tân Trụ Đông Long An** (thuộc **Agribank Chi nhánh Đông Long An**, mã chi nhánh **6602**).
- **Địa bàn:** Huyện Tân Trụ (cũ) / xã Tân Trụ, tỉnh Tây Ninh (Long An cũ); phối hợp báo cáo cho Agribank Đông Long An và Thủ Thừa Đông Long An.
- **Nhân sự Phòng Khách hàng (ghi nhận từ `quan_ly_tin_dung` / `Tong_Chi_Tieu_2026`):**
  - Trưởng phòng: Nguyễn Việt Hiếu.
  - Phó phòng: Đỗ Đức Long (phụ trách Nguyễn Hồng Cúc, Nguyễn Trường Huy), Cao Thị Thanh Hạc (phụ trách Huỳnh Đỗ Thanh Trinh, Nguyễn Thị Thúy Ái, Phan Thị Bích Trâm).
- **Nguồn dữ liệu Core Banking IPCAS:**
  - `6602_ln01_*.csv`: Sao kê dư nợ cho vay.
  - `ts01` / `lncl01`: Sao kê tài sản bảo đảm (TSBĐ).
  - `lnpd01`: Sao kê nợ quá hạn; `lnaq30`: Nợ cơ cấu lại thời hạn trả nợ; `lnaq37`: Trích lập dự phòng rủi ro (DPRR); `lnaq49`: Phân loại nợ theo CIC; `lnaq12`: Dư nợ thẻ tín dụng.
  - `dp01` / `dp04`: Tiền gửi / tài khoản số đẹp; `kh04`: Khách hàng; `bc_ba`: Bảo hiểm Bảo An Tín Dụng (ABIC); `FTPLN` / `FTPDP`: Lãi suất FTP/NIM; `msit49` / `msit80`: Báo cáo chỉ tiêu; `TK 235`: Tài khoản hộ kinh doanh thu hộ/chi hộ.
- **Quy tắc tính toán tín dụng cốt lõi:**
  - Tổng dư nợ chi nhánh phải gộp `ln01` + `lnaq12` (thẻ tín dụng).
  - Phân loại nợ thận trọng: Lấy nhóm nợ **cao nhất** giữa các nguồn (QC910, NĐ156, CIC, nợ cơ cấu theo số lần cơ cấu gốc/lãi & kỳ hạn).
  - Trích lập DPRR: Nhóm 2 (5%), Nhóm 3 (20%), Nhóm 4 (50%), Nhóm 5 (100%). Gom nhiều TSBĐ của cùng 1 KH theo 1 số tiền vay để tránh nhân đôi dư nợ. Khấu trừ TSBĐ mặc định: Đất nông nghiệp 10%, Đất ở 20%, Khác 5% (Kế hoạch 2027 mẫu 09.11: 15% đồng loạt).
  - Không bịa số liệu khống vào ô thiếu thông tin; giữ nguyên 100% mẫu biểu gốc của Hội sở/chi nhánh.

---

## 2. KIẾN TRÚC WORKSPACE (`C:\Users\PC\.gemini\antigravity\scratch`)

Workspace hiện gồm **14 thư mục dự án** và **~441 file script/tài liệu xử lý dữ liệu** ở thư mục gốc (`392 .py`, `17 .ps1`, `7 .docx`, `7 .bas`, `6 .xlsx`, `3 .csv`, `3 .json`, `2 .pdf`, `2 .txt`, `1 .xlsm`, `1 .png`):

| Nhóm | Thư mục dự án | Tech Stack chính | Mô tả ngắn |
| :--- | :--- | :--- | :--- |
| **Web / MIS** | `quan_ly_tin_dung/` | FastAPI + SQLite + HTML/JS | Hệ thống quản lý công việc CBTD & KPI (RBAC theo phòng) |
| **Web / Design** | `agribank-web-design-system/` | Pure HTML5 + CSS3 + Vanilla JS | Chuẩn giao diện SSO/Dashboard Agribank ĐLA (`SKILL.md` kèm theo) |
| **Desktop / OCR** | `trac_nghiem_assistant/` | Python + OCR + SQLite + `.exe` | Tiện ích nổi hỗ trợ đọc & tra cứu câu hỏi trắc nghiệm web |
| **Desktop / App** | `insurance_reporting_app/` | Python + Openpyxl + PyInstaller | Phần mềm tra soát bảo hiểm ABIC & tính hoa hồng CBTD (`.exe`) |
| **Web / Risk** | `risk-rating-app/` | React + Vite + Python | Phần mềm chấm điểm xếp hạng rủi ro (QĐ 4343 / 2133) |
| **Excel VBA** | `ra_soat_trich_lap_hang_ngay/` | Excel VBA (`.xlsm`) + Python audit | Công cụ rà soát & trích lập DPRR hàng ngày (63 hàm, 2 form) |
| **Excel VBA** | `bao_cao_tk235/` | Excel VBA (`.xlsm`) + Python | Lọc & tổng hợp sao kê TK hộ kinh doanh 235 |
| **Báo cáo Excel** | `ke_hoach_trich_lap_dprr_2027/` | Python (`openpyxl`) | Lập kế hoạch trích lập DPRR 2027 giữ nguyên mẫu 09.11 TSC (15%) |
| **Báo cáo Excel/Word** | `agribank_sang_kien_2026/` | Python (`openpyxl`, `python-docx`) | Báo cáo sáng kiến 2026, 7 chỉ tiêu Thủ Thừa ĐLA, Bình dân học vụ số |
| **Báo cáo / Thị trường** | `tech_market_analysis/` | Python (`openpyxl`) | Báo cáo thị trường công nghệ 2024–2030 kèm dashboard/chart |
| **Văn bản / Thi viết** | `bai_thi_xay_dung_dang/` | Python (`python-docx`) | Tạo tác phẩm dự thi Xây dựng Đảng 2026 (bản công đoàn viên / <35t) |
| **AI Bot / Remote** | `telegram-remote-commander/` | Python (`pyTelegramBotAPI`) | Điều khiển máy tính & tìm kiếm file từ xa qua Telegram (`.env`) |
| **AI Bot / Zalo** | `zalo-ai-autoresponder/` | Node.js (Playwright, Express) + Gemini | Auto-reply Zalo cá nhân (tư vấn Agribank, khóa chat nhóm, không xưng giới tính) |
| **Backend / Tools** | `webhook_service/` | Python + VBA `.bas` | Dịch vụ webhook, script phân tích/trích xuất VBA (`modBaoCaoGiamLai.bas`, v.v.) |

---

## 3. QUY ƯỚC ĐẶT TÊN, ĐỊNH DẠNG & THƯ VIỆN ĐANG DÙNG

- **Quy chuẩn Giao diện & Tài liệu:**
  - **Font chữ:** 100% `Times New Roman` (tất cả bảng biểu, báo cáo, giao diện và nút bấm Macro).
  - **Nút bấm Macro (Excel VBA):** Nền màu **Tím** (`#7030A0` / `RGB(112, 48, 160)`), chữ màu **Trắng** (`#FFFFFF`), font `Times New Roman`, **chiều dài nút vừa với chữ** (không kéo quá dài).
  - **Kích thước cột & dòng báo cáo:** Chiều rộng cột và chiều cao dòng căn **vừa đủ với nội dung chữ**, gọn gàng, dùng `WrapText` cho nội dung dài, không để tràn quá dài.
  - **Bảng màu Agribank báo cáo/tool:** Header đỏ sẫm `#800000` (CẤM đỏ tươi), điểm nhấn xanh lá `#006837`, ô nhập tay vàng nhạt `#FFF2CC`, dòng tổng xám nhạt `#F2F2F2`. Chữ ký: `Tác giả: Hiếu nè - 0933464456`.
  - **Định dạng số liệu:** Tiền tệ VND `#,##0` (không thập phân); Lãi suất/Tỷ lệ/Diện tích 2 số thập phân (`0.00%` / `#,##0.00`); Mã KH 9 chữ số dạng Text (`000000000`); Ngày `DD/MM/YYYY`.
- **Thư viện & Công cụ chuẩn:**
  - *Python:* `pandas`, `openpyxl`, `python-docx`, `fastapi`, `uvicorn`, `pydantic`, `pyTelegramBotAPI`, `python-dotenv`, `Pillow`, `requests`, `PyInstaller`.
  - *Node.js:* `playwright`, `express`.
  - *VBA:* `Scripting.Dictionary`, `Application.FileDialog(msoFileDialogFilePicker)`, tương thích công thức từ **Excel 2010** trở lên.
- **Quy ước đặt tên & Lưu trữ:**
  - Dự án phần mềm bắt buộc có đủ 6 file: `PRD.md`, `ARCHITECTURE.md`, `DESIGN.md`, `RULES.md`, `TASKS.md`, `PROGRESS.md`.
  - File `.bas` / `.xlsm` không chứa tiếng Việt có dấu trực tiếp trong mã VBA; script kiểm tra đặt tên rõ theo tác vụ (`analyze_*.py`, `verify_*.py`, `generate_*.py`, `fix_*.py`).

---

## 4. NHẬT KÝ CÁC THAY ĐỔI & QUYẾT ĐỊNH QUAN TRỌNG

- **2026-11-13:** Thiết lập quy trình chuẩn 6-File Workflow & Zero-Guessing Policy vào plugin toàn cục `software-development-workflow` (`AGENTS.md` và skill `setup-software-specs`).
- **2026-11-27:** Hoàn tất khảo sát `agribankdonglongan.com/sso/` và chuẩn hóa skill `agribank-web-design-system`; hoàn thiện báo cáo kế hoạch DPRR 2027 chuẩn mẫu 09.11 TSC (`15%` khấu trừ TSBĐ); khôi phục daemon `zalo-ai-autoresponder` trên port `3000`.
- **2026-11-30:** Vận hành ổn định `telegram-remote-commander` kết nối trực tiếp ổ `I:\` tìm file phân công/chỉ tiêu phòng Khách hàng.
- **2026-12-01 (Sáng):**
  - Tổng hợp toàn bộ lịch sử 67 phiên làm việc thành hồ sơ ngữ cảnh tại [USER_CONTEXT_PROFILE.md](USER_CONTEXT_PROFILE.md).
  - Cập nhật quy chuẩn thiết kế mới vào bộ nhớ toàn cục (`AGENTS.md`, `setup-software-specs/SKILL.md`): **Nút bấm Macro nền tím (`#7030A0`), chữ trắng (`#FFFFFF`), chiều dài vừa chữ; 100% font `Times New Roman`; chiều rộng/dài cột & dòng báo cáo vừa đủ chữ không tràn**.
  - Khởi tạo hệ thống Persistent Memory tại thư mục gốc workspace gồm `AGENT.md`, `.cursorrules`, `MEMORY.md`, `TODO.md`.
