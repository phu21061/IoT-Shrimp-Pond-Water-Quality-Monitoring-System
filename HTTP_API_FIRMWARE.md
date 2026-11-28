# Tài Liệu Kỹ Thuật: Giao Thức HTTP & Cấu Trúc Dữ Liệu Firmware (HTTP REST API Specification)

Tài liệu này đặc tả toàn diện cơ chế truyền nhận dữ liệu qua giao thức **HTTP/HTTPS REST** giữa Firmware thiết bị giám sát ao tôm (**ESP32-S3**) và **Firebase Realtime Database (RTDB)** cùng với ứng dụng di động (Mobile App).

---

## 1. Tổng Quan Kiến Trúc Truyền Thông

Firmware sử dụng giao thức **HTTP 1.1 qua tầng bảo mật TLS/SSL (HTTPS)** để tương tác với Firebase Realtime Database REST API.

- **Base URL:** `https://<FIREBASE_DATABASE_URL>/devices/{DEVICE_ID}`
- **Định danh thiết bị (`DEVICE_ID`):** 12 ký tự hex được sinh tự động từ địa chỉ MAC phần cứng của ESP32 (ví dụ: `A4CF129B80CD`), đảm bảo tính duy nhất tuyệt đối giữa các trạm ao tôm, không bị xung đột hay ghi đè chéo dữ liệu.
- **Xác thực (Authentication):** Firebase Authentication thông qua Email & Password của thiết bị. Token được tự động cấp phát và làm mới (refresh) trong suốt quá trình vận hành.
- **Xử lý sự cố SSL (SSL Error Recovery):** Nếu xảy ra $\ge 5$ lỗi SSL/mạng liên tiếp, firmware sẽ tự động giải phóng session SSL cũ (`stopWiFiClient`) và khởi tạo kết nối mạng sạch để chống rò rỉ bộ nhớ.

---

## 2. Bảng Danh Mục Các Nhánh Dữ Liệu (Endpoints)

Tất cả các đường dẫn đều nằm dưới tiền tố `/devices/{DEVICE_ID}/`:

| Endpoint (Nhánh) | Phương thức HTTP | Chức năng | Chu kỳ thực hiện |
| :--- | :--- | :--- | :--- |
| `latest.json` | `PUT` / `PATCH` | Ghi đè dữ liệu đo tức thời mới nhất lên App | Mỗi 10 giây (cấu hình được) |
| `update.json` | `POST` (Push) | Thêm điểm dữ liệu lịch sử để vẽ biểu đồ App | Mỗi 30 phút (cấu hình được) |
| `history_full.json` | `POST` (Push) | Thêm bản ghi đầy đủ (kèm thông số điện PZEM) cho AI | Mỗi 30 phút |
| `note.json` | `POST` (Push) | Báo mã lỗi phần cứng khi cảm biến mất kết nối | Khi có sự cố đứt dây/hỏng |
| `config.json` | `GET` (đọc) / `PUT` (mặc định) | Đồng bộ ngưỡng cảnh báo và cấu hình từ xa | Kiểm tra mỗi 60 giây |
| `status.json` | `PUT` / `PATCH` | Báo cáo sức khỏe thiết bị (IP, RSSI, RAM, Uptime) | Khởi động & cập nhật định kỳ |
| `command.json` | `GET` / `DELETE` / `PATCH` | Nhận lệnh điều khiển từ xa và gửi phản hồi xác nhận | Polling mỗi 5 giây |
| `ota/url.json` | `GET` | Đọc đường dẫn tải bản nạp nhị phân (.bin) để nâng cấp FW | Khi nhận lệnh OTA |

---

## 3. Đặc Tả Chi Tiết Các Nhánh Dữ Liệu

### 3.1. Nhánh Dữ Liệu Tức Thời — `latest`

- **Đường dẫn:** `/devices/{DEVICE_ID}/latest.json`
- **Phương thức:** `PUT` (Ghi đè giá trị cũ)
- **Chu kỳ:** Mặc định mỗi 10 giây (`latest_interval_ms`).
- **Mục đích:** Hiển thị tức thời các chỉ số môi trường và tình trạng quạt oxy trên màn hình chính của ứng dụng.

#### Cấu trúc JSON Payload:
```json
{
  "device_id": "A4CF129B80CD",
  "timestamp": "2026-11-28T13:45:00+07:00",
  "unix_time": 1795848300,
  "ph": 7.85,
  "ph_temperature": 28.50,
  "ph_valid": true,
  "temperature": 28.40,
  "dissolved_o2": 5.60,
  "saturation_o2": 96.20,
  "do_valid": true,
  "voltage": 220.80,
  "current": 5.20,
  "power": 1148.16,
  "energy": 128.40,
  "frequency": 50.00,
  "power_factor": 0.98,
  "pzem_valid": true,
  "fw_version": "2.2.1",
  "uptime_s": 86420
}
```

#### Giải thích trường dữ liệu:
- `ph`: Giá trị pH nước (đã cộng hệ số bù sai số `bu_sai_so.pH`). Nếu cảm biến lỗi: `-1.0`.
- `ph_temperature`: Nhiệt độ bù nhiệt của cảm biến pH ($^\circ\text{C}$).
- `ph_valid`: Cờ logic `true`/`false` xác nhận cảm biến pH đang gửi dữ liệu hợp lệ.
- `temperature`: Nhiệt độ nước đo từ cảm biến DO ($^\circ\text{C}$).
- `dissolved_o2`: Nồng độ oxy hòa tan trong nước ($\text{mg/L}$).
- `saturation_o2`: Độ bão hòa oxy ($\%$).
- `do_valid`: `true` nếu cảm biến DO Modbus phản hồi tốt.
- `voltage`, `current`, `power`, `energy`, `frequency`, `power_factor`: Thông số điện AC quạt nước từ module PZEM-016.
- `pzem_valid`: `true` nếu PZEM-016 hoạt động bình thường.
- `uptime_s`: Thời gian hoạt động liên tục kể từ lần khởi động gần nhất (giây).

---

### 3.2. Nhánh Lịch Sử Biểu Đồ — `update`

- **Đường dẫn:** `/devices/{DEVICE_ID}/update.json`
- **Phương thức:** `POST` (Tạo khóa ngẫu nhiên theo thứ tự thời gian trên Firebase)
- **Chu kỳ:** Mặc định mỗi 30 phút (`update_interval_ms`).
- **Mục đích:** Cung cấp chuỗi dữ liệu tinh gọn để App vẽ đồ thị biến thiên pH, DO và nhiệt độ.

#### Cấu trúc JSON Payload:
```json
{
  "device_id": "A4CF129B80CD",
  "timestamp": "2026-11-28T13:30:00+07:00",
  "unix_time": 1795847400,
  "ph": 7.82,
  "ph_temperature": 28.50,
  "ph_valid": true,
  "temperature": 28.40,
  "dissolved_o2": 5.55,
  "saturation_o2": 95.80,
  "do_valid": true,
  "fw_version": "2.2.1",
  "uptime_s": 85520,
  "is_backfilled": false
}
```

> **Điểm tối ưu:** Nhánh `update` chủ động loại bỏ các trường điện năng PZEM nhằm tiết kiệm tối đa băng thông, dung lượng lưu trữ Firebase và tăng tốc độ tải đồ thị trên điện thoại. Khi gửi bù sau khi mất mạng, trường `is_backfilled` sẽ bằng `true`.

---

### 3.3. Nhánh Dữ Liệu Đầy Đủ Toàn Vụ — `history_full`

- **Đường dẫn:** `/devices/{DEVICE_ID}/history_full.json`
- **Phương thức:** `POST`
- **Chu kỳ:** Cùng chu kỳ với `update`.
- **Mục đích:** Lưu trữ đầy đủ 100% tất cả các chỉ số (bao gồm cả dòng điện, điện áp, công suất tiêu thụ điện của quạt oxy) phục vụ lưu trữ phân tích chuyên sâu hoặc huấn luyện mô hình AI dự báo chất lượng nước.

---

### 3.4. Nhánh Cảnh Báo Lỗi Phần Cứng — `note`

- **Đường dẫn:** `/devices/{DEVICE_ID}/note.json`
- **Phương thức:** `POST`
- **Kích hoạt:** Chỉ được ghi khi có cảm biến phần cứng bị đứt dây hoặc mất tín hiệu Modbus (sau khi đã tự động retry 3 lần không thành công).
- **Quy ước:** Nếu môi trường vượt ngưỡng (như pH tụt thấp) thì relay còi tại chỗ tự xử lý, **không** spam nhánh `note` này.

#### Cấu trúc JSON Payload:
```json
{
  "device_id": "A4CF129B80CD",
  "timestamp": 1795848300,
  "errors": "E1,E2"
}
```

#### Bảng Ánh Xạ Mã Lỗi (Hardware Error Codes):
| Mã lỗi | Cảm biến liên quan | Ý nghĩa sự cố |
| :---: | :--- | :--- |
| **`E1`** | Cảm biến Oxy hòa tan (DO) | Mất kết nối Modbus RTU / đứt cáp tín hiệu RS485 |
| **`E2`** | Cảm biến pH | Mất kết nối Modbus RTU / đứt cáp tín hiệu RS485 |
| **`E3`** | Cảm biến dòng PZEM-016 | Mất kết nối PZEM / đứt dây giao tiếp |

---

### 3.5. Nhánh Cấu Hình Từ Xa — `config`

- **Đường dẫn:** `/devices/{DEVICE_ID}/config.json`
- **Phương thức:** Firmware thực hiện `GET` mỗi 60 giây. Mobile App thực hiện `PATCH` / `PUT` để thay đổi.
- **Cơ chế tự khởi tạo:** Nếu đường dẫn chưa tồn tại trên Firebase (lần đầu cắm điện), firmware sẽ tự động đẩy cấu hình mặc định an toàn lên.

#### Cấu trúc JSON Cấu Hình:
```json
{
  "latest_interval_ms": 10000,
  "update_interval_ms": 1800000,
  "ph_min": 6.5,
  "ph_max": 8.5,
  "do_min": 4.0,
  "current_min": 0.5,
  "current_max": 15.0,
  "turn_on_relay": true,
  "relay_time": 18,
  "relay_time_off": 6,
  "debounce_count": 3,
  "ph_neutral_mv": 0.0,
  "ph_slope_mv": 59.16,
  "bu_sai_so": {
    "pH": 0.0,
    "oxi": 0.0,
    "nhiet_do": 0.0
  }
}
```

#### Mô tả các trường:
- `latest_interval_ms`: Chu kỳ đẩy dữ liệu tức thời lên `/latest` (ms).
- `update_interval_ms`: Chu kỳ lưu dữ liệu lịch sử vào `/update` (ms).
- `ph_min`, `ph_max`: Khoảng pH an toàn cho tôm. Ngoài khoảng này sẽ cảnh báo.
- `do_min`: Ngưỡng oxy hòa tan tối thiểu cho phép ($\text{mg/L}$).
- `current_min`: Dòng điện tối thiểu khi quạt đang bật (A). Dưới ngưỡng này $\to$ quạt bị đứt dây đai hoặc gãy cánh.
- `current_max`: Dòng điện tối đa cho phép (A). Trên ngưỡng này $\to$ kẹt cốt, chập động cơ.
- `turn_on_relay`: Cho phép kích hoạt còi báo động khi có sự cố (`true`/`false`).
- `relay_time`: Thời gian còi kêu trong 1 chu kỳ nhịp (giây).
- `relay_time_off`: Thời gian còi nghỉ giữa 2 chu kỳ nhịp (giây).
- `debounce_count`: Số lần đọc liên tiếp vượt ngưỡng trước khi kích hoạt báo động (mặc định: 3 lần).
- `bu_sai_so`: Hệ số bù sai số hiệu chuẩn thực địa trực tiếp từ ứng dụng mà không cần nạp lại firmware.

---

### 3.6. Nhánh Quản Lý Lệnh Điều Khiển — `command`

- **Đường dẫn:** `/devices/{DEVICE_ID}/command.json`
- **Phương thức:** Firmware thăm dò `GET` mỗi 5 giây tại nhánh con `/devices/{DEVICE_ID}/command/action`.

#### Quy trình trao đổi lệnh (Handshake Protocol):
1. **App gửi lệnh:** App ghi giá trị string vào `/action`, ví dụ `"restart"`.
2. **Firmware nhận lệnh:** Firmware đọc thấy lệnh, thực thi tác vụ tương ứng.
3. **Firmware xác nhận (Ack):**
   - Ghi kết quả vào `/result`: `"OK"` hoặc `"FAILED"`.
   - Lưu tên lệnh vừa chạy vào `/last_command`.
   - Xóa node `/action` (`DELETE`) để sẵn sàng cho lệnh tiếp theo.

#### Các lệnh được hỗ trợ:
| Tên lệnh (`action`) | Chức năng thực hiện |
| :--- | :--- |
| `"restart"` | Khởi động lại vi điều khiển ESP32 ngay lập tức |
| `"ota"` | Tải và nạp firmware mới từ đường dẫn khai báo trong `/ota/url` |
| `"calibrate_do"` | Kích hoạt chu trình chuẩn hóa cảm biến DO trong không khí bão hòa |

---

### 3.7. Nhánh Trạng Thái Hệ Thống — `status`

- **Đường dẫn:** `/devices/{DEVICE_ID}/status.json`
- **Phương thức:** `PUT` / `PATCH`
- **Mục đích:** Kiểm tra thiết bị còn sống (Heartbeat/Presence) và thống kê tài nguyên phần cứng.

```json
{
  "fw_version": "2.2.1",
  "device_id": "A4CF129B80CD",
  "boot_time": 1795840000,
  "ip": "192.168.1.105",
  "rssi": -62,
  "free_heap": 218490,
  "psram_size": 8388608
}
```

---

## 4. Cơ Chế Lưu Trữ Đệm Khi Mất Mạng (Offline Buffer & Backfill)

Tại vùng nuôi tôm ven biển, sóng di động/WiFi thường xuyên bị suy hao hoặc chập chờn. Firmware tích hợp cơ chế bộ đệm RAM tự động:

```
[Mất kết nối WiFi / Firebase]
       │
       ▼
[Lưu bản ghi SensorReading vào OfflineBuffer]
       │
       ├─► Buffer đầy (48 bản ghi) ──► Áp dụng chính sách drop-oldest (ghi đè cũ nhất)
       │
[Kết nối mạng được phục hồi]
       │
       ▼
[Gửi bù tuần tự (Backfill)] ──► Gửi vào /update & /history_full kèm flag { "is_backfilled": true }
       │
       ▼
[Giãn cách 200ms giữa các request để bảo vệ SSL buffer] ──► Xóa bản ghi đã gửi khỏi bộ đệm
```

---

## 5. Hướng Dẫn Dành Cho Nhóm Phát Triển Ứng Dụng Di Động (Mobile App)

1. **Lắng nghe dữ liệu tức thời:** Lắng nghe Event Listener trên Firebase RTDB tại node `/devices/{DEVICE_ID}/latest` để cập nhật UI thời gian thực.
2. **Kiểm tra trạng thái Online / Offline:** Dựa vào trường `timestamp` hoặc `uptime_s` của node `latest`. Nếu sau $3 \times \text{latest\_interval\_ms}$ (khoảng 30-40 giây) không có bản ghi mới cập nhật $\to$ App hiển thị trạng thái `Mất kết nối`.
3. **Cấu hình ao nuôi:** Khi người dùng thay đổi khoảng ngưỡng pH, DO hoặc thời gian còi, chỉ cần gọi `PATCH` vào `/devices/{DEVICE_ID}/config`. Thiết bị sẽ tự động áp dụng trong tối đa 60 giây.
