# 태스크 동기화 및 세마포어
* FreeRTOS에서 태스크 동기화 방법을 이해하고, 세마포어(Semaphore)를 사용하여 태스크 간의 상호작용을 관리하는 방법을 배움
* 세마포어를 사용하여 자원 관리 및 동기화를 구현하는 방법

## 태스크 동기화의 중요성
RTOS에서 여러 태스크가 동시에 실행될 때, 자원에 대한 접근을 동기화해야 함. 예를 들어, 여러 태스크가 하나의 하드웨어 장치나 변수를 수정하려 할 때 경쟁 조건이 발생할 수 있음. 이를 방지하기 위해서는 동기화가 필요함.

### 동기화의 주요 방법
* 세마포어 Semaphore
  * 세마포어는 특정 자원에 대한 접근을 제어하는 기법
  * 주로 태스크 간의 자원 접근을 순차적으로 처리하는 데 사용됨
* 뮤택스 Mutex
  * 뮤택스는 상호 배타적인 잠금을 제공하여, 한 태스크만 자원에 접근하도록 보장함

### 세마포어 Semaphore 사용법
* 이진 세마포어 binary Semaphore : 두 가지 상태(0,1)를 가질 수 있으며, 주로 태스크 간의 신호를 보내거나 받는데 사용됨
* 카운팅 세마포어 counting Semaphore : 특정 수의 태스크가 자원에 접근할 수 있도록 제어하는 세마포어. 자원 개수가 정해져 있는 경우 사용됨

### 예제

```ino
#include <Arduino_FreeRTOS.h>
#include <semphr.h>

#define R 9
#define G 10
#define B 11


// 세마포어 핸들 선언
SemaphoreHandle_t xSemaphore;


void Task1(void *pvParameters) {
  while (1) {
    if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {
      // 자원 획득
      digitalWrite(R, HIGH);  // LED 켜기
      Serial.println("Task1: LED ON");
      vTaskDelay(1000 / portTICK_PERIOD_MS);  // 1초 대기
      digitalWrite(R, LOW);   // LED 끄기
      Serial.println("Task1: LED OFF");
      xSemaphoreGive(xSemaphore);  // 자원 반환
    }
    vTaskDelay(1000 / portTICK_PERIOD_MS);  // 1초 대기
  }
}

void Task2(void *pvParameters) {
  while (1) {
    if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {
      // 자원 획득
      digitalWrite(G, HIGH);  // LED 켜기
      Serial.println("Task2: LED ON");
      vTaskDelay(500 / portTICK_PERIOD_MS);  // 0.5초 대기
      digitalWrite(G, LOW);   // LED 끄기
      Serial.println("Task2: LED OFF");
      xSemaphoreGive(xSemaphore);  // 자원 반환
    }
    vTaskDelay(1000 / portTICK_PERIOD_MS);  // 1초 대기
  }
}
void Task3(void *pvParameters) {
  while (1) {
    if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {
      // 자원 획득
      digitalWrite(B, HIGH);  // LED 켜기
      Serial.println("Task2: LED ON");
      vTaskDelay(2000 / portTICK_PERIOD_MS);  // 2초 대기
      digitalWrite(B, LOW);   // LED 끄기
      Serial.println("Task2: LED OFF");
      xSemaphoreGive(xSemaphore);  // 자원 반환
    }
    vTaskDelay(1000 / portTICK_PERIOD_MS);  // 1초 대기
  }
}

void setup() {
  Serial.begin(9600);
  pinMode(R, OUTPUT);
  pinMode(G, OUTPUT);
  pinMode(B, OUTPUT);

  // 세마포어 생성
  xSemaphore = xSemaphoreCreateBinary();
  if (xSemaphore == NULL) {
    Serial.println("Semaphore creation failed!");
    while (1); // 세마포어 생성 실패 시 무한 루프
  }

  // 세마포어 초기화 (1로 설정하여 첫 번째 태스크가 실행되도록 함)
  xSemaphoreGive(xSemaphore);

  // 태스크 생성
  xTaskCreate(Task1, "Task1", 128, NULL, 1, NULL);
  xTaskCreate(Task2, "Task2", 128, NULL, 1, NULL);
  xTaskCreate(Task3, "Task3", 128, NULL, 1, NULL);

  // RTOS 스케줄러 시작
  vTaskStartScheduler();
}

void loop() {
  // RTOS에서는 loop()를 사용하지 않음
}
```
### 설명 
* 세마포어 생성 : 이진 세마포어를 생성


# 뮤택스 
상호 배타적의 약어로, 여러 태스크가 공유 자원에 동시에 접근하는 것을 방지하기 위해 사용되는 동기화 도구

주로 자원에 대한 단독 접근을 보장하는 데 사용되며, 세마포어와 유사하지만 조금 더 특화된 용도로 사용됨.

### 역할
동기화 : 여러 태스크가 같은 자원에서 동시에 접근하여 데이터가 손상되거나 경쟁 조건이 발생하는 것을 방지
상호 배타성 보장 : 뮤텍스는 한 번에 하나의 태스크만 자원에 저근할 수 있도록 하여, 자원의 상태가 일관되도록 보장

### 동작
세마포어와 비슷하지만 주로 자원의 배타적 접근을 제어하는 데 사용됨. 여러 태스크가 뮤택스를 요청할 수 있지만, 뮤택스를 가진 태스크만 자원에 접근할 수 있음. 다른 태스크는 뮤텍스가 반환될 떄까지 기다려야 함.

뮤텍스 획득 -> 자원 사용 -> 뮤텍스 반환

* 세마포어: 일반적으로 카운팅 세마포어는 여러 태스크가 동시에 자원에 접근할 수 있도록 허용할 수 있습니다. 예를 들어, 자원에 동시에 3개의 태스크가 접근할 수 있게 하려면 카운팅 세마포어를 사용합니다.
* 뮤텍스: 항상 하나의 태스크만 자원에 접근할 수 있도록 보장합니다. 즉, 뮤텍스는 배타적 접근을 보장합니다.

 