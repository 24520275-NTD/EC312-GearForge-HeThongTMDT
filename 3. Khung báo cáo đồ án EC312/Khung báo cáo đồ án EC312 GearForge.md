# BÁO CÁO ĐỒ ÁN MÔN HỌC: THIẾT KẾ HỆ THỐNG THƯƠNG MẠI ĐIỆN TỬ (EC312)

> **Hướng dẫn sử dụng Khung Báo cáo (Master Outline — Đã chuẩn hóa theo Template Thầy Tín):**
> - Tài liệu này bám **đúng 100% thứ tự đề mục** của **Mẫu đồ án EC312** và **Rubric 100 điểm** (`0. Tài liệu tham khảo/Tài liệu gốc GitHub Thầy Tín/project-template.md` & `project-rubric.md`), đặc biệt chuẩn hóa lại **Chương 3 (`3.1` → `3.6`)** theo đúng luồng: *Activity/BPMN → Use Case tổng thể → Đặc tả Use Case → Class Diagram → Sequence Diagram → State Machine Diagram*.
> - Các thẻ `[Role X]` chỉ rõ thành viên phụ trách biên soạn từng mục để 4 thành viên làm song song không chồng chéo, sau đó Role 1 & Role 2 rà soát xuất bản `.docx` / `.pdf`.
> - Đã đồng bộ theo **hiện trạng mã nguồn & CSDL thực tế** (590 sản phẩm + 31 thuộc tính lọc `pa_*`, 5 bảng `wp_gf_*` có `wp_gf_rma_requests`, VNPay Sandbox 2.1.0 + WooCommerce Blocks Checkout `FIX-20`, và **AI Chatbot tư vấn cấu hình RAG** thuộc **In-scope**).

---

## TRANG BÌA (COVER PAGE)

- **Trường:** Đại học Công nghệ Thông tin (UIT) – ĐHQG TP.HCM
- **Khoa:** Hệ thống Thông tin
- **Môn học:** Thiết kế Hệ thống Thương mại điện tử (**EC312**)
- **Tên đề tài:** **Xây dựng Hệ thống Thương mại điện tử kinh doanh Laptop, PC và Phụ kiện – GearForge**
- **Giảng viên hướng dẫn:** ThS. Trình Trọng Tín
- **Nhóm thực hiện:** **Nhóm 7**
- **Ngày nộp:** *[dd/mm/yyyy]*

### BẢNG THÔNG TIN NHÓM & PHÂN CÔNG ĐỒ ÁN

| STT | Họ và tên | MSSV | Vai trò Scrum | Chức danh chuyên môn | Phân hệ phụ trách phân tích & thiết kế |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | **Trịnh Duy Long** | `24521021` | **Product Owner (PO)** | Nhóm trưởng / BA | **Ch.1, Ch.2**, Use Case tổng thể (`3.2`), **UC-01/UC-02** (Bộ lọc 31 thuộc tính & Compare Specs), Dữ liệu 590 SP, Pháp lý |
| 2 | **Ngô Trọng Đạt** | `24520275` | **Scrum Master (SM)** | System Architect / QA | Kiến trúc (`4.1`), Class tổng thể (`3.4`), State Machine (`3.6`), **UC-05** (RBAC/NĐ 13/2023/Blacklist), Kiểm thử 16 TC (`5.3`) |
| 3 | **Nguyễn Thanh Trí** | `24521838` | **Developer 1 (Dev 1)** | UI/UX & Frontend | Bộ Mockup Figma & Storefront Flagship (`4.3`), **UC-08** (Checkout & OMS Tracking), **AI Chatbot RAG**, Demo tích hợp (`5.2`) |
| 4 | **Lê Lưu Luân** | `24521027` | **Developer 2 (Dev 2)** | Backend, DB & Payment | ERD 5 bảng `wp_gf_*` & MySQL (`4.2`), **UC-10/UC-11/UC-12 & RMA** (Trả góp SV, VNPay 2.1.0, WC Blocks, S/N, PDF), 6 sơ đồ Draw.io |

---

## MỤC LỤC – DANH MỤC HÌNH ẢNH – DANH MỤC BẢNG BIỂU

*(Tự động cập nhật trong Microsoft Word khi xuất bản từ file `.docx`)*

---

## CHƯƠNG 1: GIỚI THIỆU (INTRODUCTION) *(Role 1 – PO chủ trì)*

### 1.1. Lý do chọn đề tài & Tầm nhìn chiến lược (GearForge)
- Bối cảnh nhu cầu mua sắm Laptop, PC và Phụ kiện công nghệ của sinh viên tại Khu đô thị ĐHQG TP.HCM (UIT, Bách Khoa, KHTN, Kinh tế – Luật).
- Nỗi đau thực tế: Ngân sách ban đầu hạn hẹp, khó so sánh/lọc thông số phần cứng chuyên sâu, quy trình trả góp truyền thống rườm rà và thiếu minh bạch về bảo hành theo số Serial.
- **Tầm nhìn chiến lược (Vision Statement):** Xây dựng hệ thống TMĐT B2C **GearForge** giải quyết trọn vẹn bài toán chọn máy – tài chính – hậu mãi cho sinh viên thông qua bộ lọc 31 thuộc tính kỹ thuật, công cụ so sánh cấu hình, **AI Chatbot tư vấn cấu hình (RAG)** và giải pháp trả góp sinh viên 3–6–12 tháng an toàn pháp lý.

### 1.2. Mục tiêu nghiên cứu
- **Mục tiêu tổng quát:** Nghiên cứu, phân tích, thiết kế và triển khai thử nghiệm hệ thống TMĐT B2C kinh doanh thiết bị máy tính đáp ứng chuẩn nghiệp vụ, bảo mật, khả năng mở rộng và trải nghiệm người dùng hiện đại.
- **Mục tiêu cụ thể (Mức độ Cơ bản & Ứng dụng):**
  - Hoàn thiện bộ mô hình phân tích thiết kế hướng đối tượng đúng chuẩn (Activity/BPMN, Use Case, Đặc tả UC, Class, Sequence, State Machine, ERD) và Kiến trúc Layered + Microkernel.
  - Triển khai Demo chạy thực tế trên nền tảng **WordPress/WooCommerce 9.4 (HPOS + Blocks Checkout)** kết hợp **Custom Plugin (`gearforge-core`)** và **Flagship SPA (`gearforge-child`)** với **590 sản phẩm sạch dữ liệu**, **31 taxonomy lọc `pa_*`**, Compare Specs, Trả góp sinh viên duyệt 2 lớp, **VNPay Sandbox 2.1.0** + Sandbox 3DS (MoMo/Fundiin), gắn S/N, **quy trình Đổi trả/Bảo hành RMA** và Hóa đơn PDF mẫu.
- **Mục tiêu đổi mới sáng tạo (Mức độ Nâng cao – 10% Rubric):**
  - Tích hợp **AI Chatbot tư vấn cấu hình sử dụng kỹ thuật RAG (Retrieval-Augmented Generation)** tra cứu trực tiếp danh mục 590 sản phẩm theo ngành học, ngân sách và phần mềm (PyTorch, SolidWorks, Figma), kèm kiểm soát chủ đề (off-topic guardrails).

### 1.3. Đối tượng khách hàng (Target Persona) & Phạm vi hệ thống
- **Chân dung khách hàng:** Sinh viên 18–24 tuổi tại ĐHQG TP.HCM, hành vi so sánh kỹ CPU/GPU/RAM/SSD/màn hình và kỳ hạn trả góp, truy cập đa thiết bị (Desktop & Mobile).
- **Phạm vi In-scope (MVP đã triển khai):**
  - Danh mục **590 SP** (244 Laptop, 106 PC, 90 Linh kiện, 150 Gear) + **31 thuộc tính lọc `pa_*`** phân theo danh mục & loại con (`CPU/RAM/VGA`, `Bàn phím/Chuột/Lót chuột`).
  - **Compare Specs** đối chiếu 2–3 máy; **AI Chatbot tư vấn cấu hình RAG** tích hợp thẳng trên Storefront.
  - Module tính & đăng ký **Trả góp SV** (3–6–12 tháng, email `.edu.vn`, upload CCCD/Thẻ SV mã hóa AES-256-CBC ngoài webroot, duyệt 2 lớp tuần tự).
  - Thanh toán **VNPay Sandbox 2.1.0** (Return/IPN/QueryDR) + **Sandbox 3DS** (MoMo/Fundiin) hỗ trợ **WooCommerce Blocks Checkout (`FIX-20`)**.
  - **OMS 7 chặng**, quản lý **Serial Number (S/N)** xuất kho (miễn S/N cho Gear/Linh kiện phụ), **Đổi trả/Bảo hành RMA (`wp_gf_rma_requests`)** và **Hóa đơn PDF mẫu** chuẩn T-VAN.
- **Phạm vi Out-of-scope (Lộ trình giai đoạn sau):** Thu cũ đổi mới (Trade-in) định giá bằng AI; công cụ Build PC tự kiểm tra tương thích nguồn/main/case; eKYC AI OCR tự động và kết nối API Hóa đơn điện tử T-VAN thời gian thực với Tổng cục Thuế.

### 1.4. Cấu trúc báo cáo
- Tóm tắt ngắn gọn nội dung từ Chương 1 đến Chương 7 và Phụ lục.

---

## CHƯƠNG 2: PHÂN TÍCH YÊU CẦU (REQUIREMENT ANALYSIS) *(Role 1 chủ trì, Role 2 & 4 hỗ trợ)*

### 2.1. Mô tả bài toán (Problem Statement) & Chỉ số đo lường (KPIs)
- Trình bày bài toán vận hành B2C và bộ **KPIs giai đoạn thử nghiệm 3 tháng đầu**:
  - 150 giao dịch thành công (30–40% đơn Laptop/PC trả góp).
  - AOV Laptop/PC ≥ 10.000.000 VNĐ; AOV toàn sàn ~3.500.000 VNĐ.
  - Conversion Rate mục tiêu 1.5% (~10.000 lượt truy cập chất lượng).

### 2.2. Khảo sát nhu cầu thực tế sinh viên ĐHQG TP.HCM *(Role 1)*
- Mô tả đối tượng, cỡ mẫu khảo sát (`N >= ...` sinh viên từ `3. Khung báo cáo đồ án EC312/Mẫu bảng hỏi khảo sát sinh viên ĐHQG.md`).
- Biểu đồ thống kê & Nhận xét rút ra làm căn cứ thiết kế Bộ lọc 31 thuộc tính, Compare Specs, AI Chatbot và Trả góp 3–6–12 tháng.

### 2.3. Yêu cầu Chức năng (Functional Requirements)
- Bảng chuẩn `FR-01` đến `FR-12` (bao gồm `FR-11: Đổi trả/Bảo hành RMA` và `FR-12: AI Chatbot tư vấn cấu hình RAG`), đồng bộ với `2. Quy ước và Sơ đồ UML/Từ điển thuật ngữ và Ma trận Fit-Gap.md`.

### 2.4. Yêu cầu Phi chức năng (Non-functional Requirements)
- Bảng chuẩn `NFR-01` đến `NFR-06`: Performance (< 3s), Security (NĐ 13/2023, AES-256-CBC + HMAC-SHA256, CSP sandbox PDF), Anti-Fraud (3DS, Rate Limit, Brute-force OTP, Blacklist `CCCD_HASH/USER/PHONE/IP`, S/N), Responsive Mobile/Desktop, Maintainability, Availability.

### 2.5. Chiến lược Kỹ thuật, Phân tích Fit-Gap (Buy/Customize), TCO & Pháp lý Việt Nam
- **Quyết định Buy/Customize trên WooCommerce vs Build from Scratch.**
- **Ma trận Fit-Gap (`gap-analysis.md`):** Tách bạch **70%–80% Out-of-the-box** của WooCommerce và **20%–30% GAPs Customize** (Bộ lọc 31 `pa_*` + Compare Specs, Trả góp SV + mã hóa AES-256, VNPay 2.1.0 + WC Blocks + 3DS, Duyệt 2 lớp, Gắn S/N, RMA, Hóa đơn PDF mẫu, AI Chatbot RAG).
- **Bảng tính TCO 3 năm:** Năm 1 (36 triệu) → Năm 2 (66 triệu) → Năm 3 (100 triệu VNĐ), tách bạch phí MDR 1.5%–2.5%.
- **Pháp lý Việt Nam:** NĐ 52/2013 & NĐ 85/2021 (TMĐT), NĐ 13/2023/NĐ-CP (Bảo vệ dữ liệu cá nhân, Consent Banner), NĐ 123/2020/NĐ-CP (Hóa đơn điện tử T-VAN VAT 8%–10%).

---

## CHƯƠNG 3: MÔ HÌNH HÓA HỆ THỐNG (SYSTEM MODELING) *(Chuẩn thứ tự `3.1` → `3.6` theo Template Thầy Tín — Trọng tâm 25% Rubric)*

### 3.1. Biểu đồ Hoạt động / BPMN (Activity Diagram / BPMN)
- **3.1.1. Quy trình nghiệp vụ tổng thể End-to-End** *(Role 1 + Role 2)*: Khám phá/Lọc/AI Tư vấn → Giỏ hàng & Checkout → Thanh toán thẳng hoặc Trả góp duyệt 2 lớp → Gán S/N & Giao KTX 2 giờ → Hóa đơn PDF & RMA.
- **3.1.2. Activity Diagram Phân hệ 1:** Tìm kiếm, lọc 31 thuộc tính & so sánh cấu hình (`UC-01`, `UC-02`) *(Role 1)*.
- **3.1.3. Activity Diagram Phân hệ 2:** Kiểm soát Rate Limit, Blacklist & phân quyền RBAC (`UC-05`) *(Role 2)*.
- **3.1.4. Activity Diagram Phân hệ 3:** Luồng Checkout (thanh toán thẳng vs trả góp kèm Consent NĐ 13/2023) & theo dõi OMS (`UC-08`) *(Role 3)*.
- **3.1.5. BPMN / Activity Diagram Phân hệ 4:** Trả góp SV duyệt 2 lớp → Thanh toán VNPay/3DS → Gán S/N → Hóa đơn PDF → Đổi trả RMA (`UC-10..UC-12`, tham chiếu `UC10_12_Installment_Activity_Role4.drawio/.png`) *(Role 4)*.

### 3.2. Biểu đồ Use Case Tổng thể (Use Case Diagram) *(Role 1 chủ trì)*
- Chèn sơ đồ Use Case tổng thể (`UC-01`..`UC-12` + `RMA` & `AI Advisor`), thể hiện rõ các quan hệ `<<include>>`, `<<extend>>` và Actor (`Guest`, `StudentCustomer`, `L1/L2 Reviewer`, `Warehouse Staff`, `Admin`, `VNPay/3DS Gateway`, `Gemini RAG API`).
- Bảng tổng quan mô tả 12 Use Cases + mapping phân công 4 thành viên.

### 3.3. Đặc tả Use Case (Use Case Specification) *(Bảng 8 mục chuẩn Template Thầy Tín + BDD `Given/When/Then`)*
- **3.3.1. Phân hệ 1 — `UC-01` / `UC-02`: Lọc 31 thuộc tính & So sánh cấu hình 2–3 Laptop/PC** *(Role 1 – Trịnh Duy Long)*.
- **3.3.2. Phân hệ 2 — `UC-05`: Xác thực, RBAC, Bảo mật NĐ 13/2023 & Chống gian lận** *(Role 2 – Ngô Trọng Đạt)*.
- **3.3.3. Phân hệ 3 — `UC-08`: Đặt hàng trực tuyến (WC Blocks Checkout) & Theo dõi OMS 7 chặng** *(Role 3 – Nguyễn Thanh Trí)*.
- **3.3.4. Phân hệ 4 — `UC-10`, `UC-11`, `UC-12` & `RMA`: Tính/Nộp hồ sơ Trả góp SV, Duyệt 2 lớp, VNPay Sandbox/3DS, Gán S/N, Hóa đơn PDF & Đổi trả RMA** *(Role 4 – Lê Lưu Luân)*.

> *Mỗi bảng đặc tả gồm đủ 8 mục chuẩn của Thầy: `Use Case ID`, `Use Case Name`, `Actors`, `Pre-conditions`, `Post-conditions`, `Main Flow`, `Alternate Flow`, `Exception Flow` + bổ sung `Business Rules` & `BDD Acceptance Criteria`.*

### 3.4. Biểu đồ Lớp (Class Diagram) *(Role 2 chủ trì tổng thể + Role 4 Backend)*
- **3.4.1. Class Diagram tổng thể toàn hệ thống** *(Role 2)* — khớp `Từ điển thuật ngữ và Ma trận Fit-Gap.md` (gồm `CartItem`, `Product`, `Order`, `RmaRequest`, `AiAdvisorService`...).
- **3.4.2. Class Diagram chi tiết Backend Plugin `gearforge-core`** *(Role 4 — chèn `ClassDiagram_Backend_Role4.drawio/.png 300%`)*.
- Giải thích rõ các mối quan hệ Association, Aggregation, Composition, Inheritance.

### 3.5. Biểu đồ Trình tự (Sequence Diagram)
- **3.5.1. Sequence Diagram `UC-02`: So sánh cấu hình Laptop/PC** *(Role 1)*.
- **3.5.2. Sequence Diagram `UC-05`: Kiểm tra RBAC, Rate Limit & Blacklist** *(Role 2)*.
- **3.5.3. Sequence Diagram `UC-08`: Đặt hàng Checkout & Truy vấn OMS** *(Role 3)*.
- **3.5.4. Sequence Diagram Phân hệ 4** *(Role 4 — chèn bộ 3 sơ đồ Draw.io 300%: `UC10_11_Installment_Sequence_Role4`, `UC12_Serial_Invoice_Sequence_Role4`, `RMA_Sequence_Role4`)*.

### 3.6. Biểu đồ Trạng thái (State Machine Diagram) *(Role 2 chủ trì)*
- **3.6.1. Vòng đời Đơn hàng (`OrderStatus`):** `CREATED` → `PENDING_PAYMENT` / `PENDING_INSTALLMENT_APPROVAL` → `PROCESSING` → `SERIAL_ASSIGNED` → `SHIPPING` → `DELIVERED` → `COMPLETED` / `CANCELLED` / `REFUNDED`.
- **3.6.2. Vòng đời Hồ sơ trả góp sinh viên (`InstallmentApplicationStatus`):** `DRAFT` → `PENDING_L1` → `PENDING_L2` → `APPROVED` → `ACTIVE_INSTALLMENT` → `CLOSED` / `REJECTED` / `BLACKLISTED`.
- **3.6.3. Vòng đời Yêu cầu đổi trả/bảo hành (`RmaRequestStatus`):** `REQUESTED` → `APPROVED` → `COMPLETED` / `REJECTED` *(đồng bộ bảng `wp_gf_rma_requests` của Role 4)*.

---

## CHƯƠNG 4: THIẾT KẾ HỆ THỐNG (SYSTEM DESIGN)

### 4.1. Kiến trúc Hệ thống (System Architecture) *(Role 2 – SM chủ trì)*
- Chèn **Sơ đồ Kiến trúc Layered + Microkernel (Plugin-based)** trên nền WordPress/WooCommerce 9.4 (HPOS + Blocks).
- Phân tích chi tiết từng tầng: Presentation (React Flagship SPA + WC Blocks Checkout), Security Middleware (`GF_RBAC`, `GF_Fraud_Guard`, Rate Limit), WooCommerce Core, Custom Plugin `gearforge-core` (Trả góp, VNPay 2.1.0, WC Blocks Integration, S/N, PDF, RMA, **`includes/filters/` 31 taxonomy `pa_*`**), AI Chatbot RAG Layer, Data & External Services.

### 4.2. Thiết kế Cơ sở dữ liệu (Database Design) *(Role 4 – Dev 2 chủ trì)*
- **4.2.1. Mô hình Thực thể Kết hợp (ERD):** Liên kết các bảng lõi WooCommerce (`wp_users`, `wp_posts`, `wp_wc_orders`, `wp_wc_order_items`) với **5 bảng mở rộng `wp_gf_*`** *(chèn `ERD_GearForge_Role4.drawio/.png 300%`)*.
- **4.2.2. Chuẩn hóa & Từ điển dữ liệu (Data Dictionary):** Chi tiết cột, kiểu dữ liệu, PK/FK, UNIQUE/INDEX của đủ **5 bảng**:
  1. `wp_gf_installment_plans`
  2. `wp_gf_installment_applications`
  3. `wp_gf_order_serials`
  4. `wp_gf_fraud_blacklist`
  5. **`wp_gf_rma_requests`** *(bảng mới quản lý yêu cầu đổi trả/bảo hành theo S/N & hoàn tiền)*

### 4.3. Thiết kế Giao diện & Trải nghiệm người dùng (UI/UX Design) *(Role 3 – Dev 1 chủ trì)*
- **4.3.1. Sơ đồ luồng người dùng (User Flow / Sitemap)** trên Desktop & Mobile.
- **4.3.2. Bộ Wireframe, Mockup Figma & Hệ thống Design (`DESIGN.md`):**
  1. Trang chủ Flagship GearForge (Hero cinematic, Deals Bento ảnh thật, Dòng máy chủ lực, Kệ sản phẩm 8 mẫu).
  2. Trang `/shop/` với **6 tab danh mục & bộ lọc chi tiết 31 thuộc tính + subtype**.
  3. Card sản phẩm 5 thông số & hiệu ứng **hover đổi góc ảnh sạch** (`.xg-angle-dots`).
  4. Bảng So sánh cấu hình 2–3 máy (`UC-02`) & Widget **AI Chatbot tư vấn RAG**.
  5. Giỏ hàng, **WooCommerce Blocks Checkout** (VNPay Sandbox + Sandbox 3DS MoMo/Fundiin) & **Consent Banner NĐ 13/2023**.
  6. Trang Theo dõi đơn hàng OMS 7 chặng (`/tra-cuu-don-hang/`), tải PDF hóa đơn & Admin WP (Duyệt 2 lớp, Gắn S/N, RMA, Cấu hình VNPay).

---

## CHƯƠNG 5: TRIỂN KHAI DEMO & KIỂM THỬ HỆ THỐNG *(Cả 4 Role cùng đóng góp)*

### 5.1. Môi trường Triển khai & Kiến trúc Mã nguồn *(Role 2 & Role 4)*
- Thông số Docker Compose / VPS (PHP 8.2, MySQL 8.0, WordPress, WooCommerce 9.4 HPOS + Blocks, Vite/React 18 + TypeScript, SSL).
- Cấu trúc thư mục chuẩn: `plugins/gearforge-core/` (kể cả `includes/filters/` đã chuẩn hóa từ Role 1), `themes/gearforge-child/flagship-src/`, `data/categories/` (590 SP đã làm sạch 6 lỗi dữ liệu).

### 5.2. Kết quả Demo các Chức năng Trọng tâm *(Ảnh chụp màn hình thực tế & Link Video)*
- **5.2.1.** Kho **590 sản phẩm sạch dữ liệu** (0 tên đối thủ, 0 trùng thuộc tính, 572/590 đa ảnh góc hover), **bộ lọc 31 thuộc tính `pa_*` theo loại con** & Bảng Compare Specs *(Role 1 + Role 3)*.
- **5.2.2.** **AI Chatbot tư vấn cấu hình RAG** (gợi ý máy từ kho 590 SP + guardrails ngoài phạm vi) *(Role 3)*.
- **5.2.3.** Đăng ký, xác thực `.edu.vn`, Phân quyền RBAC & Chặn Blacklist/Rate Limit *(Role 2)*.
- **5.2.4.** Tính toán/Nộp hồ sơ Trả góp SV (Consent NĐ 13/2023), Duyệt 2 lớp, **WooCommerce Blocks Checkout (`FIX-20`)** & Thanh toán **VNPay Sandbox 2.1.0 / MoMo 3DS** *(Role 3 + Role 4)*.
- **5.2.5.** Gán mã Serial Number (S/N) xuất kho, **Đổi trả/Bảo hành RMA** & Xuất Hóa đơn PDF mẫu *(Role 4)*.

### 5.3. Kiểm thử Hệ thống (QA & Testing) *(Role 2 chủ trì + minh chứng Role 4)*
- **5.3.1. Kết quả kiểm thử tự động Backend Role 4 (`verify-role4.php`):** **`45/45 PASS`** (Mã hóa Vault, Duyệt 2 lớp, Blacklist, VNPay IPN/QueryDR/HMAC, Blocks Checkout `FIX-20`, S/N HPOS, PDF & RMA).
- **5.3.2. Kết quả chạy 16 Test Cases tổng thể (`Kế hoạch kiểm thử 16 Test Cases.md`):** Tỷ lệ Pass/Fail, kiểm tra tốc độ tải trang < 3s, kiểm tra bảo mật truy cập trực tiếp tệp `.gfenc` ngoài webroot *(Role 2 điền kết quả kiểm chứng cuối)*.

---

## CHƯƠNG 6: KẾT LUẬN & HƯỚNG PHÁT TRIỂN (CONCLUSION & FUTURE WORK) *(Role 1 & Role 4 chủ trì)*

### 6.1. Đối sánh mô hình GearForge với các hệ thống TMĐT hiện có
- Bảng so sánh GearForge (WooCommerce + Custom Plugin + AI RAG) với **Shopee / Shopify / Odoo E-commerce / Phong Vũ / Xgear** trên các tiêu chí: TCO khởi tạo, Bộ lọc phần cứng chuyên sâu, Compare Specs, AI Chatbot RAG, Trả góp SV nội bộ 2 lớp, Kiểm soát S/N & RMA, Khả năng tùy biến mã nguồn.

### 6.2. Kết quả đạt được, Điểm sáng tạo & Hạn chế
- Đánh giá mức độ hoàn thành so với Mục tiêu Chương 1 và KPIs.
- **Điểm sáng tạo nổi bật (10% Rubric):** AI Chatbot tư vấn cấu hình RAG theo ngành học ĐHQG-HCM, tích hợp đồng bộ 590 SP sạch dữ liệu + 31 thuộc tính lọc + VNPay Sandbox 2.1.0/Blocks + mã hóa CCCD/Thẻ SV theo NĐ 13/2023 + RMA khép kín.
- Hạn chế hiện tại (dữ liệu thanh toán & hóa đơn T-VAN ở chế độ Sandbox mô phỏng; ảnh sản phẩm còn hotlink CDN).

### 6.3. Hướng phát triển tương lai (Out-of-scope Roadmap)
- Thu cũ đổi mới (Trade-in) định giá bằng AI.
- Công cụ **Build PC tự kiểm tra tương thích** (Socket, nguồn PSU, kích thước VGA/Case).
- **eKYC AI tự động** (OCR CCCD/Thẻ SV & liveness check).
- Kết nối **API Hóa đơn điện tử T-VAN thời gian thực** với Tổng cục Thuế & triển khai CI/CD trên Cloud.

---

## CHƯƠNG 7: TÀI LIỆU THAM KHẢO (REFERENCES)

- `[1]` Kenneth C. Laudon, Carol Guercio Traver (2024), *E-Commerce: Business, Technology, Society*, Pearson.
- `[2]` Chính phủ nước CHXHCN Việt Nam (2023), *Nghị định số 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân* (`docid=207759`).
- `[3]` Chính phủ nước CHXHCN Việt Nam (2020), *Nghị định số 123/2020/NĐ-CP quy định về Hóa đơn, chứng từ* (`docid=201365`).
- `[4]` Chính phủ nước CHXHCN Việt Nam (2013 & sửa đổi), *Nghị định 52/2013/NĐ-CP & Nghị định 85/2021/NĐ-CP về Thương mại điện tử*.
- `[5]` WooCommerce Developer Documentation — *High-Performance Order Storage (HPOS)* & *Checkout Blocks Payment Integration*.
- `[6]` Tài liệu kỹ thuật **VNPay Sandbox 2.1.0 API**, **MoMo Payment GitHub SDK**, **Fundiin BNPL** & **CellphoneS S-Student**.
- `[7]` *26 liên kết tham chiếu đã kiểm định trong* `3. Khung báo cáo đồ án EC312/Nhật ký Kỹ thuật và Bảo mật Role 4.md` *(nhánh `role4-backend-payment`)*.

---

## PHỤ LỤC (APPENDIX)

- **Phụ lục A:** Tập tin mã nguồn sơ đồ thiết kế (`.drawio`, `.drawio.svg`, `.png 300%`, `.mmd`/`.puml`), SQL Schema **5 bảng `wp_gf_*`** & danh sách REST API endpoints.
- **Phụ lục B:** Nhật ký làm việc nhóm Scrum & Bảng đóng góp công việc (`1. Quản lý nhóm và Phân vai/Mẫu nhật ký làm việc nhóm Scrum.md`, Nhật ký kỹ thuật Role 4).
- **Phụ lục C:** Đường dẫn bàn giao (GitHub Repository, nhánh `integrate/riot-xgear-h1`, `main`, Figma Prototype, Video Demo, Link chạy thử).
