# 인터럽트와 RTOS 

### 인터럽트
* 하드웨어 이벤트에 즉시 응답
* 실행 시간은 매우 짧아야함
* 즉각적이고 높은 우선순위로 실행됨
* 중단된 작업을 다시 시작함

### RTOS 태스크
* 이벤트에 따라 스케쥴링된 태스크를 실행함
* 상대적으로 긴 작업도 처리 가능
* 우선순위는 있지만 커널에 의해 제어됨
* 태스크 간 문맥 전환을 통해 처리됨

### RTOS에서 인터럽트 처리 흐름
* 인터럽트 발생 : 외부 이벤트가 발생하면 인터럽트 서비스 루틴 ISR 이 호출
* 빠른 작업 처리 : ISR 은 매우 간단하고 짧게 작성해야 하며, 필요한 경우 큐 또는 세마포어를 사용해 데이터를 RTOS 태스크로 전달함.
* 태스크로 작업 위임 : 복잡한 작업은 RTOS 태스크가 처리할도록 큐나 세마포어로 신호를 전달함

### RTOS와 인터럽트 통합 방법

* ISR에서 데이터 전달 : RTOS는 ISR과 태스크 간 데이터를 안전하게 전달하기 위해 큐(Queue)나 세마포어를 제공합니다. 이를 통해 인터럽트의 효율성과 RTOS의 태스크 관리 기능을 결합할 수 있습니다.
* ISR에서 사용할 함수 : RTOS에서 ISR 내부에서 호출 가능한 함수는 **"FromISR"**로 끝나는 이름을 갖습니다.

## 예제
* 외부 버튼 입력을 감지하여 LED 토클
* ISR에서 큐를 사용하여 버튼 이벤트를 RTOS 태스크로 전달
```ino
#include <Arduino_FreeRTOS.h>
#include <queue.h>  // 큐 사용을 위한 헤더

// 핀 설정
const int ledPin = 13;      // LED 핀
const int buttonPin = 2;    // 버튼 핀 (인터럽트 입력)

// 큐 핸들
QueueHandle_t xQueue;

// ISR (인터럽트 서비스 루틴)
void IRAM_ATTR buttonISR() {
  static uint8_t buttonState = 1;
  
  // ISR에서 큐에 데이터를 보냄
  BaseType_t xHigherPriorityTaskWoken = pdFALSE;
  xQueueSendFromISR(xQueue, &buttonState, &xHigherPriorityTaskWoken);
  
  // 우선순위 태스크가 필요하면 컨텍스트 스위칭 실행
  portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}

// 태스크: 버튼 이벤트 처리
void buttonTask(void *pvParameters) {
  uint8_t buttonEvent;
  while (1) {
    // 큐에서 버튼 이벤트를 수신
    if (xQueueReceive(xQueue, &buttonEvent, portMAX_DELAY)) {
      // 버튼 이벤트에 따라 LED 토글
      digitalWrite(ledPin, !digitalRead(ledPin));
      Serial.println("Button pressed: LED toggled");
    }
  }
}

void setup() {
  Serial.begin(9600);
  
  // 핀 설정
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP);
  
  // 큐 생성
  xQueue = xQueueCreate(10, sizeof(uint8_t));
  if (xQueue == NULL) {
    Serial.println("Queue creation failed!");
    while (1);
  }
  
  // 태스크 생성
  xTaskCreate(buttonTask, "Button Task", 128, NULL, 1, NULL);
  
  // 인터럽트 설정
  attachInterrupt(digitalPinToInterrupt(buttonPin), buttonISR, FALLING);
  
  // RTOS 스케줄러 시작
  vTaskStartScheduler();
}

void loop() {
  // RTOS에서 loop()는 사용하지 않음
}
```





