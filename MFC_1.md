# MFC 애플리케이션 구조 이해
## MFC란?

MFC( Microsoft Foundation Classes )는 Microsoft에서 제공하는 C++ 라이브러리로, Windows 애플리케이션 개발을 쉽게 해줌

MFC의 주요 특징:
* Windows API를 간단한 C++ 클래스 인터페이스로 제공.
* 버튼, 창, 대화 상자 등 다양한 UI 요소를 쉽게 구현 가능.
* Windows 메시지 처리 및 이벤트 핸들링을 자동화.
MFC를 사용하는 이유:
* 직접 Windows API를 사용하는 것보다 개발이 간편.
* 기존 Windows 애플리케이션과의 호환성이 뛰어남.


MFC의 주요 파일 및 클래스 :
* App.cpp : CWinApp 상속 : 애플리케니션의 시작점
* MainFrm.cpp : CFrameWnd 상속 : 메인 프레임 윈도우
* View.cpp : CView 상속 : 사용자 인터페이스와 출력 관리

MFC의 메시지 맵 (Message Map) 시스템 이해
* 메시지 핸들러 추가 방식 : ON_COMMAND 등

MFC의 클래스 계층 구조 
* CObject -> CCmdTarget -> CWinThread -> CWnd -> CView/CDialog 등
* 대화형 창(Dialog) 기반과 문서/뷰(Documents/Viwe) 기반의 차이 이해

# 버튼 클릭 이벤트 처리 & 텍스트 출력
![image](https://github.com/user-attachments/assets/e2cf37a0-adf9-453a-9b49-b412f8ef3f1e)

![image](https://github.com/user-attachments/assets/19fb6215-6257-408d-a987-41292e9f92e0)



