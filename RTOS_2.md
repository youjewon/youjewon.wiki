# 태스크 스케줄링 이해
RTOS는 여러 태스크를 동시에 실행할 수 있지만, 사실상 CPU는 한 번에 하나의 작업만 수행함. RTOS 스케줄러가 이를 관리함

### RTOS의 스케줄링 방식
1. 우선순위 기반 스케줄링 
* 태스크마다 우선순위를 설정하고, 우선순위가 높은 태스크가 먼저 실행됨
* 같은 우선순위의 태스크는 라운드 로빈 방식으로 실행됨
>* 라운드 로빈 방식 : 프로세스 관리나 네트워크 패킷 처리등의 스케줄링 알고리즘

2. idle Task
* 실행 가능한 태스크가 없을 때 RTOS가 실행하는 기본 태스크
* 주로 전력 관리와 같은 작업을 처리

# 실습
### 두 개의 태스크를 실행하고, 우선순위를 조정하여 실행 결과를 비교
```ino
#include <Arduino_FreeRTOS.h>

void TaskHighPriority(void *pvParameters) {
  while (1) {
    Serial.println("High Priority Task Running");
    vTaskDelay(1000 / portTICK_PERIOD_MS);  // 1초 대기
  }
}

void TaskLowPriority(void *pvParameters) {
  while (1) {
    Serial.println("Low Priority Task Running");
    vTaskDelay(1000 / portTICK_PERIOD_MS);  // 1초 대기
  }
}

void setup() {
  Serial.begin(9600);

  // 높은 우선순위 태스크 생성
  xTaskCreate(TaskHighPriority, "High", 128, NULL, 2, NULL);

  // 낮은 우선순위 태스크 생성
  xTaskCreate(TaskLowPriority, "Low", 128, NULL, 1, NULL);

  vTaskStartScheduler();  // RTOS 스케줄러 시작
}

void loop() {
  // RTOS에서는 loop()를 사용하지 않음
}
```
## 결과
1. 우선순위가 높은 태스크는 항상 실행
2. 우선순위가 낮은 태스크는 높은 태스크의 vTaskDelay() 동안에만 실행됨


# Queue를 이용한 태스크 간 통신
태스크 A가 데이터를 생성하여 Queue로 전송 / 여러 데이터 수집도 가능
태스크 B는 Queue에서 데이터를 읽어 시리얼로 출력
```ino
#include <Arduino_FreeRTOS.h>
#include <queue.h>

// Queue 핸들 정의
QueueHandle_t sensorQueue;

// 센서 데이터 구조체
typedef struct {
  int sensorID;    // 센서 ID (1: 온도, 2: 조도)
  int sensorValue; // 센서 값
} SensorData;

// 센서 읽기 태스크
void TaskReadSensors(void *pvParameters) {
  (void) pvParameters;

  int tempSensorPin = A0; // 온도 센서 핀
  int lightSensorPin = A1; // 조도 센서 핀

  SensorData data; // Queue에 보낼 데이터 구조체

  while (1) {
    // 온도 센서 읽기
    data.sensorID = 1; // ID 1: 온도 센서
    data.sensorValue = analogRead(tempSensorPin);
    xQueueSend(sensorQueue, &data, portMAX_DELAY); // Queue에 데이터 전송

    // 조도 센서 읽기
    data.sensorID = 2; // ID 2: 조도 센서
    data.sensorValue = analogRead(lightSensorPin);
    xQueueSend(sensorQueue, &data, portMAX_DELAY); // Queue에 데이터 전송

    vTaskDelay(1000 / portTICK_PERIOD_MS); // 1초 간격으로 센서 읽기
  }
}

// 데이터 처리 태스크
void TaskProcessData(void *pvParameters) {
  (void) pvParameters;

  SensorData receivedData;

  while (1) {
    // Queue에서 데이터 받기
    if (xQueueReceive(sensorQueue, &receivedData, portMAX_DELAY) == pdPASS) {
      if (receivedData.sensorID == 1) {
        Serial.print("Temperature Sensor Value: ");
      } else if (receivedData.sensorID == 2) {
        Serial.print("Light Sensor Value: ");
      }
      Serial.println(receivedData.sensorValue);
    }
  }
}

void setup() {
  Serial.begin(9600);

  // Queue 생성 (최대 5개의 구조체 저장 가능)
  sensorQueue = xQueueCreate(5, sizeof(SensorData));
  if (sensorQueue == NULL) {
    Serial.println("Queue creation failed!");
    while (1); // 무한 루프 (에러 처리)
  }

  // 태스크 생성
  xTaskCreate(TaskReadSensors, "ReadSensors", 128, NULL, 2, NULL);
  xTaskCreate(TaskProcessData, "ProcessData", 128, NULL, 1, NULL);

  // RTOS 스케줄러 시작
  vTaskStartScheduler();
}

void loop() {
  // RTOS에서는 loop()를 사용하지 않음
}
```
## 설명 및 결과
센서 읽기 태스크에서는 구조체를 이용해서 ID 와 값을 함께 전송하고 데이터 처리 태스크에서는 
