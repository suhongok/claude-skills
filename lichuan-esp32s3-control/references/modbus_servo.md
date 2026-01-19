# Lichuan DS_R 485 Modbus RTU 서보 드라이버

## 하드웨어 연결

```
ESP32-S3          RS485 Transceiver          Lichuan Driver
GPIO17 (TX) ----> DI                  A+ --->  485+
GPIO18 (RX) <---- RO                  B- --->  485-
                  DE/RE (optional)    GND ---> GND
```

- Half-duplex: TX 후 1.1ms 대기 후 RX 전환
- Baud: 115200, 8N1
- DE 핀 제어 불필요 시 자동 방향 전환 트랜시버 사용

## Modbus 기본 함수

### CRC16 계산

```cpp
uint16_t crc16(const uint8_t* data, size_t len) {
    uint16_t crc = 0xFFFF;
    for (size_t i = 0; i < len; i++) {
        crc ^= data[i];
        for (int b = 0; b < 8; b++) {
            if (crc & 1) crc = (crc >> 1) ^ 0xA001;
            else crc >>= 1;
        }
    }
    return crc;  // Little-endian으로 전송
}
```

### Read Holding Registers (0x03)

```cpp
// 요청: [ID][0x03][AddrH][AddrL][QtyH][QtyL][CRC_L][CRC_H]
// 응답: [ID][0x03][ByteCount][Data...][CRC_L][CRC_H]

int readHolding(uint8_t id, uint16_t addr, uint16_t qty, uint16_t* out) {
    uint8_t req[8] = {id, 0x03, addr>>8, addr&0xFF, qty>>8, qty&0xFF};
    uint16_t crc = crc16(req, 6);
    req[6] = crc & 0xFF;
    req[7] = crc >> 8;
    // send and receive...
}
```

### Write Single Register (0x06)

```cpp
// 요청: [ID][0x06][AddrH][AddrL][ValH][ValL][CRC_L][CRC_H]
// 응답: Echo (동일)
```

### Write Multiple Registers (0x10)

```cpp
// 요청: [ID][0x10][AddrH][AddrL][QtyH][QtyL][ByteCount][Data...][CRC_L][CRC_H]
// 응답: [ID][0x10][AddrH][AddrL][QtyH][QtyL][CRC_L][CRC_H]
```

## Lichuan 레지스터 맵

| 레지스터 | 주소 | 설명 |
|----------|------|------|
| PA_094 | 0x0094 | 동작 모드 (3=속도 모드) |
| PA_091 | 0x0091 | 제어 명령 (8=RUN) |
| PA_09E | 0x009E | 배치 쓰기 시작 |
| PA_09F | 0x009F | 가속 시간 (ms) |
| PA_0A0 | 0x00A0 | (예약) |
| PA_0A1 | 0x00A1 | 감속 시간 (ms) |
| PA_0A2 | 0x00A2 | 목표 속도 High (설정값) |
| PA_0A3 | 0x00A3 | 목표 속도 Low |
| **PA_098** | **0x0098** | **실제 속도 High (피드백)** |
| **PA_099** | **0x0099** | **실제 속도 Low** |

### ⚠️ 중요: 피드백 레지스터

```
PA_0A2/0A3: 설정한 목표 속도 (읽으면 target=actual 동일하게 보임)
PA_098/099: 실제 엔코더 피드백 속도 ← 이것을 사용해야 함!
```

## 32비트 속도값 인코딩

```cpp
// RPM → 레지스터 값 변환
bool forward = (rpm >= 0);
uint32_t absSpd = (uint32_t)abs(rpm);
uint32_t val = forward ? absSpd : (uint32_t)(0x100000000ULL - absSpd);  // 2의 보수

uint16_t hi = (val >> 16) & 0xFFFF;
uint16_t lo = val & 0xFFFF;

// 레지스터 값 → RPM 변환
uint32_t raw = ((uint32_t)hi << 16) | lo;
int32_t rpm = (raw & 0x80000000UL) 
            ? (int32_t)(raw - 0x100000000ULL)  // 음수
            : (int32_t)raw;                     // 양수
```

## 속도 설정 배치 쓰기

```cpp
// PA_09E~0A3 (6개 레지스터) 한 번에 쓰기
bool writeSpeedBatch(uint8_t id, int32_t rpm, uint16_t accel_ms, uint16_t dccel_ms) {
    // 1. 모드 설정 (최초 1회만)
    writeSingle(id, 0x0094, 3);  // 속도 모드
    
    // 2. 배치 쓰기: [0, accel, 0, dccel, hi, lo]
    uint16_t regs[6] = {0, accel_ms, 0, dccel_ms, hi, lo};
    writeMultiple(id, 0x009E, regs, 6);
}
```

## 실전 트러블슈팅

### 1. PA_091 제어 명령값

```
⚠️ 매뉴얼: 속도 모드 시작 = 4 (Bit2)
✅ 실제 동작: 값 8 (Bit3)로 동작함

writeSingle(id, 0x0091, 8);  // RUN
```

### 2. 브로드캐스트 미지원

```
⚠️ Modbus 표준: ID=0은 브로드캐스트
✅ Lichuan: 브로드캐스트 미지원, 개별 ID로 순차 전송 필요

// 잘못된 방법
writeSingle(0, 0x0091, 8);  // 응답 없음, 동작 안 함

// 올바른 방법
for (int i = 1; i <= 4; i++) {
    writeSingle(i, 0x0091, 8);
}
```

### 3. 움찔거림 문제

```
⚠️ 원인: 매번 setMode() 호출 시 드라이버 상태 재초기화
✅ 해결: 최초 1회만 모드 설정, 이후 속도만 변경

// 잘못된 방법 (매 루프마다)
setMode(id, 3);
setSpeed(id, rpm);

// 올바른 방법
if (!initialized) {
    setMode(id, 3);
    initialized = true;
}
setSpeed(id, rpm);
```

### 4. 저속 정지 안됨

```
⚠️ 원인: RPM_DEADBAND가 너무 크면 작은 변화 무시
✅ 해결: 데드밴드 축소 + 피드백 기반 재전송

static const int32_t RPM_DEADBAND = 10;  // 30→10으로 축소

// 피드백 불일치 시 재전송
if (abs(actualRpm - lastSentRpm) > RPM_DEADBAND) {
    resendCommand();
}
```

## Fire-and-Forget 패턴

실시간 제어에서 응답 대기 시간 제거:

```cpp
bool setSpeedNoWait(uint8_t id, int32_t rpm) {
    // 요청 전송만, 응답 대기 없음
    sendRequest(req, len);
    delayMicroseconds(500);  // 드라이버 처리 시간
    return true;
}

// 4개 모터 빠르게 순차 전송
setSpeedNoWait(1, rpm1);
setSpeedNoWait(2, rpm2);
setSpeedNoWait(3, rpm3);
setSpeedNoWait(4, rpm4);
```

## 피드백 읽기

```cpp
bool readSpeed(uint8_t id, int32_t& out_rpm) {
    uint16_t v[2];
    // PA_098/099 읽기 (실제 피드백)
    if (readHolding(id, 0x0098, 2, v, 2) != 2) return false;
    
    uint32_t raw = ((uint32_t)v[0] << 16) | v[1];
    out_rpm = (raw & 0x80000000UL)
            ? (int32_t)(raw - 0x100000000ULL)
            : (int32_t)raw;
    return true;
}
```
