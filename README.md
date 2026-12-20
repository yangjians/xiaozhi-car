# 小智 AI 小车集成说明

硬件：ESP32-S3 N16R8 + INMP441 + MAX98357A + ST7789 1.54寸(240x240) + DRV8833 + 两个直流电机

## 接线

### 官方面包板方案（bread-compact-wifi-lcd，可刷官方240x240固件验证声光部分）
- INMP441：WS=GPIO4, SCK=GPIO5, SD=GPIO6, VDD=3.3V, L/R=GND
- MAX98357A：DIN=GPIO7, BCLK=GPIO15, LRC=GPIO16, Vin=3.3V/5V, SD拉高, 喇叭接Audio+/-
- ST7789：SCL=GPIO21, SDA=GPIO47, RES=GPIO45, DC=GPIO40, CS=GPIO41, BLK=GPIO42, VCC=3.3V

### DRV8833 电机
- AIN1=GPIO17, AIN2=GPIO13（左电机，AO1/AO2接电机）
- BIN1=GPIO8, BIN2=GPIO9（右电机，BO1/BO2接电机）
- EEP/SLP=GPIO12
- VM=电机电源单独供电（3-10V，如2节锂电池7.4V或5V），GND与ESP32共地
- VM旁并联470uF电容；电机两端可并联0.1uF瓷片电容减干扰

## 固件集成（电机部分需自己编译）

1. 克隆小智源码：git clone https://github.com/78/xiaozhi-esp32.git
2. 把 motor_controller.h 放到 main/boards/bread-compact-wifi-lcd/ 目录
3. 在 compact_wifi_board_lcd.cc 顶部加：#include "motor_controller.h"
4. 在板级类的 InitializeTools() 里加一行：static MotorController motor;
   （如果该文件里已有 InitializeTools，在函数内加；没有则仿照其他板子添加）
5. 编译刷机：python scripts/build.py bread-compact-wifi-lcd（按仓库当前文档为准）

## 语音控制
注册了5个MCP工具，配网激活后直接语音说：
- "前进" / "往前开两秒" -> self.car.forward
- "后退" -> self.car.backward
- "左转" / "右转" -> self.car.turn_left / turn_right
- "停" -> self.car.stop
每次移动带 duration_ms 自动停车，断网也不会一直跑。

## 注意
- 左右电机方向反了：交换该电机AO1/AO2两根线，或改代码里Move的正负号
- 速度太快/太慢：改语音指令里的speed，或在SetOne里做限幅
- ESP32反复重启：多半是电机电源干扰，检查共地、电容、电源是否独立
