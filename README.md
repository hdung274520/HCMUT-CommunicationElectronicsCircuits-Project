# Thiết Kế Bo Mạch xWR1843BOOST - BTL Mạch Điện Tử Thông Tin

Dự án này chứa bản vẽ thiết kế nguyên lý (Schematics) và bố cục mạch in (PCB Layout) cho bo mạch đánh giá cảm biến radar mmWave **xWR1843BOOST** của Texas Instruments, được phát triển phục vụ môn học **Mạch điện tử Thông tin** tại HCMUT.

---

## 📂 Cấu Trúc Thư Mục Dự Án

*   `1. Báo cáo tiến độ đợt 1/`: Chứa các tài liệu giới thiệu đề tài, phân tích cấu trúc hệ thống radar mmWave 77-81 GHz và thiết lập thư viện linh kiện.
*   `2. Báo cáo tiến độ đợt 2/`: Bản vẽ schematic sơ bộ và cấu trúc phân rã các khối chức năng.
*   `3. Final/`: Chứa toàn bộ cơ sở dữ liệu thiết kế hoàn thiện cuối cùng:
    *   **Bản vẽ schematic chi tiết (.SchDoc)** của từng khối chức năng (Bộ lọc nguồn LC, cổng kết nối LP/HD, khối RF/DUT, nguồn VPP, giao tiếp CAN, chip nạp XDS110,...).
    *   **Bản thiết kế mạch in đa lớp (.PcbDoc)** hoàn chỉnh với định tuyến tín hiệu cao tần RF và phối hợp trở kháng.
    *   **Tài liệu xuất bản thiết kế (OutJob)** phục vụ gia công PCB và lắp ráp linh kiện (BOM, Assembly PDF).

---

## ⚡ Các Khối Chức Năng Chính Thiết Kế

1.  **Khối RF & DUT (Device Under Test):** Thiết kế xung quanh chip radar AWR1843 với các mạch phối hợp trở kháng anten thu/phát cao tần.
2.  **Khối Giao Tiếp (LP & HD Connectors):** Bộ kết nối mật độ cao truyền dữ liệu thô và tín hiệu điều khiển debug.
3.  **Khối Nguồn (Power Management):**
    *   Đường vào nguồn chính tích hợp bộ lọc thông thấp LC khử nhiễu nguồn (LC Filtering Reference).
    *   Mạch cung cấp điện áp lập trình VPP phục vụ flash firmware.
4.  **Giao Tiếp Ngoại Vi:** Mạch thu phát giao tiếp CAN bus độ tin cậy cao và chip nạp/gỡ lỗi nhúng XDS110 tích hợp trên bo mạch.

---

## 🛠️ Công Cụ Sử Dụng

*   **Altium Designer:** Sử dụng để vẽ nguyên lý, thiết lập quy luật thiết kế (Design Rules), thiết kế mạch in đa lớp và xuất file sản xuất.
