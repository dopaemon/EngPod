# **EngPod – Hệ thống học tiếng Anh tập trung kết hợp thiết bị ngoại vi ESP32**

EngPod là ý tưởng về một **thiết bị học tiếng Anh dạng game**, sử dụng **ESP32**, màn hình nhỏ và **4 nút A/B/C/D**. EngPod cho phép người học trả lời câu hỏi tiếng Anh như chơi game quiz, **giảm phụ thuộc vào điện thoại**, nhưng vẫn đồng bộ dữ liệu bài học qua app và API.

Mục tiêu: tạo ra một trải nghiệm học tập thú vị, gọn nhẹ, game hóa, có thể học bất cứ lúc nào giống như “máy chơi game học tiếng Anh” di động.

---

## **1. Mục tiêu của dự án**

* Tạo một thiết bị ngoại vi (EngPod) cho phép học tiếng Anh mà **không cần nhìn vào điện thoại**.
* Game hóa việc học bằng **4 nút chọn đáp án A/B/C/D**.
* Nội dung học được cập nhật từ **ứng dụng di động**.
* Tất cả dữ liệu và nội dung bài học được quản lý trên **server tập trung**.
* EngPod có thể **lưu bài học offline**, chạy độc lập.
* Tiến trình học được đồng bộ về app → server khi có kết nối.

---

## **2. Thành phần hệ thống**

### **2.1 EngPod (ESP32-Based Learning Device)**

* Vi điều khiển ESP32 (WiFi + BLE).
* 4 nút vật lý: **A, B, C, D**.
* Màn hình: OLED hoặc TFT 1.3–2.0 inch.
* Bộ nhớ SPIFFS/Flash để lưu bài học.
* Kiểu hoạt động: quiz game.

### **2.2 Ứng dụng di động**

* Giao diện duyệt bài học.
* Gửi bài học sang EngPod qua BLE/WiFi.
* Nhận kết quả học từ EngPod.
* Quản lý tài khoản, tiến trình học.
* Đồng bộ với server.

### **2.3 API Server (Hệ thống tập trung)**

* Lưu nội dung bài học: từ vựng, câu, quiz.
* Lưu tiến trình học tập của người dùng.
* Cung cấp API cho ứng dụng di động.

---

## **3. Kiến trúc tổng thể**

```
        +-------------------+
        |   API Server      |
        |  (Centralized)    |
        +---------+---------+
                  ^
                  | HTTPS
                  v
       +----------+-----------+
       |     Mobile App       |
       | (iOS / Android)      |
       +----------+-----------+
                  ^
                  | BLE / WiFi
                  v
        +---------+---------+
        |      EngPod       |
        |    (ESP32)        |
        +-------------------+
```

---

## **4. Luồng hoạt động**

### **4.1 Đồng bộ bài học**

1. App gọi API để lấy bài học từ server.
2. App gửi bài học sang EngPod qua BLE/WiFi.
3. EngPod lưu bài học vào bộ nhớ SPIFFS.

### **4.2 Chế độ học trên EngPod**

* EngPod hiển thị câu hỏi trên màn hình.
* Người dùng chọn đáp án bằng nút A/B/C/D.
* Thiết bị tự kiểm tra đúng/sai (offline).
* Hiển thị feedback + cộng điểm.
* Chuyển câu tiếp theo cho đến hết bài.

### **4.3 Đồng bộ tiến trình**

* Nếu app đang mở và kết nối gần:

  * EngPod gửi kết quả → App → Server.
* Nếu không có kết nối:

  * EngPod lưu kết quả tạm thời, gửi sau.

---

## **5. Cấu trúc dữ liệu bài học (JSON Example)**

```json
{
  "lesson_id": 12,
  "title": "Opposites 1",
  "questions": [
    {
      "question": "What is the opposite of 'big'?",
      "answers": ["Large", "Small", "Huge", "Tall"],
      "correct": 1
    }
  ]
}
```

---

## **6. Công nghệ sử dụng**

### **EngPod**

* ESP32 (WiFi + BLE)
* C++ (ESP-IDF hoặc Arduino framework)
* SPIFFS / LittleFS
* Giao tiếp BLE GATT hoặc WiFi-REST
* Màn hình OLED/TFT (SSD1306, ILI9341…)

### **Ứng dụng di động**

* Flutter / React Native hoặc Native
* BLE Communication
* HTTP/REST client

### **API Server**

* Golang / Node.js / Python
* MongoDB / PostgreSQL
* JWT Authentication

---

## **7. Tính năng chính**

### **Trên EngPod**

* Học offline sau khi đồng bộ.
* Quiz với 4 nút A/B/C/D.
* Chấm điểm ngay lập tức.
* Lưu bài học + lưu tiến trình.
* Đồng bộ điểm với app.

### **Trên App**

* Duyệt bài học, xem điểm.
* Quản lý tài khoản.
* Gửi bài học sang EngPod.
* Nhận tiến trình từ EngPod.

### **Trên Server**

* Quản lý nội dung học tập.
* Xuất API cho app.
* Lưu tiến trình người dùng.

---

## **8. Ưu điểm của mô hình**

* EngPod hoạt động **gần như độc lập**, không phải phụ thuộc màn hình điện thoại.
* Tạo thói quen học bằng game, tăng hứng thú.
* Dễ mở rộng trên server: thêm nội dung mới cho mọi thiết bị.
* Trải nghiệm nhanh, đơn giản, trực tiếp.
* Học mọi lúc mọi nơi không cần Internet.

---

## **9. Hướng phát triển tương lai**

* Thêm chế độ luyện nghe (play audio từ ESP32 hoặc qua app).
* Thêm LED báo đúng/sai.
* Thêm rung (vibration motor).
* Học từ vựng bằng thẻ flash (flashcard mode).
* Chế độ luyện phát âm (microphone + gửi về app để AI chấm).
* OTA update firmware qua WiFi.
* Thêm chế độ multiplayer học chung.

---

Nếu bạn muốn, mình có thể viết thêm:

* Sơ đồ mạch EngPod
* Code mẫu cho ESP32
* Giao thức BLE chi tiết
* Thiết kế database cho hệ thống tập trung
