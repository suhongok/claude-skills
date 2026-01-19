# CAN Bus (ESP32-S3 TWAI)

## ESP32-S3 내장 TWAI 사용

```cpp
#include <driver/twai.h>

// 핀 설정
#define CAN_TX_PIN  GPIO_NUM_17
#define CAN_RX_PIN  GPIO_NUM_18

void canInit() {
    twai_general_config_t g_config = TWAI_GENERAL_CONFIG_DEFAULT(CAN_TX_PIN, CAN_RX_PIN, TWAI_MODE_NORMAL);
    twai_timing_config_t t_config = TWAI_TIMING_CONFIG_500KBITS();
    twai_filter_config_t f_config = TWAI_FILTER_CONFIG_ACCEPT_ALL();
    
    twai_driver_install(&g_config, &t_config, &f_config);
    twai_start();
}

void canSend(uint32_t id, uint8_t *data, uint8_t len) {
    twai_message_t msg = {
        .identifier = id,
        .data_length_code = len,
        .data = {0}
    };
    memcpy(msg.data, data, len);
    twai_transmit(&msg, pdMS_TO_TICKS(100));
}

void canReceive() {
    twai_message_t msg;
    if (twai_receive(&msg, pdMS_TO_TICKS(10)) == ESP_OK) {
        // 메시지 처리
    }
}
```

## MCP2515 외장 CAN 모듈

```cpp
#include <SPI.h>
#include <mcp_can.h>

#define CAN_CS_PIN  5
MCP_CAN CAN(CAN_CS_PIN);

void setup() {
    while (CAN.begin(MCP_ANY, CAN_500KBPS, MCP_8MHZ) != CAN_OK) {
        delay(100);
    }
    CAN.setMode(MCP_NORMAL);
}
```

## 메시지 ID 설계 패턴

```cpp
// 11비트 표준 ID 구조
// [10:8] 노드 ID (0-7)
// [7:4]  메시지 타입
// [3:0]  서브 타입

#define CAN_NODE_ID(id)     ((id) << 8)
#define CAN_MSG_MOTOR       (0x1 << 4)
#define CAN_MSG_SENSOR      (0x2 << 4)
#define CAN_MSG_STATUS      (0x3 << 4)
```
