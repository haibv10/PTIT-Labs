# PTIT Source Archive

Tập hợp source phục vụ học tập và các project embedded. Mỗi thư mục là một Git submodule, liên kết đến repository gốc và giữ lịch sử riêng.

## Repositories

| Project | Nội dung |
| --- | --- |
| [Robot](./Robot) | ESP32 robot firmware với PlatformIO. |
| [stm32Utils](./stm32Utils) | STM32 bootloader, FOTA và bài thực hành register. |
| [ota](./ota) | STM32F1 UART bootloader, NodeMCU và host tool. |
| [smart_fan](./smart_fan) | ESP32 điều khiển quạt IR và động cơ bằng giọng nói. |
| [on_tap_thiet_ke_logic_so](./on_tap_thiet_ke_logic_so) | Bài tập và source HDL cho Thiết kế logic số. |
| [on-tap-ky-thuat-vi-xu-ly](./on-tap-ky-thuat-vi-xu-ly) | Tài liệu và bài thực hành Kỹ thuật vi xử lý. |
| [ky-thuat-vi-xu-ly](./ky-thuat-vi-xu-ly) | STM32F103 robot firmware. |
| [do-an-thiet-ke-he-thong-so](./do-an-thiet-ke-he-thong-so) | RISC-V RV32I SoC trên FPGA. |
| [he-thong-nhung](./he-thong-nhung) | Bài tập STM32F103 cho môn Hệ thống nhúng. |

## Clone

```bash
git clone --recurse-submodules https://github.com/haixauxa/ptit-source-archive.git
```

Với bản clone đã có, khởi tạo các submodule bằng:

```bash
git submodule update --init --recursive
```

## License

Repository này dùng [MIT License](./LICENSE). License trong từng submodule do repository gốc quy định.
