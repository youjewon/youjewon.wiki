# String

문자열을 쉽게 저장하고 조작할 수 있도록 제공되는 클래스임.

다양한 기능을 통해 문자열을 다룰 수 있으며, 문자열을 선언하고 초기화하거나, 수정하고, 접극하는 방법도 간단.

## 선언 및 초기화
std::string은 여러 가지 방법으로 선언하고 초기화 가능
```cpp
#include <iostream>
#include <string>

int main() {
    std::string str1 = "안녕하세요";      // 문자열 리터럴로 초기화
    std::string str2("C++ 문자열");      // 생성자를 사용한 초기화
    std::string str3(5, 'a');            // 'a'로 5번 반복된 문자열 생성, 결과: "aaaaa"

    std::cout << str1 << std::endl;
    std::cout << str2 << std::endl;
    std::cout << str3 << std::endl;

    return 0;
}
```

### 문자열 연결
+ 연산자를 사용해 두 문자를 합칠 수 있음.
```cpp
std::string str4 = str1 + " " + str2;
std::cout << str4 << std::endl; // 결과: "안녕하세요 C++ 문자열"
```

### 문자열 길이 확인
length() 또는 size() 함수를 사용해 문자열의 길이를 확인할 수 있음.

```cpp
std::cout << "str1의 길이: " << str1.length() << std::endl;
```

### 문자 접근
[] 연산자나 at() 함수를 사용하여 특정 위치의 문자를 가져올 수 있다.
```cpp
char ch = str1[1];            // '녕'을 가져옴
char ch2 = str1.at(2);         // '하'를 가져옴
```

front() 함수를 사용하여 문자열의 첫번째 문자 반환

back() 함수를 사용하여 문자열의 마지막 문자 반환

```cpp
std::string str = "ABC";
str.front(); // A
str.back(); // C
```

begin() 문자열의 첫번째 문자를 가르키는 반복자(iterator 포인터)를 반환

end() 문자열의 마지막의 바로 다음을 가르키는 반복자(iterator 포인터)를 반환
```cpp
std::string str = "ABC";
str.begin(); // 0
str.end(); // 2
```


### 부분 문자열 추출
substr() 메소드를 사용하여 문자열을 추출할 수 있음.
```cpp
std::string sub = str1.substr(1, 3);  // "녕하세"를 추출 (1번 인덱스부터 3개의 문자)
```

### 문자열 찾기
find() 메소드를 사용하여 특정 문자열인나 문자를 찾을 수 있음.
```cpp
size_t pos = str1.find("하");   // "하"가 시작되는 위치를 반환 (없으면 `std::string::npos` 반환)
if (pos != std::string::npos) {
    std::cout << "문자 '하'의 위치: " << pos << std::endl;
}
```

### 문자열 비교
==, != 등의 연산자를 사용하여 문자열을 비교할 수 있음.
```cpp
if (str1 == "안녕하세요") {
    std::cout << "str1은 '안녕하세요'입니다." << std::endl;
}
```

### 문자열 수정
* append : 문자열의 끝에 다른 문자열을 추가
```cpp
str1.append(" 여러분");
```
* replace : 특정 위치의 문자를 다른 문자로 교체함.
```cpp
str1.replace(0, 2, "Hello");  // "안녕하세요"의 앞 2글자를 "Hello"로 교체
```
* erease : 특정 위치의 문자들을 제거
```cpp
str1.erase(0, 2);  // 앞 2글자를 제거
```
* resize : 문자열의 (메모리) 크기 재설정
```cpp
str1.resize(n) // 크기 재설정후 빈자리 공백
str1.resuze(n,'a') // 크기 재설정후 빈자리 'a'로 채움
```

### 여러줄을 입력을 하나의 std::string 에 저장
std::getline 메소드를 사용해서 여러줄의 문자를 한 std::string에 저장이 가능하다.

```cpp
#include <iostream>
#include <string>

int main() {
    std::string multiLineInput;
    std::string line;

    std::cout << "여러 줄의 텍스트를 입력하세요 (빈 줄 입력 시 종료):" << std::endl;
    while (true) {
        std::getline(std::cin, line);
        if (line.empty()) { // 빈 줄이 입력되면 종료
            break;
        }
        multiLineInput += line + '\n'; // 줄바꿈 추가
    }

    std::cout << "\n입력된 텍스트:\n" << multiLineInput << std::endl;
    return 0;
}
```
### 문자열 변환
* std::stoi: 문자열을 int로 변환.
* std::stof: 문자열을 float로 변환.
* std::stod: 문자열을 double로 변환.
* std::stoll: 문자열을 long long으로 변환.

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string str1 = "3.14159";
    string str2 = "9876543210";
    
    int i = stoi(str1);
    float f = stof(str1);
    double d = stod(str1);
    long long ll = stoll(str2);
    
    cout << "int: " << i << endl;  // 출력: int: 3
    cout << "float: " << f << endl;  // 출력: float: 3.14159
    cout << "double: " << d << endl; // 출력: double: 3.14159
    cout << "long long: " << ll << endl; // 출력: long long: 9876543210

    return 0;
}
```