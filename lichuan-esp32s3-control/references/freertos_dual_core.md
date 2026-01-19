# ESP32 FreeRTOS 듀얼코어 패턴

## 코어 할당 전략

```
Core0: WiFi/BT 스택 공존, I/O 처리
       - Bluepad32Task (게임패드 폴링)
       - CommandTask (명령 처리)
       - SerialTask (시리얼 I/O)
       - OdometryTask (위치 계산)

Core1: 실시간 제어 전담
       - MotorControlTask (RS485 통신)
```

**이유**: Core0에서 WiFi/BT 인터럽트가 발생해도 Core1의 모터 제어는 영향 없음

## 태스크 설계

```cpp
// 태스크 설정
#define MOTOR_TASK_STACK_SIZE       4096
#define MOTOR_TASK_PRIORITY         5    // 최고
#define BLUEPAD32_TASK_PRIORITY     4
#define COMMAND_TASK_PRIORITY       3
#define SERIAL_TASK_PRIORITY        2
#define ODOMETRY_TASK_PRIORITY      2

// 주기 설정
#define MOTOR_TASK_PERIOD_MS        20   // 50Hz
#define BLUEPAD32_TASK_PERIOD_MS    10   // 100Hz
#define COMMAND_TASK_PERIOD_MS      20   // 50Hz
#define ODOMETRY_TASK_PERIOD_MS     50   // 20Hz

// 코어 할당
#define CORE_MOTOR  1   // RS485 전담
#define CORE_IO     0   // 나머지
```

## 태스크 생성

```cpp
xTaskCreatePinnedToCore(
    motorControlTask,           // 태스크 함수
    "MotorCtrl",                // 이름
    MOTOR_TASK_STACK_SIZE,      // 스택
    nullptr,                    // 파라미터
    MOTOR_TASK_PRIORITY,        // 우선순위
    &g_motorTaskHandle,         // 핸들
    CORE_MOTOR                  // 코어 ID
);
```

## 태스크 간 통신 패턴

### 1. Queue - 비동기 메시지 전달

```cpp
// 생성
QueueHandle_t g_jsonCmdQueue = xQueueCreate(4, sizeof(JsonCmdData));

// 송신 (SerialTask)
JsonCmdData cmd = {.x = 0.5, .y = 0, .z = 0, .valid = true};
xQueueSend(g_jsonCmdQueue, &cmd, pdMS_TO_TICKS(10));

// 수신 (CommandTask)
JsonCmdData received;
if (xQueueReceive(g_jsonCmdQueue, &received, 0) == pdTRUE) {
    // 처리
}
```

### 2. xQueueOverwrite - 최신값만 유지

```cpp
// 게임패드 입력: 오래된 데이터는 의미 없음
QueueHandle_t g_gamepadQueue = xQueueCreate(1, sizeof(GamepadQueueData));

// 송신 (항상 최신값으로 덮어쓰기)
xQueueOverwrite(g_gamepadQueue, &gpData);

// 수신 (Peek: 제거하지 않고 읽기)
xQueuePeek(g_gamepadQueue, &gpData, 0);
```

### 3. Mutex - 공유 데이터 보호

```cpp
SemaphoreHandle_t g_motorTargetMutex = xSemaphoreCreateMutex();

// 쓰기 (CommandTask)
if (xSemaphoreTake(g_motorTargetMutex, pdMS_TO_TICKS(5)) == pdTRUE) {
    g_motorTarget.xPct = value;
    g_motorTarget.timestamp = millis();
    xSemaphoreGive(g_motorTargetMutex);
}

// 읽기 (MotorTask)
if (xSemaphoreTake(g_motorTargetMutex, pdMS_TO_TICKS(5)) == pdTRUE) {
    int8_t tgtX = g_motorTarget.xPct;
    xSemaphoreGive(g_motorTargetMutex);
}
```

## 공유 데이터 구조

```cpp
// 모터 목표값 (CommandTask → MotorTask)
struct MotorTarget {
    int8_t xPct;            // 좌우 -100~+100
    int8_t yPct;            // 전후 -100~+100
    int8_t zPct;            // 회전 -100~+100
    bool emergencyStop;
    uint32_t timestamp;
};

// 게임패드 입력 (BluePad32Task → CommandTask)
struct GamepadQueueData {
    float vx, vy, omega;
    float speedScale;
    bool hasInput;
    bool startPressed;
    bool connected;
};

// 모터 피드백 (MotorTask → OdometryTask)
struct FeedbackData {
    int32_t rpm[4];         // [FL, FR, RL, RR]
    bool valid;
    uint32_t timestamp;
};
```

## 큐 vs 공유변수 선택

| 상황 | 선택 | 이유 |
|------|------|------|
| 명령 스트림 (JSON) | Queue | 순서 보장, 버퍼링 필요 |
| 최신 상태 (게임패드) | xQueueOverwrite | 최신값만 의미 있음 |
| 실시간 제어 (모터 목표) | 공유변수+Mutex | 큐 대기 시간 제거 |
| 피드백 데이터 | 공유변수+Mutex | 읽기 빈도 > 쓰기 빈도 |

## 안티패턴

### 1. 큐 대기로 인한 지연

```cpp
// ❌ 잘못됨: 모터 태스크에서 블로킹 대기
xQueueReceive(queue, &cmd, portMAX_DELAY);

// ✅ 올바름: 논블로킹 + 공유변수
if (xSemaphoreTake(mutex, pdMS_TO_TICKS(5)) == pdTRUE) {
    localCopy = sharedData;
    xSemaphoreGive(mutex);
}
```

### 2. Mutex 데드락

```cpp
// ❌ 잘못됨: 중첩 락
xSemaphoreTake(mutexA, ...);
xSemaphoreTake(mutexB, ...);  // mutexB 보유한 태스크가 mutexA 대기 중이면 데드락

// ✅ 올바름: 짧은 임계 구역, 단일 락
xSemaphoreTake(mutex, pdMS_TO_TICKS(5));
// 최소한의 작업만
xSemaphoreGive(mutex);
```

### 3. 타임아웃 로직 과잉

```cpp
// ❌ 잘못됨: 타임아웃마다 정지 → 재시작 반복 (움찔거림)
if ((now - lastCmdTime) > TIMEOUT) {
    stopMotors();  // 매번 호출됨
}

// ✅ 올바름: 연결 끊김만 감지
if (!gpData.connected) {
    enterNeutralMode();  // 모드 전환으로 처리
}
```

## 태스크 루프 템플릿

```cpp
void motorControlTask(void* param) {
    // 1. 초기화 (1회)
    initRS485();
    
    while (true) {
        // 2. 입력 읽기 (Mutex)
        if (xSemaphoreTake(g_motorTargetMutex, pdMS_TO_TICKS(5)) == pdTRUE) {
            localTarget = g_motorTarget;
            xSemaphoreGive(g_motorTargetMutex);
        }
        
        // 3. 처리
        processMotorControl(localTarget);
        
        // 4. 출력 (Mutex)
        if (xSemaphoreTake(g_feedbackMutex, pdMS_TO_TICKS(5)) == pdTRUE) {
            g_feedback = localFeedback;
            xSemaphoreGive(g_feedbackMutex);
        }
        
        // 5. 주기 대기
        vTaskDelay(pdMS_TO_TICKS(MOTOR_TASK_PERIOD_MS));
    }
}
```

## RTOS 초기화 순서

```cpp
void rtosInit() {
    // 1. 큐 생성
    g_gamepadQueue = xQueueCreate(1, sizeof(GamepadQueueData));
    g_jsonCmdQueue = xQueueCreate(4, sizeof(JsonCmdData));
    
    // 2. 뮤텍스 생성
    g_motorTargetMutex = xSemaphoreCreateMutex();
    g_feedbackMutex = xSemaphoreCreateMutex();
    
    // 3. 태스크 생성 (우선순위 높은 것부터)
    xTaskCreatePinnedToCore(motorControlTask, "Motor", ...);
    xTaskCreatePinnedToCore(bluepad32Task, "BP32", ...);
    // ...
}
```
