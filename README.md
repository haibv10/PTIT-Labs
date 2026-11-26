# PTIT Labs

Tập hợp source phục vụ học tập và các project embedded. Mỗi thư mục là một Git submodule, liên kết đến repository gốc và giữ lịch sử riêng.

## Repositories

| Project | Nội dung |
| --- | --- |
| [Robot](./Robot) | ESP32 robot firmware với PlatformIO. |
| [STM32 Utils](./stm32Utils) | STM32 bootloader, FOTA và bài thực hành register. |
| [STM32 OTA](./ota) | STM32F1 UART bootloader, NodeMCU và host tool. |
| [Smart Fan](./smart_fan) | ESP32 điều khiển quạt IR và động cơ bằng giọng nói. |
| [Ôn Tập Thiết Kế Logic Số](./on_tap_thiet_ke_logic_so) | Bài tập và source HDL cho Thiết kế logic số. |
| [Ôn Tập Kỹ Thuật Vi Xử Lý](./on-tap-ky-thuat-vi-xu-ly) | Tài liệu và bài thực hành Kỹ thuật vi xử lý. |
| [Đồ Án Thiết Kế Hệ Thống Số](./do-an-thiet-ke-he-thong-so) | RISC-V RV32I SoC 5 tầng pipeline trên FPGA Tang Nano 9K. |
| [Hệ Thống Nhúng](./he-thong-nhung) | Mạng CAN 3 node STM32 với FreeRTOS: sensor, actuator, gateway. |

## Clone

```bash
git clone --recurse-submodules https://github.com/haibv10/PTIT-Labs.git
```

Với bản clone đã có, khởi tạo các submodule bằng:

```bash
git submodule update --init --recursive
```

## License

Repository này dùng [MIT License](./LICENSE). License trong từng submodule do repository gốc quy định.
