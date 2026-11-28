# Hệ Thống IoT Giám Sát Chất Lượng Nước Ao Nuôi Tôm (IoT Shrimp Pond Water Quality Monitoring System)

[![MCU](https://img.shields.io/badge/MCU-ESP32--S3--DevKitC--1-blue.svg)](https://www.espressif.com/)
[![Framework](https://img.shields.io/badge/Framework-PlatformIO%20%2F%20Arduino-orange.svg)](https://platformio.org/)
[![Protocol](https://img.shields.io/badge/Protocol-RS485%20Modbus%20RTU-green.svg)]()
[![Cloud](https://img.shields.io/badge/Cloud-Firebase%20Realtime%20Database%20(HTTP)-red.svg)](https://firebase.google.com/)
[![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS-lightgrey.svg)](https://freertos.org/)

Hệ thống thiết bị IoT công nghiệp chuyên dụng cho giám sát chất lượng nước và tình trạng vận hành thiết bị ao tôm (hỗ trợ mô hình đa ao độc lập). Thiết bị hoạt động bền bỉ ngoài trời 24/7 với triết lý **Edge Computing (xử lý ra quyết định tại chỗ)**, đảm bảo duy trì đo đạc và cảnh báo còi báo động ngay cả khi mất kết nối mạng Internet.

---

## 1. Hình Ảnh Phần Cứng Thực Tế

Hình ảnh bộ thiết bị phần cứng hoàn thiện được lắp đặt trong hộp bảo vệ công nghiệp:

![Ảnh phần cứng thiết bị](picture/hardware.jpg)

*Hình 1: Bộ điều khiển trung tâm ESP32-S3, mạch chuyển đổi RS485 công nghiệp, nguồn cách ly 12V DC, module Relay còi báo và các cổng kết nối cảm biến.*

---

## 2. Kiến Trúc Phần Cứng (Hardware Architecture)

| Khối chức năng | Linh kiện / Thiết bị | Mô tả kỹ thuật |
| :--- | :--- | :--- |
| **Vi điều khiển (MCU)** | ESP32-S3-DevKitC-1 N16R8 | Dual-core Xtensa LX7 240MHz, Flash 16MB, PSRAM 8MB, WiFi 2.4GHz |
| **Nguồn cấp hệ thống** | 12V DC công nghiệp | Cấp nguồn cho toàn bộ cảm biến công nghiệp và hạ áp cho vi điều khiển |
| **Cảm biến pH** | RS-PH-N01-3 | Chuẩn giao tiếp RS485 Modbus RTU, dải đo 0 – 14 pH (Slave ID: `0x03`) |
| **Cảm biến Oxy hòa tan (DO)** | RS-LDOS-N01-2-20-EX | Quang học huỳnh quang, RS485 Modbus RTU, dải 0 – 20 mg/L (Slave ID: `0x02`) |
| **Cảm biến Dòng & Điện áp** | PZEM-016 | Đo dòng tải động cơ quạt oxy (0 - 100A AC), điện áp, công suất (Slave ID: `0x01`) |
| **Chuyển đổi RS485** | Module UART-TTL to RS485 | Tự động chuyển chiều thu/phát, TX = GPIO17, RX = GPIO18 (UART2) |
| **Relay cảnh báo tại chỗ** | Relay 1 (Active HIGH) | Điều khiển còi/chuông báo động vật lý (GPIO5) để đánh thức người trực ao |
| **Đèn LED chỉ thị** | LED trạng thái hệ thống | Báo trạng thái WiFi, kết nối Cloud và chẩn đoán lỗi (GPIO4) |

> **Lưu ý nghiệp vụ:** Relay của thiết bị chỉ dùng để kích hoạt còi/loa báo động đánh thức người trực canh khi thông số ao nguy cấp hoặc quạt oxy ngừng quay. Thiết bị không can thiệp ngắt trực tiếp nguồn động lực quạt oxy để đảm bảo an toàn cơ học.

---

## 3. Cấu Trúc Thư Mục Dự Án

```text
├── PCB_water/                          # Thiết kế mạch in PCB bằng KiCad
│   ├── PCB_water.kicad_sch             # Sơ đồ nguyên lý (Schematic)
│   ├── PCB_water.kicad_pcb             # Layout bo mạch in PCB
│   └── PCB_water.kicad_pro             # File dự án KiCad
├── _shematic/                          # Thư viện linh kiện nguyên lý ESP32-S3
├── _pootprint/                         # Thư viện footprint & mô hình 3D linh kiện
├── picture/                            # Hình ảnh thực tế của phần cứng
│   └── hardware.jpg                    # Ảnh chụp bo mạch và phần cứng thiết bị
├── HTTP_API_FIRMWARE.md                # Đặc tả chi tiết giao thức HTTP Firebase REST
└── water-monitor-firmware-v2.1 - DIGITAL/
    └── water-monitor/                  # Dự án Firmware PlatformIO
        ├── platformio.ini              # Cấu hình PlatformIO môi trường ESP32-S3
        ├── include/                    # Header files (.h)
        │   ├── config.h                # Cấu hình hệ thống, chân GPIO, timer, ngưỡng
        │   ├── secrets.h.example       # Mẫu thông tin WiFi & Firebase API Key
        │   ├── types.h                 # Định nghĩa struct, enum, alert codes
        │   ├── firebase_client.h       # Quản lý giao tiếp HTTP Firebase REST
        │   ├── OfflineBuffer.h         # Ring buffer lưu trữ dữ liệu khi mất mạng
        │   ├── alert_manager.h         # Quản lý debounce và điều khiển relay còi
        │   └── ...
        └── src/                        # Source code C++ (.cpp)
            ├── main.cpp                # Khởi tạo FreeRTOS tasks, WDT, orchestration
            ├── firebase_client.cpp     # Xử lý các request HTTP REST Firebase RTDB
            ├── DoSensor.cpp            # Driver đọc Modbus RTU cảm biến DO
            ├── PhSensor.cpp            # Driver đọc Modbus RTU cảm biến pH
            ├── PzemSensor.cpp          # Driver đọc Modbus RTU cảm biến PZEM-016
            └── ...
```

---

## 4. Kiến Trúc Firmware & Cơ Chế Hoạt Động (FreeRTOS)

Firmware được xây dựng theo kiến trúc đa nhiệm hướng sự kiện sử dụng **FreeRTOS** trên 2 nhân CPU:

```mermaid
flowchart TD
    subgraph Core1 ["Core 1: Nghiệp vụ Thời gian thực (Deterministic)"]
        MT[measureTask] -->|Đọc Modbus RS485| SENSORS[(pH, DO, PZEM-016)]
        MT -->|Lọc nhiễu / Debounce >= 3 lần| EVAL{So sánh ngưỡng}
        EVAL -->|Bất thường| ALARM[Kích Relay Còi Báo Động]
        EVAL -->|Đóng gói dữ liệu| QUEUE[cloudDataQueue]
    end

    subgraph Core0 ["Core 0: Mạng & Dịch vụ Đám mây (Asynchronous)"]
        QUEUE --> CT[cloudTask]
        CT -->|Mạng OK| FB[(Firebase RTDB qua HTTP)]
        CT -->|Mất kết nối| BUF[(OfflineBuffer Ring RAM)]
        BUF -.->|Khi có mạng lại| CT
        CT -->|Đồng bộ cấu hình| CFG[Cập nhật ngưỡng / Config]
    end

    subgraph Supervisor ["Khối Giám Sát An Toàn"]
        ST[sysTask] -->|Feed Watchdog định kỳ| WDT[Hardware WDT 120s]
        ST -->|Giám sát Heap/Stack| LED[Status LED GPIO4]
    end
```

### Các tính năng cốt lõi:
1. **Edge Processing độc lập:** Đọc cảm biến qua `busMutex` RS485, so sánh ngưỡng và kích còi báo động trực tiếp mà không phụ thuộc vào Internet.
2. **Chống cảnh báo giả (Debounce Logic):** Chỉ kích hoạt báo động khi giá trị vượt ngưỡng liên tục qua $N$ chu kỳ đo (mặc định $N = 3$).
3. **Bộ đệm Offline (Drop-Oldest Buffer):** Khi mất mạng, dữ liệu đo lưu vào RAM/Flash (tối đa 48 bản ghi). Khi kết nối được phục hồi, hệ thống tự động gửi bù (backfill) lên server với cờ `is_backfilled: true`.
4. **WiFi & HTTP Fallback:** Kết nối WiFi STA chính; nếu mất kết nối sẽ thử lại theo chu kỳ backoff lũy thừa ($1s \to 2s \to 4s \to \dots \to 60s$). Dự phòng phát AP `WaterMon-Setup` để người dùng cấu hình tại chỗ.
5. **Cập nhật từ xa an toàn (OTA Rollback):** Tự động rollback phân vùng firmware cũ nếu bản cập nhật mới không phản hồi trạng thái hoạt động bình thường.
6. **Hardware Watchdog Timer (WDT):** Cài đặt thời gian timeout 120 giây nhằm đảm bảo MCU tự khởi động lại khi có hiện tượng treo task.

---

## 5. Giao Thức HTTP & Cấu Trúc Dữ Liệu Firebase Realtime Database

Hệ thống giao tiếp với Cloud / App thông qua **HTTP REST API** tới Firebase Realtime Database:

- **Base URL:** `https://<FIREBASE_DATABASE_URL>/devices/{DEVICE_ID}/`
- **Device ID:** Tự động tạo từ địa chỉ MAC của ESP32 (ví dụ: `A4CF129B80CD`).

### Bảng các nhánh dữ liệu (HTTP Endpoints):

| Nhánh Firebase | HTTP Method | Mục đích | Chu kỳ |
| :--- | :--- | :--- | :--- |
| `/devices/{id}/latest` | `PUT` / `PATCH` | Cập nhật số đo tức thời mới nhất lên giao diện App | 10 giây (cấu hình được) |
| `/devices/{id}/update` | `POST` (Push) | Lưu lịch sử chuỗi thời gian để vẽ đồ thị theo dõi | 30 phút (cấu hình được) |
| `/devices/{id}/history_full` | `POST` (Push) | Lưu đầy đủ dữ liệu (kèm PZEM điện áp/dòng điện) cho phân tích AI | 30 phút |
| `/devices/{id}/note` | `POST` (Push) | Báo mã lỗi phần cứng / đứt dây cảm biến (`E1`, `E2`, `E3`) | Khi phát hiện lỗi |
| `/devices/{id}/config` | `GET` / `PUT` | Đọc ngưỡng cảnh báo, chu kỳ đo, hệ số bù sai số từ xa | Kiểm tra mỗi 60s |
| `/devices/{id}/status` | `PUT` / `PATCH` | Báo cáo phiên bản FW, IP, RSSI, Free Heap, Uptime | Khởi động & định kỳ |
| `/devices/{id}/command` | `GET` / `DELETE` | Nhận lệnh điều khiển từ xa (`restart`, `ota`, ...) | Polling mỗi 5s |

> 📖 **Xem tài liệu chi tiết đầy đủ:** [HTTP_API_FIRMWARE.md](HTTP_API_FIRMWARE.md) để tra cứu schema JSON, các cờ trạng thái, mã lỗi phần cứng, và quy trình tương thích với Mobile App.

---

## 6. Sơ Đồ Đấu Nối Chân (Pinout Mapping)

| Chân ESP32-S3 | Chức năng | Kết nối phần cứng | Ghi chú |
| :--- | :--- | :--- | :--- |
| **GPIO 17** | UART2 TX | Chân DI của MAX485 (RS485 TX) | Baudrate: 9600 bps |
| **GPIO 18** | UART2 RX | Chân RO của MAX485 (RS485 RX) | Baudrate: 9600 bps |
| **GPIO 5** | Digital Output | Kích Relay 1 (Còi báo động tại chỗ) | Mức cao (Active HIGH = Kêu) |
| **GPIO 4** | Digital Output | LED báo trạng thái kết nối | Sáng liên tục / Nhấp nháy theo mã lỗi |
| **VCC (12V)** | Nguồn chính | Nguồn tổ ong / Adapter 12V DC | Cấp cho cảm biến pH, DO, PZEM |
| **GND** | Nối đất | Nối đất chung toàn hệ thống (Common GND) | Rất quan trọng để tránh sai số RS485 |

---

## 7. Hướng Dẫn Cài Đặt & Nạp Firmware

### Yêu cầu môi trường
- [Visual Studio Code](https://code.visualstudio.com/) + Extension **PlatformIO IDE**.
- Máy tính đã cài Driver USB to UART (CP210x hoặc CH340 hoặc cổng Native USB của ESP32-S3).

### Các bước thực hiện:
1. **Clone repository về máy:**
   ```bash
   git clone https://github.com/phu21061/IoT-Shrimp-Pond-Water-Quality-Monitoring-System.git
   ```
2. **Mở thư mục firmware:**
   Mở thư mục `water-monitor-firmware-v2.1 - DIGITAL/water-monitor` trong VS Code.
3. **Cấu hình thông tin xác thực (`secrets.h`):**
   - Copy file mẫu `include/secrets.h.example` thành `include/secrets.h`.
   - Điền cấu hình WiFi AP và Firebase Authentication:
   ```cpp
   #define AP_SSID "WaterMon-Setup"
   #define AP_PASSWORD "setup1234"

   #define FIREBASE_API_KEY "YOUR_API_KEY"
   #define FIREBASE_DATABASE_URL "https://your-rtdb.asia-southeast1.firebasedatabase.app/"
   #define FIREBASE_USER_EMAIL "device@domain.com"
   #define FIREBASE_USER_PASSWORD "password123"
   ```
4. **Biên dịch và nạp code (Build & Upload):**
   - Nhấn icon **PlatformIO: Build** ($\checkmark$) để biên dịch.
   - Kết nối ESP32-S3 với máy tính qua cổng USB.
   - Nhấn icon **PlatformIO: Upload** ($\rightarrow$) để nạp firmware.
   - Mở **Serial Monitor** với baudrate `115200` để xem log khởi động và địa chỉ MAC / Device ID.

---

## 8. Tác Giả & Bản Quyền
- **Dự án:** Hệ thống giám sát môi trường nước ao nuôi tôm thương phẩm
- **Tác giả:** Phan Quang Phú ([@phu21061](https://github.com/phu21061))
- **Repository:** [https://github.com/phu21061/IoT-Shrimp-Pond-Water-Quality-Monitoring-System](https://github.com/phu21061/IoT-Shrimp-Pond-Water-Quality-Monitoring-System)
