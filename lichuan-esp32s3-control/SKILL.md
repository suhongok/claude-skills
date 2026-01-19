---
name: lichuan-esp32s3-control
description: Lichuan DS_R 485 서보 드라이버를 ESP32-S3로 제어하는 메카넘휠 로봇 펌웨어 개발 스킬. RS485 Modbus RTU 통신, FreeRTOS 듀얼코어 구조, Bluepad32 게임패드 연동, 소프트웨어 가감속 제어 포함. PlatformIO + ESP-IDF + Arduino 컴포넌트 환경. Allturn 메카넘휠 이동로봇 프로젝트에 사용.
---

# Lichuan ESP32-S3 Control Skill

Lichuan DS_R 485 서보 드라이버 + ESP32-S3 기반 메카넘휠 로봇 제어 시스템.

## 개발 환경

- **MCU**: ESP32-S3 (USB CDC 네이티브)
- **프레임워크**: PlatformIO + ESP-IDF + Arduino 컴포넌트
- **서보 드라이버**: Lichuan DS_R 485 (Modbus RTU)
- **게임패드**: Bluepad32 (Xbox/PS 컨트롤러)
- **OS**: Ubuntu (esptool 업로드)

## 프로젝트 구조

```
project/
├── platformio.ini
├── sdkconfig.defaults      # Bluepad32 필수 설정
├── src/
│   ├── main.c              # ESP-IDF app_main (Bluepad32 초기화)
│   ├── sketch.cpp          # Arduino setup/loop
│   ├── config.h            # 핀 정의, 상수
│   ├── MecanumDrive485.*   # RS485 서보 드라이버 클래스
│   ├── ModeManager.*       # 모드 상태 머신
│   ├── bt_controller.*     # Bluepad32 게임패드
│   ├── kinematics.*        # 메카넘휠 역기구학
│   ├── odometry.*          # 오도메트리
│   └── rtos/
│       ├── rtos_config.h   # 태스크 설정, 공유 데이터
│       ├── rtos_init.cpp   # RTOS 초기화
│       ├── motor_task.cpp  # 모터 제어 (Core1)
│       ├── command_task.cpp
│       ├── bluepad32_task.cpp
│       ├── serial_task.cpp
│       └── odometry_task.cpp
└── components/             # Bluepad32, Arduino 등
```

## platformio.ini 템플릿

```ini
[platformio]
src_dir = src

[env]
platform = https://github.com/pioarduino/platform-espressif32/releases/download/54.03.21/platform-espressif32.zip
framework = espidf
monitor_speed = 115200

[env:esp32-s3-devkitc-1]
board = esp32-s3-devkitc-1
upload_speed = 921600
```

## 시스템 아키텍처

```
[Xbox Controller] --Bluetooth--> [ESP32-S3] --RS485--> [Lichuan Driver 1~4]
                                     │
                                     ├─ Core0: Bluepad32, Command, Serial
                                     └─ Core1: Motor Control (RS485 전담)
```

## 모드 시스템

| 모드 | 설명 | 서보 상태 |
|------|------|----------|
| NEUTRAL | 대기 상태 | OFF |
| GAMEPAD | Xbox 컨트롤러 제어 | ON |
| ROS2 | JSON 명령 (라즈베리파이) | ON |

- Xbox 버튼: NEUTRAL ↔ GAMEPAD 토글
- GAMEPAD 모드에서 JSON 명령 무시
- NEUTRAL에서 JSON 수신 시 → ROS2 모드 자동 전환

## 참조 문서

- **Modbus 서보 제어**: See [references/modbus_servo.md](references/modbus_servo.md)
- **듀얼코어 RTOS**: See [references/freertos_dual_core.md](references/freertos_dual_core.md)
- **소프트웨어 가감속**: See [references/software_ramp.md](references/software_ramp.md)
- **게임패드 연동**: See [references/bluepad32_gamepad.md](references/bluepad32_gamepad.md)
- **메카넘 키네마틱스**: See [references/mecanum_kinematics.md](references/mecanum_kinematics.md)

## 빌드 및 업로드

```bash
# 로컬 빌드
~/.platformio/penv/bin/pio run

# 라즈베리파이 경유 업로드 (USB CDC)
scp .pio/build/esp32-s3-*/*.bin pi@<IP>:/tmp/
ssh pi@<IP> "python3 -m esptool --chip esp32s3 --port /dev/ttyACM0 --baud 921600 \
  write_flash 0x0 /tmp/bootloader.bin 0x8000 /tmp/partitions.bin 0x10000 /tmp/firmware.bin"
```
