# Bluepad32 게임패드 연동

## sdkconfig.defaults 필수 설정

```ini
# Bluetooth
CONFIG_BT_ENABLED=y
CONFIG_BT_CONTROLLER_ONLY=y

# Bluepad32
CONFIG_BLUEPAD32_PLATFORM_CUSTOM=y
CONFIG_BLUEPAD32_MAX_DEVICES=4
CONFIG_BLUEPAD32_USB_CONSOLE_ENABLE=y  # Serial 대신 Console 사용
CONFIG_BLUEPAD32_ENABLE_VIRTUAL_DEVICE_BY_DEFAULT=n

# Arduino
CONFIG_AUTOSTART_ARDUINO=n
CONFIG_ARDUINO_SELECTIVE_COMPILATION=y
CONFIG_ARDUINO_SELECTIVE_BLE=n
CONFIG_ARDUINO_SELECTIVE_BluetoothSerial=n
```

## 초기화 (main.c)

```c
#include <btstack_port_esp32.h>
#include <btstack_run_loop.h>
#include <arduino_platform.h>
#include <uni.h>

int app_main(void) {
    btstack_init();
    uni_platform_set_custom(get_arduino_platform());
    uni_init(0, NULL);
    btstack_run_loop_execute();  // 블로킹 (RTOS에서 실행)
    return 0;
}
```

## 콜백 구조

```cpp
#include <Bluepad32.h>

static ControllerPtr myControllers[BP32_MAX_GAMEPADS];

void onConnectedController(ControllerPtr ctl) {
    for (int i = 0; i < BP32_MAX_GAMEPADS; i++) {
        if (myControllers[i] == nullptr) {
            myControllers[i] = ctl;
            Console.printf("[BT] Controller %d connected\n", i);
            break;
        }
    }
}

void onDisconnectedController(ControllerPtr ctl) {
    for (int i = 0; i < BP32_MAX_GAMEPADS; i++) {
        if (myControllers[i] == ctl) {
            myControllers[i] = nullptr;
            Console.printf("[BT] Controller %d disconnected\n", i);
            break;
        }
    }
}

void setup() {
    BP32.setup(&onConnectedController, &onDisconnectedController);
    BP32.enableVirtualDevice(false);
}

void loop() {
    BP32.update();  // 필수: 매 루프 호출
}
```

## 조이스틱 정규화

### 기본 범위

```
axisX(), axisY(), axisRX(), axisRY(): -512 ~ +512
throttle(), brake(): 0 ~ 1023
```

### 데드존 보상 정규화

```cpp
/**
 * 조이스틱 값 정규화 (-512~+512 → -1.0~+1.0)
 * 데드존 보상: 데드존 이후부터 0~1 매핑
 */
static float normalizeAxis(int16_t value, int16_t deadzone) {
    if (abs(value) < deadzone) {
        return 0.0f;
    }
    
    float sign = (value > 0) ? 1.0f : -1.0f;
    float absVal = abs(value);
    
    // 데드존 보상: (value - deadzone) / (max - deadzone)
    float normalized = (absVal - deadzone) / (512.0f - deadzone);
    
    return sign * constrain(normalized, 0.0f, 1.0f);
}

// 트리거 정규화 (0~1023 → 0.0~1.0)
static float normalizeTrigger(uint16_t value) {
    return constrain(value / 1023.0f, 0.0f, 1.0f);
}
```

## 버튼 엣지 감지

### miscButtons 비트맵

```
Xbox 컨트롤러 miscButtons():
  bit 0 (0x01): Xbox/Guide 버튼
  bit 1 (0x02): Back/Select
  bit 2 (0x04): Start/Menu
```

### 상승 엣지 감지

```cpp
static bool prevStartState = false;

void processButtons(ControllerPtr ctl) {
    uint8_t misc = ctl->miscButtons();
    
    // Xbox 버튼 (bit 0) 엣지 감지
    bool currentStart = (misc & 0x01) != 0;
    
    if (currentStart && !prevStartState) {
        // 버튼 눌림 (상승 엣지)
        onXboxButtonPressed();
    }
    
    prevStartState = currentStart;
}
```

## Drift 문제 해결

### 문제 현상

```
⚠️ 조이스틱 놓아도 중립 복귀 안됨
   - 왼쪽 X축: 51~70 사이 걸림
   - 오른쪽 X축: 비슷한 문제
   → 작은 입력이 RPM으로 변환되어 저속 회전 지속
```

### 해결: 정규화 후 클램핑

```cpp
// config.h
#define NORMALIZED_INPUT_THRESHOLD   0.05f  // 5%

// bt_controller.cpp
float normLY = normalizeAxis(-ly, deadzone);  // Y축 반전
float normLX = normalizeAxis(lx, deadzone);
float normRX = normalizeAxis(rx, deadzone);

// Drift 방지: 정규화 후 5% 이하 무시
if (fabsf(normLY) < NORMALIZED_INPUT_THRESHOLD) normLY = 0;
if (fabsf(normLX) < NORMALIZED_INPUT_THRESHOLD) normLX = 0;
if (fabsf(normRX) < NORMALIZED_INPUT_THRESHOLD) normRX = 0;
```

## 트리거 필터링

### 문제

```
⚠️ RT 트리거 노이즈: 손 떨림으로 값이 흔들림
   → 속도 배율이 불안정하게 변함
```

### 해결: 저역통과 필터

```cpp
static float filteredSpeedScale = 0.2f;
const float SPEED_SCALE_ALPHA = 0.3f;  // 필터 계수 (작을수록 부드러움)

void processSpeedScale(float rawScale) {
    // 최소값 보장 (트리거 안 누르면 기본 20%)
    if (rawScale < 0.05f) rawScale = 0.2f;
    
    // 저역통과 필터: new = old + alpha * (raw - old)
    filteredSpeedScale += SPEED_SCALE_ALPHA * (rawScale - filteredSpeedScale);
}
```

## Console vs Serial

### ⚠️ 중요: Bluepad32 사용 시 Serial 충돌

```cpp
// ❌ 잘못됨: Serial 사용
Serial.println("Hello");  // Bluepad32와 충돌

// ✅ 올바름: Console 사용
#define LOG Console
LOG.println("Hello");
```

### 이유

- Bluepad32는 USB CDC를 Console로 사용
- `CONFIG_BLUEPAD32_USB_CONSOLE_ENABLE=y` 설정 필요
- Serial 객체는 Bluepad32 내부에서 사용됨

## 전체 입력 처리 예시

```cpp
struct GamepadInput {
    bool connected;
    bool hasInput;
    bool startPressed;
    float vx, vy, omega;
    float speedScale;
};

bool getGamepadInput(GamepadInput& input) {
    // 초기화
    memset(&input, 0, sizeof(input));
    
    // 연결된 컨트롤러 찾기
    ControllerPtr ctl = nullptr;
    for (int i = 0; i < BP32_MAX_GAMEPADS; i++) {
        if (myControllers[i] && myControllers[i]->isConnected()) {
            ctl = myControllers[i];
            break;
        }
    }
    
    if (!ctl) return false;
    input.connected = true;
    
    if (!ctl->isGamepad()) return true;
    
    // 버튼 처리
    uint8_t misc = ctl->miscButtons();
    bool currentStart = (misc & 0x01) != 0;
    if (currentStart && !prevStartState) {
        input.startPressed = true;
    }
    prevStartState = currentStart;
    
    // 조이스틱 읽기
    float normLY = normalizeAxis(-ctl->axisY(), 50);
    float normLX = normalizeAxis(ctl->axisX(), 50);
    float normRX = normalizeAxis(ctl->axisRX(), 50);
    float normRT = normalizeTrigger(ctl->throttle());
    
    // Drift 제거
    if (fabsf(normLY) < 0.05f) normLY = 0;
    if (fabsf(normLX) < 0.05f) normLX = 0;
    if (fabsf(normRX) < 0.05f) normRX = 0;
    
    // 속도 변환
    input.vx = normLY * MAX_VX;
    input.vy = -normLX * MAX_VY;
    input.omega = -normRX * MAX_OMEGA;
    input.speedScale = normRT;
    
    // 유효 입력 체크
    if (fabsf(input.vx) > 0.01f || 
        fabsf(input.vy) > 0.01f || 
        fabsf(input.omega) > 0.01f) {
        input.hasInput = true;
    }
    
    return true;
}
```
