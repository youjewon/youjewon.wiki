# 계산기 기능 구현하기

MFC 다뤄보기 1일차 오늘은 가단한 계산기 기능을 구현해 보려고 한다.

가장 간단한 미니 프로젝트로 버튼과 텍스트 필드를 사용하여 기본적인 산술 연산(더하기, 빼기, 곱하기, 나누기)을 구현하기

학습 내용 :
* 버튼, 텍스트 박스, 레이블 컨트롤 사용법.
* 버튼 클릭 이벤트 처리
* 사용자 입력 데이터 읽기 / 쓰기


# 프로젝트 생성
Visual Studio 실행 후 MFC App으로 프로젝트 생성 / 애플리케이션 설정은 "대화 기반 상자" 다이얼로그 기반 프로젝트 생성 "기본 설정은 그대로 유지"

# UI 설계

* Edit Contorl 2개 : 숫자 입력용
* Button 4개 : 더하기,빼기, 곱하기, 나누기 버튼
* Static Text 1개 : 결과 표시용

# 제어 변수 추가
Edit Contorl,Static Text 변수로 사용하기 위한 설정
1. 다이얼로그 우클릭 > 변수 추가

![image](https://github.com/user-attachments/assets/6681801a-9df7-49cf-beb5-d57d6e17a206)


2. Edit Contorl,Static Text 범주를 "값"으로 변경 후 변수 형식을 사용할 자료형으로 변경 Edit Contorl 은 int, Static Text 는 CString 으로 설정

![image](https://github.com/user-attachments/assets/0cc32e62-ddf0-4358-9e88-169ba57b553c)

# 버튼 클릭 이벤트 처리

1. 버튼 다이얼로그 우클릭 > 이벤트 처리기 추가

![image](https://github.com/user-attachments/assets/06a717e1-68b8-4642-a3ed-1b24fa6e4fc5)

2. 클래스 목록 CCalculatorAppDlg로 설정 후 확인

![image](https://github.com/user-attachments/assets/bbd8c765-e53e-4c10-a0a2-f3c29981ce98)

3. 함수 구현 : CalculatorDlg.cpp 에서 이벤트 처리 코드 추가

```cpp
void CCalculatorDlg::OnBnClickedButtonAdd() {
    UpdateData(TRUE); // 입력값 가져오기
    m_Result.Format(_T("%d"), m_Num1 + m_Num2); // 결과 계산
    UpdateData(FALSE); // 결과 업데이트
}
```

# 결과 

![image](https://github.com/user-attachments/assets/c4b49712-0394-4044-9212-60c302c3625f)

# 코드

https://github.com/youjewon/embedded-study/tree/main/C%2B%2B/MFC/Calculator

