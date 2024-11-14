# Array
배열은 가장 기본적인 자료구조 중 하나로, **연속된 메모리 공간에 동일한 데이터 타입의 요소들을 저장** 하는 구조. 배열은 특히 빠른 접근 속도 덕분에 다양한 알고리즘과 자료구조 구현에 필수적

***

### 배열의 특징
* 고정된 크기 : 배열의 크기는 일반적으로 선언 시 고정되며, 이후 크기를 변경할 수 없음
* 연속된 메모리 공간 사용 : 배열은 요소들이 메모리에 연속적으로 저장되어 인덱스를 통해 빠르게 요소에 접근할 수 있음.
* 빠른 인덱스 접근 : 배열은 인덱스를 이용하여 요소에 직접 접근할 수 있어 접근시간 복잡도가 O(1)임

### 장점
* 빠른 접근 속도 : 특정 인덱스의 요소를 직접 읽고 쓸 수 있어 빠름.
* 단순한 구조 : 연속된 메모리 공간에 데이터가 배치되므로 관리가 쉽다.

### 단점 
* 고정된 크기 : 동적으로 크기 조정이 불가능하여 메모리가 낭비되거나, 더 많은 메모리가 필요할 경우 문제가 될 수 있다.
* 삽입과 삭제의 비효율성 : 특정 위치에 요소를 삽입하거나 삭제하려면 해당 위치 이후의 모든 요소를 이동해야 함.이로 인해 삽입,삭제가 비효율적일 수 있음.

***
## 사용
C 스타일의 배열과 STL 기반의 std::array와 std::vector 방식으로 사용이 가능

C 스타일 배열 
* 크기를 고정하는 일반적인 배열
* 배열 요소는 인덱스로 접근하며, 인덱스는 0 부터 시작
```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[5] = {1, 2, 3, 4, 5};  // 정수형 배열 선언
    cout << "First element: " << arr[0] << endl;  // 인덱스 0 접근
    arr[2] = 10;  // 세 번째 요소를 10으로 변경
    for (int i = 0; i < 5; ++i) {
        cout << arr[i] << " ";
    }
    return 0;
}
```

STL의 std::array
* C++ 11부터 제공되며, 고정 크기 배열을 안전하게 다룰 수 있도록 STL클래스임
* 범위 검사를 지원하고, 함수와의 매개변수 전달 등에서 더 안전하게 사용할 수 있음.
```cpp
#include <iostream>
#include <array>
using namespace std;

int main() {
    array<int, 5> arr = {1, 2, 3, 4, 5};  // 크기가 5인 정수형 array
    cout << "First element: " << arr[0] << endl;
    arr[2] = 10;  // 세 번째 요소를 10으로 변경
    for (int i = 0; i < arr.size(); ++i) {
        cout << arr[i] << " ";
    }
    return 0;
}

```
STL의 std::vector
* 동적 크기 배열로, 크기를 동적으로 조정할 수 있는 배열
* 필요에 따라 메모리를 자동으로 확장해주기 때문에 고정 크기 배열의 한계를 극복할 수 있음
```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> vec = {1, 2, 3, 4, 5};  // 동적 배열(vector) 선언
    vec.push_back(6);  // 요소 추가
    vec[2] = 10;  // 세 번째 요소를 10으로 변경
    for (int i = 0; i < vec.size(); ++i) {
        cout << vec[i] << " ";
    }
    return 0;
}
```
***

# 사용 예시
## 선형 탐색
배열에서 특정값을 찾기 위해 모든 요소를 순회하는 방법. 시간 복잡도는 O(n).
```cpp
int linearSearch(int arr[], int n, int key) {
    for(int i = 0; i < n; i++)
    {
        if(arr[i] == key) {
            return i;   // key의 인덱스 반환
        }
    }
    return -1; // key를 찾지 못함
}
```

## 버블 정렬
배열의 두 요소를 비교하여 크기 순서대로 정렬하는 알고리즘. 시간복잡도는 O(n^2)
```cpp
void bubbleSort(int arr[], int n){
    for(int i = 0;i < n - 1 ; i++) {
        for(int j = 0; j < n - i - 1; j++) {
            if(arr[i] > arr[j + 1]) {
                swap(arr[j], arr[j+1]);
            }
        }
    }
}
```

***
## 대표적인 예제
최댓값과 최소값 찾기
배열에서 최댓값과 최솟값을 찾는 간단한 알고리즘
```cpp
#include <iostream>
#include <limits.h>
using namespace std;

int main() {
    int arr[] = {3, 1, 4, 1, 5, 9};
    int n = sizeof(arr) / sizeof(arr[0]);

    int max_val = INT_MIN;
    int min_val = INT_MAX;

    for (int i = 0; i < n; i++) {
        if (arr[i] > max_val) max_val = arr[i];
        if (arr[i] < min_val) min_val = arr[i];
    }

    cout << "Maximum: " << max_val << endl;
    cout << "Minimum: " << min_val << endl;

    return 0;
}
```

이진 탐색
정렬된 배열에서 특정 요소를 찾는 이진 탐색 알고리즘. 시간 복잡도는 O(log n)
```cpp
int binarySearch(int arr[], int left, int right, int key) {
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == key) return mid;
        if (arr[mid] < key) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}

```
