# Bàn giao Role 2 — Ngô Trọng Đạt

- Tám sơ đồ trong [diagrams/](diagrams/), mỗi hình có tệp Draw.io và PNG.
- Log kiểm thử và ảnh demo trong [logs/](logs/).
- ZIP minh chứng TC-01 nằm trong [PR #6](https://github.com/nguyenthanhtri5h-bot/EC312-GearForge-HeThongTMDT/pull/6).
- Bản báo cáo gồm UC-05, kiến trúc Docker, mục 5.2.3, mục 5.3.2 và Phụ lục B. [Bản Role 2 trên Drive](https://docs.google.com/document/d/1tnijLIX8nyQ5a9XXZaKP8y5VyfTLJcRY/edit)

## Kết quả kiểm thử theo mục 5.3.2

| Ca | Kết quả |
|---|---|
| TC-01 | PASS. Import đủ 590 sản phẩm và đối chiếu sáu mẫu. |
| TC-02 | PASS trên VPS. Chrome Network ghi 2.110, 2.050 và 1.970 ms với Gaming, RAM 16 GB và giá 15–25 triệu đồng. Cả ba lượt trả cùng sáu sản phẩm phù hợp. Lần đo Docker QA trước đó ghi 3.049 ms. |
| TC-11 | PASS. Tra cứu cùng đơn VPS #850 trước duyệt, sau lớp 1 và sau lớp 2. |
| TC-14 | Một phần. Ghi chú đơn VPS #848 xác nhận đã nhận 25.000 đồng cho giao dịch 15777830. Còn thiếu log IPN của giao dịch. |

Tổng kết gồm **15 PASS và 1 Một phần**.

## Minh chứng VPS

- TC-02. [Network lượt 1](https://drive.google.com/file/d/1ZDZyf5Yshc92xtNv_MPzc1x_qUXmSUPr/view), [lượt 2](https://drive.google.com/file/d/1_m9IU6l_MwCAVMk_X80ODLrr3A5tAGo7/view), [lượt 3](https://drive.google.com/file/d/1zCCvDzB-DCsuz7VhYl6095-4-Al5B_K_/view).
- TC-11. [Trước duyệt](https://drive.google.com/file/d/1Gs8R-A4r2FVvhKk6wpOv8EjjMxyIxicM/view), [sau lớp 1](https://drive.google.com/file/d/17vjNAl_sYloS9HKaJYZAKeA_fb2xg-1W/view), [sau lớp 2](https://drive.google.com/file/d/1BdqNy170GKljh24xgCxTV0cOqmcnz3Fp/view).
- TC-14. [Ghi chú thanh toán đơn #848](https://drive.google.com/file/d/1NTRqnMnXJtMX3zHDgWPOASuasNlNxaLa/view).
