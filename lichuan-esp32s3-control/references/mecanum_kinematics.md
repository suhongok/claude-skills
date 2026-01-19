# 메카넘휠 키네마틱스

## 바퀴 배치

```
     전방 (Forward +X)
        ↑
   FL ──┼── FR
    │   │   │
    │   ●   │  ← 로봇 중심
    │   │   │
   RL ──┼── RR
        
   ← 좌 (Left +Y)

롤러 방향 (45도):
  FL: ╲    FR: ╱
  RL: ╱    RR: ╲
```

## 역기구학 (Velocity → Wheel RPM)

### 공식

```
v_FL = vx - vy - (L + W) × ω
v_FR = vx + vy + (L + W) × ω
v_RL = vx + vy - (L + W) × ω
v_RR = vx - vy + (L + W) × ω

여기서:
  vx: 전진 속도 (m/s, +전진)
  vy: 횡이동 속도 (m/s, +좌)
  ω: 회전 속도 (rad/s, +반시계)
  L: wheel_base (앞뒤 축간거리/2)
  W: track_width (좌우 트랙폭/2)
  v_XX: 바퀴 선속도 (m/s)
```

### 코드

```cpp
struct RobotParams {
    float wheel_radius;     // 바퀴 반지름 (m)
    float wheel_base;       // L (m)
    float track_width;      // W (m)
    float max_rpm;
};

// m/s → RPM 변환 상수
static constexpr float RAD_TO_RPM = 60.0f / (2.0f * 3.14159265f);

void calcWheelRPM(float vx, float vy, float omega,
                  const RobotParams& params, int32_t rpm[4]) {
    float r = params.wheel_radius;
    float LW = params.wheel_base + params.track_width;
    
    // 바퀴 선속도 (m/s)
    float v_fl = vx - vy - LW * omega;
    float v_fr = vx + vy + LW * omega;
    float v_rl = vx + vy - LW * omega;
    float v_rr = vx - vy + LW * omega;
    
    // 선속도 → RPM
    // rpm = (v / r) × (60 / 2π)
    float rpmScale = RAD_TO_RPM / r;
    
    rpm[0] = clamp((int32_t)(v_fl * rpmScale), -max_rpm, max_rpm);  // FL
    rpm[1] = clamp((int32_t)(v_fr * rpmScale), -max_rpm, max_rpm);  // FR
    rpm[2] = clamp((int32_t)(v_rl * rpmScale), -max_rpm, max_rpm);  // RL
    rpm[3] = clamp((int32_t)(v_rr * rpmScale), -max_rpm, max_rpm);  // RR
}
```

## 백분율 기반 역기구학

### 공식 (정규화 버전)

```
strafe(x): 횡이동 (-100~+100)
forward(y): 전진 (-100~+100)
rotation(z): 회전 (-100~+100)

FL = x - y + z
FR = x + y - z
RL = x + y + z
RR = x - y - z
```

### 정규화 (최대값 100% 유지)

```cpp
void calcMecanumRPM(float x, float y, float z,
                    int32_t& rFL, int32_t& rFR, int32_t& rRL, int32_t& rRR) {
    float FLp = x - y + z;
    float FRp = x + y - z;
    float RLp = x + y + z;
    float RRp = x - y - z;
    
    // 정규화: 최대값이 100 초과 시 스케일 다운
    float maxVal = fmaxf(fmaxf(fabsf(FLp), fabsf(FRp)),
                         fmaxf(fabsf(RLp), fabsf(RRp)));
    
    if (maxVal > 100.0f) {
        float scale = 100.0f / maxVal;
        FLp *= scale;
        FRp *= scale;
        RLp *= scale;
        RRp *= scale;
    }
    
    // 백분율 → RPM (방향 보정 포함)
    rFL = (int32_t)(FLp / 100.0f * MAX_RPM) * ORI_FL;
    rFR = (int32_t)(FRp / 100.0f * MAX_RPM) * ORI_FR;
    rRL = (int32_t)(RLp / 100.0f * MAX_RPM) * ORI_RL;
    rRR = (int32_t)(RRp / 100.0f * MAX_RPM) * ORI_RR;
}
```

## 방향 보정 (Orientation)

```cpp
// 우측 바퀴는 반대 방향
#define ORI_FL  (+1)
#define ORI_FR  (-1)  // 반전
#define ORI_RL  (+1)
#define ORI_RR  (-1)  // 반전
```

## 순기구학 (Wheel RPM → Velocity)

### 공식

```
vx    = (v_FL + v_FR + v_RL + v_RR) / 4
vy    = (-v_FL + v_FR + v_RL - v_RR) / 4
ω     = (-v_FL + v_FR - v_RL + v_RR) / (4 × (L + W))
```

### 코드 (오도메트리용)

```cpp
// RPM → rad/s 변환 상수
static constexpr float RPM_TO_RADS = 2.0f * 3.14159265f / 60.0f;

void calcRobotVelocity(const int32_t rpm[4], const RobotParams& params,
                       float& vx, float& vy, float& omega) {
    // RPM → 바퀴 선속도 (m/s)
    float w[4];
    for (int i = 0; i < 4; i++) {
        float omega_wheel = rpm[i] * RPM_TO_RADS;
        w[i] = omega_wheel * params.wheel_radius;
    }
    
    float LW = params.wheel_base + params.track_width;
    
    vx    = (w[0] + w[1] + w[2] + w[3]) / 4.0f;
    vy    = (-w[0] + w[1] + w[2] - w[3]) / 4.0f;
    omega = (-w[0] + w[1] - w[2] + w[3]) / (4.0f * LW);
}
```

## 오도메트리 적분

```cpp
class Odometry {
public:
    float x, y, theta;       // 위치 (m, m, rad)
    float vx, vy, omega;     // 속도 (m/s, m/s, rad/s)
    
    void update(const int32_t rpm[4], float dt) {
        // 1. 순기구학
        calcRobotVelocity(rpm, params, vx, vy, omega);
        
        // 2. 좌표 변환 (로컬 → 글로벌)
        float cos_th = cosf(theta);
        float sin_th = sinf(theta);
        
        float dx = vx * cos_th - vy * sin_th;
        float dy = vx * sin_th + vy * cos_th;
        
        // 3. 적분
        x += dx * dt;
        y += dy * dt;
        theta += omega * dt;
        
        // 4. 각도 정규화 (-π ~ +π)
        while (theta > M_PI) theta -= 2 * M_PI;
        while (theta < -M_PI) theta += 2 * M_PI;
    }
};
```

## 동작 패턴

| 동작 | FL | FR | RL | RR |
|------|----|----|----|----|
| 전진 | + | + | + | + |
| 후진 | - | - | - | - |
| 좌측 | - | + | + | - |
| 우측 | + | - | - | + |
| 시계 회전 | + | - | + | - |
| 반시계 회전 | - | + | - | + |
| 좌전방 대각 | 0 | + | + | 0 |
| 우전방 대각 | + | 0 | 0 | + |

## 기본 파라미터 예시

```cpp
constexpr RobotParams DEFAULT_PARAMS = {
    .wheel_radius = 0.05f,    // 50mm
    .wheel_base   = 0.15f,    // 150mm (전후)
    .track_width  = 0.15f,    // 150mm (좌우)
    .max_rpm      = 3000.0f
};
```
