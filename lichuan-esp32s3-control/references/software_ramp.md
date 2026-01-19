# 소프트웨어 가감속 제어 (Smooth Move)

## 왜 소프트웨어 램프인가?

### 하드웨어 가감속의 문제

```
⚠️ 문제: 하드웨어 가감속 시간 변경 시 드라이버 상태 재초기화
         → 움찔거림(jitter) 발생

// 잘못된 방법: 매번 가감속 시간 변경
setSpeed(id, accel_ms, rpm, dccel_ms);  // accel_ms 변경될 때마다 떨림
```

### 소프트웨어 램프의 장점

```
✅ 해결: 하드웨어 가감속 시간 고정, 소프트웨어에서 목표값 점진적 변경
         → 부드러운 가감속

// 올바른 방법
static const uint16_t FIXED_RAMP_TIME_MS = 50;  // 고정
float curRpm = ramp1(curRpm, targetRpm, maxDelta);  // 소프트웨어 램프
setSpeed(id, FIXED_RAMP_TIME_MS, curRpm, FIXED_RAMP_TIME_MS);
```

## 핵심 함수

### ramp1() - 부드러운 값 접근

```cpp
/**
 * 현재값을 목표값으로 부드럽게 이동
 * @param current 현재값
 * @param target 목표값
 * @param maxDelta 한 스텝당 최대 변화량
 * @return 다음 스텝 값
 */
static float ramp1(float current, float target, float maxDelta) {
    float diff = target - current;
    if (fabsf(diff) <= maxDelta) {
        return target;  // 목표 도달
    }
    return current + (diff > 0 ? maxDelta : -maxDelta);
}
```

### calcMaxDelta() - PID 기반 동적 가감속

```cpp
/**
 * 에러 크기에 비례하는 최대 변화량 계산
 * 감속 시 더 천천히 (안전)
 */
static float calcMaxDelta(int8_t tgtX, int8_t tgtY, int8_t tgtZ,
                          float curX, float curY, float curZ) {
    // 1. 에러 계산
    float errX = fabsf((float)tgtX - curX);
    float errY = fabsf((float)tgtY - curY);
    float errZ = fabsf((float)tgtZ - curZ);
    float totalErr = errX + errY + errZ;
    
    // 2. 감속 상황 판단 (목표가 0에 가까움)
    bool isDecel = (abs(tgtX) + abs(tgtY) + abs(tgtZ)) < 10;
    
    // 3. 델타 계산
    float delta;
    if (isDecel) {
        delta = totalErr * ACCEL_RATIO * DECEL_RETENTION_RATE;  // 더 천천히
    } else {
        delta = totalErr * ACCEL_RATIO;  // 일반 가속
    }
    
    // 4. 범위 제한
    if (delta < MIN_DELTA) delta = MIN_DELTA;
    if (delta > MAX_DELTA) delta = MAX_DELTA;
    
    return delta;
}
```

## 상수 튜닝 가이드

```cpp
// 가속 비율 (에러 대비 변화량)
static const float ACCEL_RATIO = 0.4f;
// ↑ 크게: 빠른 응답, 오버슈트 위험
// ↓ 작게: 부드러움, 느린 응답

// 감속 시 유지율 (가속 대비)
static const float DECEL_RETENTION_RATE = 0.7f;
// ↑ 크게: 빠른 정지
// ↓ 작게: 부드러운 정지 (중량물에 적합)

// 최소/최대 변화량 (백분율 단위)
static const float MIN_DELTA = 1.0f;   // 최소 응답성 보장
static const float MAX_DELTA = 15.0f;  // 급격한 변화 방지
```

## 백분율 기반 제어 구조

```
입력 (m/s, rad/s)
    │
    ▼
백분율 변환 (-100 ~ +100)
    │
    ▼
소프트웨어 램프 (curX, curY, curZ)
    │
    ▼
역기구학 (메카넘 4바퀴)
    │
    ▼
RPM 변환 + 방향 보정
    │
    ▼
RS485 전송
```

### 코드 예시

```cpp
// 1. 속도 → 백분율 변환
static const float MAX_VELOCITY_MPS = 0.5f;
static const float MAX_OMEGA_RADS = 0.6f;

int xPct = (int)lroundf((vy / MAX_VELOCITY_MPS) * 100.0f);
int yPct = (int)lroundf((vx / MAX_VELOCITY_MPS) * 100.0f);
int zPct = (int)lroundf((omega / MAX_OMEGA_RADS) * 100.0f);

// 2. 램프 적용
float maxDelta = calcMaxDelta(tgtX, tgtY, tgtZ, curX, curY, curZ);
curX = ramp1(curX, (float)tgtX, maxDelta);
curY = ramp1(curY, (float)tgtY, maxDelta);
curZ = ramp1(curZ, (float)tgtZ, maxDelta);

// 3. 역기구학
calcMecanumRPM(curX, curY, curZ, rpmFL, rpmFR, rpmRL, rpmRR);
```

## 데드밴드 + 피드백 재전송

### 데드밴드 (통신 부하 감소)

```cpp
static const int32_t RPM_DEADBAND = 10;

bool anyChange = false;
for (int i = 0; i < 4; i++) {
    if (abs(targetRpm[i] - lastSentRpm[i]) > RPM_DEADBAND) {
        anyChange = true;
        break;
    }
}

if (anyChange) {
    sendToDrivers();
    memcpy(lastSentRpm, targetRpm, sizeof(lastSentRpm));
}
```

### 피드백 기반 재전송 (명령 누락 방지)

```cpp
// 200ms마다 피드백 확인
if (now - lastFeedbackCheckMs >= 200) {
    lastFeedbackCheckMs = now;
    
    bool needResend = false;
    for (int i = 0; i < 4; i++) {
        int32_t actualRpm;
        if (readSpeed(DRIVER_IDS[i], actualRpm)) {
            // 실제 속도와 전송한 명령 비교
            if (abs(actualRpm - lastSentRpm[i]) > RPM_DEADBAND) {
                needResend = true;
            }
        }
    }
    
    if (needResend) {
        // 현재 목표 RPM으로 재전송
        for (int i = 0; i < 4; i++) {
            drive->setSpeed(DRIVER_IDS[i], FIXED_RAMP_TIME_MS, 
                           targetRpm[i], FIXED_RAMP_TIME_MS);
        }
    }
}
```

## 전체 제어 루프

```cpp
void motorControlTask(void* param) {
    static float curX = 0, curY = 0, curZ = 0;
    static int32_t lastSentRpm[4] = {0};
    
    while (true) {
        // 1. 목표 읽기
        int8_t tgtX, tgtY, tgtZ;
        readTarget(&tgtX, &tgtY, &tgtZ);
        
        // 2. 램프 적용
        float maxDelta = calcMaxDelta(tgtX, tgtY, tgtZ, curX, curY, curZ);
        curX = ramp1(curX, (float)tgtX, maxDelta);
        curY = ramp1(curY, (float)tgtY, maxDelta);
        curZ = ramp1(curZ, (float)tgtZ, maxDelta);
        
        // 3. 역기구학
        int32_t targetRpm[4];
        calcMecanumRPM(curX, curY, curZ, targetRpm);
        
        // 4. 데드밴드 체크 후 전송
        if (hasChange(targetRpm, lastSentRpm)) {
            sendToDrivers(targetRpm);
            memcpy(lastSentRpm, targetRpm, sizeof(lastSentRpm));
        }
        
        // 5. 주기 대기 (50Hz)
        vTaskDelay(pdMS_TO_TICKS(20));
    }
}
```
