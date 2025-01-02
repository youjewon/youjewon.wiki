# MFC 애플리케이션 구조 이해

* MFC의 주요 파일 및 클래스 :
    * App.cpp : CWinApp 상속 : 애플리케니션의 시작점
    * MainFrm.cpp : CFrameWnd 상속 : 메인 프레임 윈도우
    * View.cpp : CView 상속 : 사용자 인터페이스와 출력 관리

* MFC의 메시지 맵 (Message Map) 시스템 이해
    * 메시지 핸들러 추가 방식 : ON_COMMAND 등

* MFC의 클래스 계층 구조 
    * CObject -> CCmdTarget -> CWinThread -> CWnd -> CView/CDialog 등
    * 대화형 창(Dialog) 기반과 문서/뷰(Documents/Viwe) 기반의 차이 이해

### 실습_ "Hello, MFC!" 텍스트 출력


![image](https://github.com/user-attachments/assets/065b63cb-1aa9-4561-a1e9-95bf39a7a77c)


