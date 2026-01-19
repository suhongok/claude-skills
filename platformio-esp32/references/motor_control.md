# 모터 제어

## Mecanum Wheel 키네마틱스

```cpp
struct WheelVelocity {
    float fl, fr, rl, rr;  // Front-Left, Front-Right, Rear-Left, Rear-Right
};

WheelVelocity mecanumIK(float vx, float vy, float omega, float wheelRadius, float lx, float ly) {
    // vx: 전진 속도, vy: 횡방향 속도, omega: 회전 속도
    // lx: 바퀴 중심-로봇 중심 X거리, ly: Y거리
    float k = lx + ly;
    
    WheelVelocity vel;
    vel.fl = (vx - vy - k * omega) / wheelRadius;
    vel.fr = (vx + vy + k * omega) / wheelRadius;
    vel.rl = (vx + vy - k * omega) / wheelRadius;
    vel.rr = (vx - vy + k * omega) / wheelRadius;
    
    return vel;
}
```

## RS485 Modbus RTU 서보 제어

```cpp
#include <HardwareSerial.h>

#define RS485_TX  17
#define RS485_RX  18
#define RS485_DE  19  // Driver Enable

HardwareSerial RS485(1);

void rs485Init() {
    RS485.begin(115200, SERIAL_8N1, RS485_RX, RS485_TX);
    pinMode(RS485_DE, OUTPUT);
    digitalWrite(RS485_DE, LOW);  // 수신 모드
}

void rs485Send(uint8_t *data, size_t len) {
    digitalWrite(RS485_DE, HIGH);  // 송신 모드
    RS485.write(data, len);
    RS485.flush();
    digitalWrite(RS485_DE, LOW);   // 수신 모드
}

// Modbus RTU CRC16 계산
uint16_t modbusCRC(uint8_t *data, uint8_t len) {
    uint16_t crc = 0xFFFF;
    for (uint8_t i = 0; i < len; i++) {
        crc ^= data[i];
        for (uint8_t j = 0; j < 8; j++) {
            if (crc & 0x0001) crc = (crc >> 1) ^ 0xA001;
            else crc >>= 1;
        }
    }
    return crc;
}
```

## PWM 모터 드라이버

```cpp
#include <ESP32Servo.h>

// LEDC PWM 채널 사용
#define PWM_FREQ     5000
#define PWM_RES      8  // 0-255

void motorPWMInit(uint8_t pin, uint8_t channel) {
    ledcSetup(channel, PWM_FREQ, PWM_RES);
    ledcAttachPin(pin, channel);
}

void motorSetSpeed(uint8_t channel, int16_t speed) {
    // speed: -255 ~ 255
    uint8_t pwm = abs(speed);
    ledcWrite(channel, pwm);
}
```

## 스테퍼 모터 (AccelStepper)

```cpp
#include <AccelStepper.h>

AccelStepper stepper(AccelStepper::DRIVER, STEP_PIN, DIR_PIN);

void setup() {
    stepper.setMaxSpeed(1000);
    stepper.setAcceleration(500);
}

void loop() {
    stepper.run();  // 비블로킹
}
```
