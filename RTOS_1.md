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


