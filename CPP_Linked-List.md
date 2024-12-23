# 연결 리스트 Linked List
데이터를 일렬로 저장하는 선형 자료구조로, 각 데이터가 노드(Node) 형태로 저장됨. 노드는 데이터 필드와 다음 노드를 가르키는 포인터를 포함하여 연결된 형태로 구성 배열과는 달리 메모리에 연속적으로 저장될 필요가 없음. 연결 리스트는 동적 메모리 할당을 통해 필요할 때마다 노드를 추가하거나 삭제할 수 있어, 크기가 가변적이라는 특징이 있음.

## 연결 리스트 구조
### 연결 리스트의 각 노드는 크게 데이터 필드와 포인터 필드로 구성
* 데이터 필드 : 저장하려는 실제 데이터 값
* 포인터 필드 : 다음 노드의 주소를 가리키며, 이 포인터를 따라 리스트 내의 모든 노드를 탐색할 수 있음.

## 연결 리스트 종류
### 단일연결 리스트 Singly Linked List
각 노드가 하나의 포인터를 가지고 다음 노드를 가리키는 연결 리스트, 마지막 노드는 nullptr또는 NULL 을 가리키며, 이를 통해 리스트의 끝을 알 수 있음.
```cpp
#include <iostream>
using namespace std;

// Node 구조체 정의
struct Node {
    int data;
    Node* next; // 다음 노드를 가리키는 포인터
};

// 연결 리스트에 노드 추가 함수 (맨 앞에 추가)
void push(Node** head, int newData) {
    Node* newNode = new Node(); // 새로운 노드 생성
    newNode->data = newData; // 데이터 설정
    newNode->next = *head; // 다음 노드를 현재 head로 설정
    *head = newNode; // head를 새로운 노드로 갱신
}

// 연결 리스트 출력 함수
void printList(Node* node) {
    while (node != nullptr) {
        cout << node->data << " ";
        node = node->next;
    }
    cout << endl;
}

int main() {
    Node* head = nullptr;

    push(&head, 10);
    push(&head, 20);
    push(&head, 30);

    cout << "Linked List: ";
    printList(head);

    return 0;
}
```

### 이중 연결 리스트 Doubly Linked List 
각 노드가 두개의 포인터(이전 노드를 가리키는 포인터와 다음 노드를 가리키는 포인터)를 포함한 구조, 이로 인해 양방향으로 탐색할 수 있으며, 단일 연결 리스트에 비해 탐색 및 삭제가 더 효율적임.
```cpp
#include <iostream>
using namespace std;

// Node 구조체 정의
struct Node {
    int data;
    Node* prev; // 이전 노드를 가리키는 포인터
    Node* next; // 다음 노드를 가리키는 포인터
};

// 이중 연결 리스트에 노드 추가 함수 (맨 앞에 추가)
void push(Node** head, int newData) {
    Node* newNode = new Node();
    newNode->data = newData;
    newNode->next = *head;
    newNode->prev = nullptr;

    if (*head != nullptr) {
        (*head)->prev = newNode;
    }

    *head = newNode;
}

// 이중 연결 리스트 출력 함수
void printList(Node* node) {
    while (node != nullptr) {
        cout << node->data << " ";
        node = node->next;
    }
    cout << endl;
}

int main() {
    Node* head = nullptr;

    push(&head, 10);
    push(&head, 20);
    push(&head, 30);

    cout << "Doubly Linked List: ";
    printList(head);

    return 0;
}
```

원형 열결 리스트 Circular Linked List
마지막 노드가 첫번째 노드를 가리켜 리스트의 끝이 처음으로 연결되는 형태. 이를 통해 리스트의 끝에서 시작 지점으로 빠르게 돌아감.

### 장점
1. 동적 크기 조정 : 필요에 따라 메모리를 할당하고 해제할 수 있어, 배열처럼 크기가 고정되지 않음.
2. 빠른 삽입과 삭제 : 중간에 삽입하거나 삭제하는 작업이 빠르며, 특정 인덱스를 위한 요소 이동이 필요하지 않음.

### 단점 
1. 순차 접근 : 배열과 달리 인덱스 접근이 불가능하여, 특정 요소를 찾기 위해 처음부터 순차적으로 탐색해야함.
2. 추가 메모리 사용 : 각 노드가 포인터를 포함하여 메모리 공간을 더 많이 차지함


## 예시
메모리관리가 중요한 상황이나, 삽입과 삭제가 빈번하게 발생하는 경우 유리함. 운영체제의 프로세스 관리, 브라우저의 방문 기록 관리, 메모리 할당 알고리즘 등에 활용됨.
