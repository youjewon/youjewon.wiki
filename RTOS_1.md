# RTOS
실시간 운영체제는 작업을 예측 가능한 시간 안에 실해해야 하는 임베디드 시스템에서 사용됨

여러 작업(Task)을 관리하며, 스케쥴링, 동기화, 타이머 등의 기능을 제공함.

주요 특징 
* Deterministic Behavior (결정적 동작) : 실행 시간과 응답 시간이 예측 가능함.
* Task Management (태스크 관리) : 멀티태스킹 지원
* Low Latency (저지연성) : 시시간 응답 가능
* Interrupt Handling (인터럽트 처리) : 하드웨어 신호를 빠르게 처리

# CPP로 RTOS 프로그래밍 기본
* Task : 프로세스나 스레드와 비슷한 실행 단위
* Mutex / Semaphore : 동기화 기법
* Queues : 태스크 간 데이터 통신 방법
* Timers : 시간 기반 태스크 실행
* Schedulers : 태스크의 실행 우선순위를 결정
***

# FreeRTOS 
오픈소스 실시간 운영체제로, 경량화되어 있으며 마이크로컨트롤러와 같은 임베디드 시스템에서 널리 사용됨
### 주요기능
* 태스크 관리
* 태스크 간 통신 (큐,메시지 등)
* 태스크 동기화 (Semaphore, Mutex)
* 타이머 및 인터럽트 처리

*** 
# Blink 예제
```ino
#include <Arduino_FreeRTOS.h>  // FreeRTOS 라이브러리 포함

void TaskBlinkLED(void *pvParameters) {
  pinMode(LED_BUILTIN, OUTPUT);  // 내장 LED 핀 설정
  while (1) {  // 태스크의 무한 루프
    digitalWrite(LED_BUILTIN, HIGH);  // LED ON
    vTaskDelay(1000 / portTICK_PERIOD_MS);  // 1초 대기
    digitalWrite(LED_BUILTIN, LOW);   // LED OFF
    vTaskDelay(1000 / portTICK_PERIOD_MS);  // 1초 대기
  }
}

void setup() {
  xTaskCreate(  // 태스크 생성
    TaskBlinkLED,      // 실행할 함수
    "Blink LED",       // 태스크 이름
    128,               // 스택 크기
    NULL,              // 매개변수
    1,                 // 우선순위
    NULL               // 태스크 핸들
  );

  vTaskStartScheduler();  // FreeRTOS 스케줄러 시작
}

void loop() {
  // FreeRTOS는 loop()를 사용하지 않습니다.
}
```

## 코드 실행 과정
1. xTaskCreate()로 태스크를 생성
2. vTaskStartScheduler() 로 스케줄러를 시작
3. LED가 1초 간격으로 깜빡임.

***
## 정리
실행되어야할 개별작업을 함수로 생성하고, xTaskCreate()로 태스크를 생성하여 할당해주고, vTaskStartScheduler()로 실행

xTaskCreate()로 생성된 태스크들은 개별로 실행됨 (멀티태스킹)

