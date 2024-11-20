# 시스템 프로그래밍 개요
## 컴퓨터 시스템 Computer system 

컴퓨터 시스템은 하드웨어(CPU, RAM, VGA, HDD, etc)

운영체재 Operating System (Window, Mac, Linux, etc) 

애플리케이션 Applications (Chrome, Powerpint, Word, etc)


## 임베디드 시스템 Embedded System
임베디드 하드웨어 Embedded Hardware (Processor, I/O, Memory, etc) 

임베디드 운영체재 Embedded Operating System (Linux, uCos, VxWorks, etc)

유저 어플리케이션 User Applications

## PC 구성
### 하드웨어 구성 (CPU, 입출력 장치, 저장장치(HDD, RAM))

### 커널 (OS의 코어) 의 구성

파일 시스템 (파일관리) FAT

프로세스 관리

입출력장치 관리

프로세스(동작단위) 관리 

### System call interface / API 
OS 내부의 기능을 연동시킴

### 라이브러리 Libraries
구현된 함수들의 집합

### User application 
사용자 정의 구역

## C program Development Environment
Editor - 코드작성

Preprocess - 작성된 코드를 실행가능한 코드로 변환되는 곳

Compile - 메모리 배치 / 오브젝트 코드 생성

Link - 생성된 오브젝트 코드와 라이브러리 연결

Load - 메모리 할당

Execute - 실행

# 프로세스와 쓰레드
### 프로세스

고유의 스택을 갖는다

메모리들은 고유의 영역을 가진다.

파일 입출력을 가능하게하는 테이블을 갖는다.

고유의 프로세스 아이디 PID를 갖는다.












