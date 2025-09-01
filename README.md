# 🚀 UART over RJ45

---

## 🎯 Mục tiêu

Thiết kế module chuyển đổi USB sang UART chuẩn RS-232 và truyền tín hiệu qua cáp RJ45 

Sử dụng CP2102N chuyển USB sang UART TTL, MAX3221 chuyển UART TTL lên RS-232.

---

## 🔧 Thành phần chính

- **CP2102N**: USB → UART TTL
- **MAX3221**: UART TTL → RS-232
- **RJ45 Shielded Connector**: Cổng vật lý truyền tín hiệu RS-232 qua cáp mạng

---

## ⚙️ Nguyên lý hoạt động

1. USB máy tính → CP2102N (USB → UART TTL)
2. UART TTL → MAX3221 (UART TTL → RS-232)
3. RS-232 → RJ45 → thiết bị nhận
4. Chung GND đảm bảo tín hiệu ổn định

---

## 📐 Sơ đồ nguyên lý

<img width="1578" height="778" alt="image" src="https://github.com/user-attachments/assets/1d3bc6a4-a0a1-43f1-aac5-2b5f918d6557" />

---

## 🖥️ PCB Design
Top Layer:

<img width="1086" height="441" alt="image" src="https://github.com/user-attachments/assets/d9a0e9c1-6845-44a6-b1fa-594042f63217" />

---
Bottom Layer:

<img width="1379" height="510" alt="image" src="https://github.com/user-attachments/assets/44cb9e3e-a579-41ed-af40-eedbdf8ddbdc" />

---
3D Model: 

<img width="1421" height="487" alt="image" src="https://github.com/user-attachments/assets/1679640a-855a-4615-bfe3-17fa73c4a51a" />


## ✔️ Kiểm tra & đánh giá

- Kiểm tra kết nối USB → UART bằng phần mềm terminal (Putty, RealTerm…)
- Đo tín hiệu RS-232 bằng oscilloscope
- Test truyền dữ liệu qua cáp RJ45 dài
- Đánh giá độ ổn định khi hoạt động lâu dài

---
