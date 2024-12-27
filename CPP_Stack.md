# 스택 Stack
후입선출 (LIFO, Last In First Out) 방식의 자료구조, 나중에 추가된 데이터가 먼저 삭제되는 구조. 데이터는 스택의 맨 위에서만 추가하거나 삭제할 수 있음.

### 주요 연산
push : 스택의 맨 위에 새로운 데이터 추가
pop : 스택의 맨 위에 있는 데이터를 제거
top 또는 peek : 스택의 맨 위에 이쓴ㄴ 데이터를 반환하며, 삭제하지 않음.
isEmpty : 스택이 비어 있는지 확인

## 스택의 특징
* LIFO 구조 : 가장 최근에 추가된 데이터가 가장 먼저 삭제
* 제한된 접근 : 데이터의 추가와 삭제가 맨 위에서만 일어남


## stack 라이브러리 함수
| 함수         | 설명          |
|:-------------|:-------------|
| s.push(value)        | 스택의 상단에 value를 추가합니다.    | 
| s.pop()              | 스택의 상단 요소를 제거합니다.     | 
| s.top()              | 스택의 상단 요소를 반환합니다.       | 
| s.empty()            | 스택이 비어 있으면 true, 그렇지 않으면 false를 반환합니다.  | 
| s.size()             | 스택에 있는 요소의 개수를 반환합니다.       | 
| s.swap(stack2)       | 현재 스택과 stack2의 내용을 교환합니다.       | 

## 구현 
배열 또는 연결리스트를 사용하여 구현가능. 배열을 사용하면 고정 크기의 스택을 구현하고, 연결 리스트 사용하면 가변적인 크기의 스택을 구현 가능
```cpp
#include <iostream>
#define MAX 100 // 스택의 최대 크기 설정

class Stack {
    int arr[MAX]; // 배열로 스택을 구현
    int top; // 스택의 맨 위를 가리키는 인덱스

public:
    Stack() { top = -1; } // 스택 초기화

    // 스택에 요소 추가
    bool push(int x) {
        if (top >= (MAX - 1)) {
            std::cout << "Stack Overflow" << std::endl;
            return false;
        }
        arr[++top] = x;
        std::cout << x << " pushed into stack" << std::endl;
        return true;
    }

    // 스택에서 요소 제거
    int pop() {
        if (top < 0) {
            std::cout << "Stack Underflow" << std::endl;
            return 0;
        }
        return arr[top--];
    }

    // 스택의 맨 위 요소 확인
    int peek() {
        if (top < 0) {
            std::cout << "Stack is Empty" << std::endl;
            return 0;
        }
        return arr[top];
    }

    // 스택이 비었는지 확인
    bool isEmpty() { return (top < 0); }
};

int main() {
    Stack stack;
    stack.push(10);
    stack.push(20);
    stack.push(30);

    std::cout << "Top element is " << stack.peek() << std::endl;
    std::cout << stack.pop() << " popped from stack" << std::endl;
    std::cout << "Top element after pop is " << stack.peek() << std::endl;

    return 0;
}
```

## 활용 
1. 함수 호출 관리 : 함수 호출이 중첩될 때 함수 호출 정보를 스택에 쌓아두고, 함수가 종료되면 가장 최근의 호출 정보를 꺼내어 프로그램의 흐름을 관리함. 이는 함수의 재귀 호출에서도 사용됨
2. 문자열 역순 변환 : 문자열의 각 문자를 스택에 넣은 후, 다시 꺼내면서 역순으로 변환할 수 있음.
3. 수식의 괄호 검증 : 스택을 사용하여 수식 내 괄호의 짝이 맞는지 검증할 수 있음.
4. DFS Depth-First Search : 그래프 탐색 알고리즘에서 깊이 우선 탐색을 구현할 때  스택이 사용됨
5. 역추적 및 되돌리기 : 게임이나 소프트웨어에서 이전 상태로 되돌리기 기능을 구현할 때 사용됨

### 장점
* 간단한 구현 : 구조가 단순하고, 배열이나 연결 리스트로 쉽게 구현가능
* 효율적인 데이터 관리 : 데이터의 추가와 삭제가 O(1)의 시간 복잡도로 이루어져 효율적

### 단점
* 제한된 접근성 : 스택의 맨 위 요소에만 접근할 수 있으며, 중간 요소를 탐색하려면 추가적인 연산이 필요
* 크기 제한 : 배열 기반의 스택은 크기가 고정되어 있으며, 크기 초과 시 오버플로우가 발생할 수 있음.


