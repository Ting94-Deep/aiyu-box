# AI 小盒子 · 接线表（bread-compact-wifi-lcd）

来源：xiaozhi-esp32 官方 `main/boards/bread-compact-wifi-lcd/config.h`（2026-11-22 取）。
固件：`bread-compact-wifi-lcd`，屏走 `CONFIG_LCD_ST7789_240X320`（默认）。

## 屏：2.4 寸 ST7789 240×320 4-SPI（8 针）

| 屏脚 | ESP32-S3 | 说明 |
|---|---|---|
| VCC | 3.3V | 别接 5V |
| GND | GND | |
| SCL | GPIO21 | SPI CLK |
| SDA | GPIO47 | SPI MOSI |
| RES | GPIO45 | 复位，strapping 脚；刷机失败先拔这根 |
| DC | GPIO40 | 数据/命令 |
| CS | GPIO41 | 片选（OLED 版这里原来是 SDA，接屏后不接 OLED） |
| BLK | GPIO42 | 背光，接 GPIO42（不是 3V3）：固件里 `DISPLAY_BACKLIGHT_PIN` 就是 GPIO42，接上才能调亮度/关背光 |

## 麦：INMP441（I2S）

| 麦脚 | ESP32-S3 |
|---|---|
| VDD | 3.3V |
| GND | GND |
| L/R | GND（左声道） |
| WS | GPIO4 |
| SCK | GPIO5 |
| SD | GPIO6 |

## 功放：MAX98357A（I2S）

| 功放脚 | ESP32-S3 |
|---|---|
| VIN | 5V（VBUS） |
| GND | GND |
| DIN | GPIO7 |
| BCLK | GPIO15 |
| LRC | GPIO16 |
| SD | 悬空或 3.3V（默认左声道使能） |
| GAIN | 悬空（默认 9dB） |
| 喇叭 +/− | 2W 8Ω |

## 冲突检查

占用的 GPIO：4/5/6（麦）、7/15/16（功放）、21/40/41/42/45/47（屏）、0（BOOT）、48（板载 LED）。
无重叠。原 OLED 的 41/42 在 lcd 版里被 CS/BLK 占用，刷 lcd 固件后 OLED 不能再用。

## 上电顺序

1. 先只接屏，3.3V 通电，看是否亮、是否花屏
2. 再接麦，唤醒词测试
3. 功放到了最后接，VIN 用 5V
