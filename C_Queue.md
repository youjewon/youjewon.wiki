# 큐 Queue

선입선출 (First In First Out) 방식의 자료구조, 먼저 들어간 데이터가 먼저 나오는 구조. 큐의 구조는 줄을 서서 차례로 들어가고 나오는 것과 비슷함. 데이터는 뒤쪽(rear)에서 추가되고 앞쪽(front)에서 제거

## 주요 연산
1. enqueue : 뒤쪽에서 새로운 데이터 추가
2. dequeue : 앞쪽에서 데이터를 제거
3. front : 앞쪽에 있는 데이터를 반환, 삭제하지 않음.
4. isEmpty : 큐가 비어있는지 확인

## 특징
* FIFO 구조 : 먼저 들어간 데이터가 먼저 나옴
* 양쪽 접근 제한 : 데이터 추가는 뒤쪽에서만 제거는 앞쪽에서만 가능

## 구현
배열이나 연결리스트로 구현 가능하며, 배열로 구현시 순환 큐를 사용하는것이 효율적
```cpp
#include <iostream>
#define MAX 100 // 큐의 최대 크기 설정

class Queue {
    int arr[MAX]; // 배열로 큐를 구현
    int front, rear; // 큐의 앞과 뒤를 가리키는 변수

public:
    Queue() { 
        front = -1; 
        rear = -1; 
    }

    // 큐에 요소 추가
    bool enqueue(int x) {
        if (rear >= (MAX - 1)) { // 큐가 꽉 찬 경우
            std::cout << "Queue Overflow" << std::endl;
            return false;
        }
        if (front == -1) front = 0; // 처음 요소 추가 시 front 초기화
        arr[++rear] = x;
        std::cout << x << " enqueued into queue" << std::endl;
        return true;
    }

    // 큐에서 요소 제거
    int dequeue() {
        if (front == -1 || front > rear) { // 큐가 비어 있는 경우
            std::cout << "Queue Underflow" << std::endl;
            return 0;
        }
        return arr[front++];
    }

    // 큐의 앞 요소 확인
    int peek() {
        if (front == -1 || front > rear) { // 큐가 비어 있는 경우
            std::cout << "Queue is Empty" << std::endl;
            return 0;
        }
        return arr[front];
    }

    // 큐가 비었는지 확인
    bool isEmpty() { 
        return (front == -1 || front > rear); 
    }
};

int main() {
    Queue queue;
    queue.enqueue(10);
    queue.enqueue(20);
    queue.enqueue(30);

    std::cout << "Front element is " << queue.peek() << std::endl;
    std::cout << queue.dequeue() << " dequeued from queue" << std::endl;
    std::cout << "Front element after dequeue is " << queue.peek() << std::endl;

    return 0;
}
```

## 활용 
1. 운영체제의 프로세스 스케쥴링 : 작업을 순서대로 처리하는 스케줄링에서 큐를 사용함
2. 프린터 작업 대기열 : 프린터에서 출력할 파일을 순서대로 처리하기 위해 큐를 사용함
3. 데이터 스트림 처림 : 실시간 데이터를 스트림(네트워크 패킷)에서 데이터를 순서대로 처리할 때 큐를 사용함.
4. 너비 우선 탐색 BFS : 그래프 탐색에서 너비 우선 탐색을 구현 할 때 큐를 사용하여 탬색 순서를 관리

### 장점 
* 간단한 구조 : FIFO 구조로 간단히 데이터의 순서를 관리할 수 있음.
* 효율적인 데이터 처리 : 데이터를 차례로 처리하는 데 적합함.

### 단점 
* 접근제한 : 큐의 중간 요소에 접근하려면 추가 연산이 필요
* 고정 크기 문제 : 배열 기반 큐에서는 고정된 크기만 사용할 수 있으며, 크기 초과시 순환큐 구조를 사용해야함.