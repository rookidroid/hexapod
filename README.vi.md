# Hexapod · Tự chế robot sáu chân

Từ tệp in 3D đến bước đi đầu tiên với ESP32. Mỗi chân có ba khớp điều khiển độc lập. Sáu chân dùng tổng cộng **18 servo**, tương ứng 18 bậc tự do.

## 01 · Chọn khung và servo

| Nougat | Mochi | Macaroon |
|---|---|---|
| ![Nougat](robots/nougat/images/nougat_1.jpg) | ![Mochi](robots/mochi/images/hexapod_photo.jpg) | ![Macaroon](robots/macaroon/images/hexapod-macaroon.jpg) |
| 18 × 21G kỹ thuật số | 18 × MG92B micro | 18 × loại 25 kg kỹ thuật số |
| 38 / 54 / 97 mm | 36 / 44 / 85 mm | 62 / 76 / 132 mm |
| 2 × 18650 · 2S1P | 2 × 18650 · 2S | 4 × 18650 · 2S2P |
| [Tệp in Nougat](robots/nougat/3d%20print/) | [Tệp in Mochi](robots/mochi/3d%20print/) | [Tệp in Macaroon](robots/macaroon/3d%20print/) |

Ba kích thước lần lượt là chiều dài các đoạn **coxa** (hông), **femur** (đùi) và **tibia** (cẳng chân), tính từ thân ra ngoài. Mochi có các đoạn chân ngắn nhất. Nếu đã có servo, hãy kiểm tra kích thước vỏ, tai bắt vít và trục trước khi chọn bộ tệp in. Cả ba mẫu dùng servo góc 180°.

> **Riêng Macaroon** dùng nguồn pin trực tiếp cho servo. Chọn đúng bo Macaroon và servo chịu được 8,4 V khi pin đầy. “25 kg” là cách dự án gọi loại servo, không phải tải trọng robot. Dự án chưa công bố tải hữu ích hay thời lượng pin chuẩn.

## 02 · Chuẩn bị linh kiện

Cho một robot, cần một bo điều khiển đúng mẫu tích hợp ESP32 và hai mạch PWM PCA9685, 18 servo cùng loại, một công tắc SPST Ø12 mm và một bộ pin đúng cấu hình ở trên với giá đỡ và đầu nối tương thích. Chuẩn bị lục giác, tua vít nhỏ, cáp USB truyền dữ liệu và hộp kê chắc chắn.

| Chi tiết | Số lượng | Vị trí |
|---|---:|---|
| Vít lục giác M2 × 6 mm | 36 | Cố định servo |
| Vít đầu chìm M2 × 12 mm | 180 | Ghép khung |
| Đai ốc lục giác M2 | 216 | Giữ vít |
| Chốt inox 304 M4 × 6 mm | 18 | Trục khớp |
| Vòng bi MR74-2RS | 18 | Trong 4 mm, ngoài 7 mm, dày 2,5 mm |

**Nguồn điện.** Tài liệu dùng cell Li-ion 3,7 V, khuyến nghị từ 2.000 mAh mỗi cell. Cả ba bộ pin đều có điện áp danh định 7,4 V và khi đầy là 8,4 V. Đây là điện áp của bộ pin. Kiểm tra điện áp đầu ra của bo trước khi nối servo, nhất là khi thay bo hoặc thay loại servo.

> **An toàn pin.** Ưu tiên bộ pin 2S hoàn chỉnh có mạch bảo vệ, đúng dòng tải và đầu cắm. Tránh cell rời tháo từ bộ pin cũ. Dùng bộ sạc tương thích theo hướng dẫn nhà sản xuất và luôn giám sát khi sạc. Ngắt nguồn trước khi đổi dây, kiểm tra cực âm và dương hai lần trước khi bật. [Cảnh báo về pin 18650 của CPSC](https://www.cpsc.gov/Newsroom/News-Releases/2021/CPSC-Issues-Consumer-Safety-Warning-Serious-Injury-or-Death-Can-Occur-if-Lithium-Ion-Battery-Cells-Are-Separated-from-Battery-Packs-and-Used-to-Power-Devices)

## 03 · In thử một chân

Mở STL hoặc dự án Bambu Studio trong thư mục tệp in của mẫu đã chọn. Dùng PLA hoặc PETG cho khung và TPU cho đầu bàn chân. Bắt đầu với lớp **0,2 mm**, độ đặc **20–30%**. Xem trước các lớp nhô ra để đặt gối đỡ khi cần. In thử một bộ khớp, đùi và bàn chân, kiểm tra độ khít của servo, chốt và vòng bi rồi mới in đủ sáu bộ.

| Cụm | Tên chi tiết và số lượng cho cả robot |
|---|---|
| Thân | body_base ×1, body_side ×6, body_top ×1, body_head ×1, body_servo_side ×12 |
| Khoang pin | body_battery ×1 cho Nougat và Macaroon, body_battery_top ×1 cho Mochi |
| Khớp | joint_bottom ×12, joint_cross ×6, joint_top ×12 |
| Chân | leg_bottom ×6, leg_side ×12, leg_top ×6 |
| Bàn chân | foot_bottom ×6, foot_top ×6, foot_ground ×6, foot_tip ×6 |
| Tùy chọn | fence ×1 cho Macaroon |

## 04 · Nạp chương trình ESP32

1. [Tải mã nguồn ZIP](https://github.com/netzerolabs/hexapod/archive/refs/heads/main.zip), giải nén và giữ nguyên cấu trúc thư mục. Cài [Arduino IDE 2.x](https://www.arduino.cc/en/software).
2. Vào **File → Preferences → Additional Boards Manager URLs** và thêm địa chỉ dưới đây. Mở **Boards Manager**, cài **esp32 by Espressif Systems**. Trong **Library Manager**, cài **Adafruit PWM Servo Driver Library** cùng các thư viện phụ thuộc.

```text
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

3. Mở [hexapod_esp32.ino](software/hexapod_esp32/hexapod_esp32.ino). Trong [robot.h](software/hexapod_esp32/robot.h), chỉ để một dòng dưới đây hoạt động. Thêm `//` trước hai dòng còn lại. Bản gốc chọn Nougat.
4. Với bo tham chiếu, chọn **ESP32 Dev Module**, tốc độ nạp **115200**, Flash Frequency **80 MHz**, Partition Scheme **Default 4MB with spiffs**. Cắm USB, chọn **Tools → Port** rồi nhấn **Upload**.
5. Mở **Serial Monitor** ở **115200 baud**. Đối chiếu tên sau chữ `Robot` với khung đang lắp và ghi lại IP. Nếu tên sai, sửa lựa chọn rồi nạp lại trước khi chạy servo.

| Mẫu | Dòng giữ lại | Wi-Fi mặc định |
|---|---|---|
| Nougat | `#define ROBOT_NOUGAT` | `hexapod_nougat` |
| Mochi | `#define ROBOT_MOCHI` | `hexapod` |
| Macaroon | `#define ROBOT_MACAROON` | `hexapod_macaroon` |

## 05 · Đấu dây và đặt tâm servo

Nhìn từ trên xuống, đầu robot hướng ra xa bạn. L là bên trái, R là bên phải. Đánh dấu chân 1, 2, 3 từ trước ra sau. Gắn nhãn từng dây trước khi luồn vào thân. **Các số trong ba cột cuối là kênh PCA9685**, tra theo [config.h](software/hexapod_esp32/config.h).

| Chân | PCA9685 | Hông | Đùi | Cẳng |
|---|---|---:|---:|---:|
| L1 | 0x40 | 1 | 2 | 3 |
| L2 | 0x40 | 5 | 6 | 7 |
| L3 | 0x40 | 9 | 8 | 10 |
| R1 | 0x41 | 10 | 9 | 8 |
| R2 | 0x41 | 13 | 14 | 15 |
| R3 | 0x41 | 7 | 6 | 5 |

Chân cho phép xuất PWM tác động ở mức thấp, GPIO 19 cho bên trái và GPIO 26 cho bên phải. Khi đã ngắt nguồn, đối chiếu tín hiệu, nguồn và mass theo ký hiệu trên bo. Mở sơ đồ đúng phiên bản để xem chiều đầu cắm.

[Sơ đồ Nougat](robots/nougat/images/controller_connections.jpg) · [Sơ đồ Mochi](robots/mochi/images/controller_connections.jpg) · [Macaroon mặt 1](robots/macaroon/images/macaroon_connection_1.jpg) · [Macaroon mặt 2](robots/macaroon/images/macaroon_connection_2.jpg)

> **Robot có thể tự đứng lên ngay khi thiết bị kết nối Wi-Fi.** Cố định các servo chưa gắn tay đòn hoặc kê thân để chân chuyển động tự do. Đưa tay ra khỏi khớp, để công tắc trong tầm với. Nếu chuyển động bất thường, ngắt nguồn ngay.

Bật bo, kết nối Wi-Fi 2,4 GHz theo bảng trên bằng mật khẩu mặc định `hexapod_1234`. Giữ kết nối dù điện thoại báo mạng không có Internet. Mở [192.168.4.1](http://192.168.4.1/) rồi chọn **Calibrate → Enter calibration**. Servo về 90° cộng giá trị bù đã lưu. Kiểm tra giá trị cũ nếu dùng lại bo. Ngắt nguồn và giữ nguyên góc trục khi lắp tay đòn.


## 06 · Lắp thân và sáu chân

1. **Thân.** Đặt đế đúng hướng đầu robot. Lắp giá bên và các servo hông trước khi đậy nắp. Đặt bo, công tắc và khoang pin vào vị trí. Chừa dây đủ cho khớp xoay, tránh kẹp dưới nắp.
2. **Khớp.** Chia linh kiện thành ba bộ chuẩn và ba bộ đối xứng. Ghép hai mặt khớp với thanh ngang. Đặt vòng bi vào đúng ổ, luồn chốt thẳng. Nếu chốt mắc, kiểm tra ba via và độ đồng tâm trước khi tiếp tục.
3. **Đùi.** Ghép hai má bên với phần trên và dưới. Lắp servo theo ảnh động, xoay thử phần khớp tự do trước khi nối tay đòn. Tránh ép trục servo quay bằng tay.
4. **Bàn chân.** Ghép phần trên, dưới và đế tiếp đất, gắn đầu TPU. Mỗi bàn chân phải cùng chiều với cụm khớp tương ứng trong bảng.
5. **Ghép vào thân.** Lắp từng chân đã đánh dấu, giữ tư thế trung tính. Gá tay đòn lên trục, để vít tâm đủ lỏng để có thể chỉnh lại. Kiểm tra hành trình dây và cắm lại đúng kênh nếu đã tháo dây.

| Mẫu | Khớp và bàn chân chuẩn | Khớp và bàn chân đối xứng |
|---|---|---|
| Nougat | **L1**, R2, R3 | **R1**, L2, L3 |
| Mochi và Macaroon | R1, R2, R3 | L1, L2, L3 |

**Ảnh động lắp ráp.** Chọn cụm cần xem trong hàng của robot đang làm. Các liên kết này cần Internet.

| Mẫu | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| [Nougat](robots/nougat/) | [Thân](robots/nougat/images/assembly_body.gif) | [Khớp](robots/nougat/images/assembly_joint.gif) | [Chân](robots/nougat/images/assembly_leg.gif) | [Bàn chân](robots/nougat/images/assembly_foot.gif) | [Toàn bộ](robots/nougat/images/assembly_whole.gif) |
| [Mochi](robots/mochi/) | [Thân](robots/mochi/images/assembly_body.gif) | [Khớp](robots/mochi/images/assembly_joint.gif) | [Chân](robots/mochi/images/assembly_leg.gif) | [Bàn chân](robots/mochi/images/assembly_foot.gif) | [Toàn bộ](robots/mochi/images/assembly_whole.gif) |
| [Macaroon](robots/macaroon/) | [Thân](robots/macaroon/images/assembly_body.gif) | [Khớp](robots/macaroon/images/assembly_joint.gif) | [Chân](robots/macaroon/images/assembly_leg.gif) | [Bàn chân](robots/macaroon/images/assembly_foot.gif) | [Toàn bộ](robots/macaroon/images/assembly_whole.gif) |

## 07 · Cân chỉnh 18 khớp

Kê thân thật chắc, để cả sáu chân rời mặt bàn. Bật nguồn, kết nối lại và vào **Calibrate → Enter calibration**. Chỉnh lần lượt L1, L2, L3 rồi R1, R2, R3. Mỗi chân làm từ trong ra ngoài.

- **Khớp 1 – hông.** Nhìn từ trên, đoạn hông vuông góc với cạnh thân tại điểm gắn.
- **Khớp 2 – đùi.** Nhìn ngang, đùi song song với mặt bàn khi thân nằm ngang.
- **Khớp 3 – cẳng.** Cẳng chân tạo góc 90° với đùi.

| Mẫu | Nhìn từ trước | Nhìn từ trên |
|---|---|---|
| Nougat | [Mặt trước](robots/nougat/images/calibration_1.jpg) | [Mặt trên](robots/nougat/images/calibration_2.jpg) |
| Mochi | [Mặt trước](robots/mochi/images/calibration_1.jpg) | [Mặt trên](robots/mochi/images/calibration_2.jpg) |
| Macaroon | [Mặt trước](robots/macaroon/images/calibration_1.jpg) | [Mặt trên](robots/macaroon/images/calibration_2.jpg) |

1. Dùng **+ / −** chỉnh từng nấc, quan sát phản ứng ngay. Một nấc xấp xỉ 0,44°. Giao diện giới hạn mức bù trong ±100 nấc.
2. Nếu cần bù quá **25 nấc** theo một trong hai chiều, ngắt điện, đặt lại tay đòn lệch một răng theo hướng cần sửa. Bật lại, đưa mức bù về gần 0 và tinh chỉnh.
3. Nhấn **Save to robot**, chờ thông báo **Offsets saved to flash!**. Nút **Reload** chỉ đọc lại giá trị đang dùng. Thoát bằng **Exit**, chờ robot về tư thế nghỉ.
4. Ngắt nguồn, siết vít tâm của cả 18 tay đòn. Bật lại trên giá kê, kiểm tra tư thế và xác nhận các giá trị bù vẫn còn sau khi khởi động.

## 08 · Chạy thử và điều khiển

Đặt robot trên nền phẳng, thoáng, cách xa mép bàn. Mở **Drive**, hạ **Gait speed** về 20% để thử. Mặc định sau khi bật là 60%, dải điều chỉnh 20–100%. Nhấn tiến thật ngắn rồi thả. Quan sát sáu điểm tiếp đất trước khi thử lùi và xoay. Nếu thân nghiêng hoặc chân kéo lê, dừng và kiểm tra đúng chân đó.

| Điều khiển | Tác dụng |
|---|---|
| Giữ vòng trong | Đi theo tám hướng, thả để dừng |
| Vòng ngoài | Tiến hoặc lùi nhanh, xoay tại chỗ |
| W A S D hoặc phím mũi tên | Di chuyển |
| Q / E và phím cách | Xoay trái / phải và dừng |
| Relax / Wake | Thả lỏng / kích hoạt servo. Đỡ thân trước khi thả lỏng |

**Wi-Fi gia đình.** Chọn **WiFi → Scan for networks**, chọn mạng 2,4 GHz tin cậy, nhập mật khẩu và nhấn **Save and reboot**. Trở lại cùng mạng, mở `http://hexapod-nougat.local/`, thay nougat bằng mochi hoặc macaroon theo mẫu, hoặc dùng IP trên Serial Monitor. Nếu sau 10 giây chưa kết nối được, robot sẽ phát lại Wi-Fi riêng. Khi dùng mạng gia đình, lần mở trang hoặc gói UDP đầu tiên có thể kích hoạt động tác đứng lên.

**Thông số điều khiển.** Cổng UDP 1234 dùng gói little-endian. Lệnh dáng đi 0xA5 dài 6–7 byte, hết hạn sau 500 ms. Gói tư thế 0xA6 dài 44 byte điều khiển 18 khớp ở 50 Hz, trở về chờ sau 1 giây mất dữ liệu. Gói 0xA7 quản lý phiên, 0xA8 hỏi phiên bản. Xem [giao thức ESP32](software/hexapod_esp32/README.md) và [công cụ tạo dáng đi](software/path_tool/README.md).

## 09 · Xử lý sự cố

| Triệu chứng | Kiểm tra theo thứ tự |
|---|---|
| Không nạp được | Đổi cáp dữ liệu, kiểm tra cổng và loại bo. Thử giữ BOOT khi bắt đầu nạp. |
| Mất cả một bên chân | Tắt nguồn, kiểm tra đầu nối, địa chỉ I²C và chân cho phép PWM của bên đó. |
| Một khớp chạy sai | Ngắt nguồn. Đối chiếu nhãn dây, thứ tự kênh L3 hoặc R1, chiều khớp và răng tay đòn. |
| Bước lệch sau khi bật lại | Kiểm tra đúng mẫu khi khởi động, vít tâm và thông báo lưu bù. Xem lại cặp chân trước Nougat. |
| Không mở được trang | Kiểm tra đang dùng mạng riêng hay mạng gia đình. Dùng HTTP với IP in ra trên Serial Monitor. |
| Không nạp qua Wi-Fi | Nạp USB lần đầu. Khởi động lại, chưa gửi lệnh chạy, chọn Tools → Port → Network Ports rồi Upload. Kê thân vì servo sẽ thả lỏng. |

**Trước khi dùng chung mạng**, đổi mật khẩu điểm truy cập `APPSK` và đặt `OTA_PASSWORD` trong config.h rồi nạp lại. OTA mặc định chưa đặt mật khẩu. Giữ thông tin riêng ngoài kho công khai.

---

Bản hướng dẫn tiếng Việt dựa trên tài liệu và firmware [netzerolabs/hexapod](https://github.com/netzerolabs/hexapod) tại [46124ed](https://github.com/netzerolabs/hexapod/tree/46124edb780998b03161fa5e52f11a5dce17e15f). Thiết kế, ảnh và phần mềm gốc © 2024 đến nay [Rookidroid](https://rookidroid.com/). [Giấy phép GNU GPL v3](LICENSE). Hướng dẫn tập trung vào ESP32. Firmware Pico W cũ đã dừng bảo trì.
