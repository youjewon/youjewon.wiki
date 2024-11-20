# 타이머 Timer
타이머는 시스템에서 주기적으로 작업을 실행하거나 특정 시간이 지난 후 작업을 예약하는 데 유용하게 사용됨. RTOS는 소프트웨어 타이머를 제공하여 주기적인 타이밍 작업을 처리할 수 있음.

일정 시간 후에 특정 작업을 수행하도록 예약하는 메커니즘 FreeRTOS에서는 소프트웨어 타이머를 사용하여 이와 같은 작업을 처리할 수 있음. 소프트웨어 타이머는 하드웨어 타이머와 달리 RTOS 커널 내에서 동작함. 타이머는 주로 주기적인 작업이나 지연된 작업을 예약하는 데 사용됨. 예를 들어 주기적으로 센서를 읽거나 LED를 주기적으로 깜밖이게 하는 작업을 타이머로 예약할 수 있다.

### 특징
* 타이머는 비차단적이며, 타이머가 만료되면 지정된 콜백 함수가 실행됨.
* 타이머는 태스크과는 별개로 실행되며, 주어진 시간에 맞춰 자동으로 실행됨.
* 타이머는 주기적일 수도 있고 단발성일 수도 있음.

### 사용 방법
1. 타이머 핸들 선언
2. 타이머 콜백 함수 작성 : 타이머가 만료되었을 때 호출될 함수를 정의함
3. 타이머 생성 xTimerCreate() 함수를 사용하여 타이머 생성함.
4. 타이머 시작 xTimerStart() 함수를 사용하여 타이머를 시작함.

### 예제
```ino
#include <Arduino_FreeRTOS.h>
#include <timers.h>  // 타이머 관련 헤더

const int ledPin = 13;  // LED 핀

// 타이머 콜백 함수
void vTimerCallback(TimerHandle_t xTimer) {
  static bool ledState = LOW;
  
  ledState = !ledState;  // LED 상태 반전
  digitalWrite(ledPin, ledState);  // LED 상태 변경
  Serial.println("LED toggled");
}

void setup() {
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT);  // LED 핀 출력 설정
  
  // 타이머 생성 (주기적인 타이머, 1000ms(1초) 주기로 실행)
  TimerHandle_t xTimer = xTimerCreate(
    "LED Timer",               // 타이머 이름
    pdMS_TO_TICKS(1000),       // 1000ms = 1초 주기
    pdTRUE,                    // 주기적인 타이머
    (void*)0,                  // 사용자 데이터 (없음)
    vTimerCallback             // 타이머가 만료되었을 때 호출될 콜백 함수
  );

  if (xTimer == NULL) {
    Serial.println("Timer creation failed!");
    while (1);  // 타이머 생성 실패 시 무한 루프
  }

  // 타이머 시작
  if (xTimerStart(xTimer, 0) != pdPASS) {
    Serial.println("Timer start failed!");
    while (1);  // 타이머 시작 실패 시 무한 루프
  }
}

void loop() {
  // RTOS는 loop()를 사용하지 않음, 타이머와 태스크가 대신 실행됨
}
```

### 타이머와 태스크 간 상호작용
타이머와 태스크는 서로 독립적으로 실행되며, 타이머 콜백 함수는 인터럽트와 유사한 방식으로 실행됨. 따라서 태스크와 타이머 간에 자원 충돌을 방지하려면 적절한 동기화 메커니즘을 사용해야 할 수 있음.

