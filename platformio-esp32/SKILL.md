---
name: platformio-esp32
description: PlatformIO + Arduino 기반 ESP32-S3 펌웨어 개발 스킬. FreeRTOS 멀티태스크 구조, USB CDC 시리얼 통신, Bluepad32 게임패드 연동을 포함. Ubuntu 환경에서 esptool 빌드/업로드, GitHub 코드 관리 워크플로우 지원. ESP32-S3 mecanum wheel 로봇, CAN Bus, 서보/스테퍼 모터 제어, ROS2 micro-ROS 연동 프로젝트에 사용.
---

# PlatformIO ESP32-S3 Development Skill

## 개발 환경

- **OS**: Ubuntu
- **IDE**: PlatformIO (VSCode 또는 CLI)
- **보드**: ESP32-S3 (USB CDC 네이티브 지원)
- **업로드**: esptool via USB CDC
- **버전관리**: GitHub

## 프로젝트 구조

```
project/
├── platformio.ini
├── src/
│   ├── main.cpp
│   ├── tasks/           # FreeRTOS 태스크 모듈
│   ├── drivers/         # 하드웨어 드라이버
│   └── config/          # 핀 정의, 설정
├── include/
├── lib/                 # 프로젝트 로컬 라이브러리
└── docs/               # 개발 문서 (GitHub 업로드용)
```

## platformio.ini 기본 템플릿

```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
monitor_speed = 115200
upload_speed = 921600

; USB CDC 설정
build_flags = 
    -DARDUINO_USB_MODE=1
    -DARDUINO_USB_CDC_ON_BOOT=1
    -DCORE_DEBUG_LEVEL=3

; FreeRTOS 설정
board_build.partitions = default_16MB.csv

lib_deps = 
    bluepad32
    ; 추가 라이브러리
```

## FreeRTOS 태스크 구조 패턴

### 기본 태스크 템플릿

```cpp
#include <Arduino.h>
#include <freertos/FreeRTOS.h>
#include <freertos/task.h>

// 태스크 핸들
TaskHandle_t taskHandle = NULL;

// 태스크 함수
void taskFunction(void *parameter) {
    TickType_t xLastWakeTime = xTaskGetTickCount();
    const TickType_t xFrequency = pdMS_TO_TICKS(10); // 10ms 주기
    
    while (true) {
        // 태스크 로직
        
        vTaskDelayUntil(&xLastWakeTime, xFrequency);
    }
}

void setup() {
    Serial.begin(115200);
    
    xTaskCreatePinnedToCore(
        taskFunction,    // 태스크 함수
        "TaskName",      // 태스크 이름
        4096,            // 스택 크기
        NULL,            // 파라미터
        1,               // 우선순위
        &taskHandle,     // 핸들
        1                // 코어 (0 또는 1)
    );
}

void loop() {
    vTaskDelay(portMAX_DELAY); // loop 비활성화
}
```

### 멀티태스크 구조 (권장)

```cpp
// 코어 할당 전략
// Core 0: 통신, 센서 읽기 (비실시간)
// Core 1: 모터 제어, 실시간 처리

// 태스크 우선순위
#define PRIORITY_MOTOR_CONTROL  5  // 최고
#define PRIORITY_SENSOR_READ    3
#define PRIORITY_COMMUNICATION  2
#define PRIORITY_LOGGING        1  // 최저
```

## Bluepad32 게임패드 연동

```cpp
#include <Bluepad32.h>

ControllerPtr myControllers[BP32_MAX_GAMEPADS];

void onConnectedController(ControllerPtr ctl) {
    for (int i = 0; i < BP32_MAX_GAMEPADS; i++) {
        if (myControllers[i] == nullptr) {
            myControllers[i] = ctl;
            break;
        }
    }
}

void onDisconnectedController(ControllerPtr ctl) {
    for (int i = 0; i < BP32_MAX_GAMEPADS; i++) {
        if (myControllers[i] == ctl) {
            myControllers[i] = nullptr;
            break;
        }
    }
}

void processGamepad(ControllerPtr ctl) {
    if (ctl->isGamepad()) {
        int16_t axisX = ctl->axisX();     // -511 ~ 512
        int16_t axisY = ctl->axisY();
        int16_t axisRX = ctl->axisRX();
        int16_t axisRY = ctl->axisRY();
        uint16_t buttons = ctl->buttons();
    }
}

void setup() {
    BP32.setup(&onConnectedController, &onDisconnectedController);
    BP32.enableVirtualDevice(false);
}
```

## USB CDC 시리얼 통신

```cpp
// USB CDC는 Serial 객체로 자동 매핑
void setup() {
    Serial.begin(115200);
    while (!Serial) { delay(10); } // USB 연결 대기
}

// 디버그 매크로
#define DEBUG_PRINT(fmt, ...) Serial.printf("[%lu] " fmt "\n", millis(), ##__VA_ARGS__)
```

## 빌드 및 업로드 (Ubuntu CLI)

```bash
# 빌드
pio run

# 업로드 (USB CDC)
pio run -t upload

# 시리얼 모니터
pio device monitor

# 클린 빌드
pio run -t clean && pio run
```

## GitHub 워크플로우

### 커밋 메시지 컨벤션
```
feat: 새 기능 추가
fix: 버그 수정
refactor: 코드 리팩토링
docs: 문서 업데이트
test: 테스트 추가
```

### 개발 문서화
- `docs/` 폴더에 개발 과정에서 얻은 지식 기록
- 하드웨어 연결도, 핀맵, 트러블슈팅 정리

## 참고 자료

- **CAN Bus**: See [references/can_bus.md](references/can_bus.md)
- **모터 제어**: See [references/motor_control.md](references/motor_control.md)
- **micro-ROS**: See [references/micro_ros.md](references/micro_ros.md)
