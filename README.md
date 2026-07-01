# VRChatFriends
이 리포지토리는 WinFrom/WPF 연습용 리포지토리 입니다.
주제는 VRChat 온라인 친구 리스트를 VRChat API로 받아오려고 기획 했습니다.
당시 VRCX 프로젝트가 존재하지 않았기에 유용한 툴로써 아이디어를 기획했으나,
당시 실력이 부족하여 프로젝트가 진전하지 않은 채 폐기되었습니다.

대안 프로젝트 VRCX https://github.com/vrcx-team/VRCX


### 솔루션 내 프로젝트 리스트
- drawrect (테스트, WinForm)
- drawRect2 (테스트, WinForm)
- VRChat_ScreenSizeEdit (테스트, WPF)
- VRChatApi (클래스 라이브러리, 외부 오픈소스)
- VRChatFriends (테스트 로그인 프로그램, WPF)
- WinFormsApp1 (테스트, WinForm, 기능없음)

### VRChat_ScreenSizeEdit
![size_editor](images/size_editor.png)
VRChat의 윈도우 크기를 지정한 픽셀로 맞춰주는 프로그램입니다.
VR을 착용하고 있으면 윈도우 크기가 마음대로 변할 때가 있는데, OBS 같은 프로그램으로 녹화하게 되면
윈도우를 딱 정해진 크기로 맞추기 힘들어 만들었습니다.
FindWindow로 제목이 "vrchat"인 창을 찾아 SetWindowPos로 크기를 바꾸고, 700ms 타이머를 돌려 창 크기가 다시 틀어져도 지정 크기로 되돌립니다.
해상도 프리셋을 목록으로 관리해 settings.xml에 저장하고, "타이틀바 제외" 옵션으로 창 전체가 아닌 클라이언트 영역 기준으로 맞출 수 있습니다. 마우스로 화면 좌표를 재는 반투명 오버레이 창도 들어 있습니다.
MvvmLight 기반 WPF 연습 프로젝트입니다.

### VRChatApi
VRChat REST API(api.vrchat.cloud)를 감싸는 외부 오픈소스 클래스 라이브러리입니다(GPL v3).
친구, 유저, 월드, 아바타, 즐겨찾기, 모더레이션 등의 엔드포인트를 HttpClient + async로 감싸고 Newtonsoft.Json으로 응답을 파싱합니다.
이 저장소의 원래 목표인 친구 리스트 조회를 위해 가져온 것으로, 영어 원본 코드에 한국어 주석을 덧붙인 흔적이 남아 있습니다.

### VRChatFriends
![login](images/login.png)
머터리얼 디자인(MaterialDesignInXaml)을 적용해 VRChat 로그인 윈도우를 만들어 본 WPF 연습 프로젝트입니다.
로그인 폼 화면만 구현했고, 실제 로그인 동작은 없습니다.
프레임 없는 커스텀 창, 페이지 네비게이션, 자동 로그인 설정 저장 등 뼈대는 잡아 뒀으나 대부분 미구현 상태로 남았습니다.
VRChatApi 라이브러리를 연동하려 했으나 프로젝트 참조가 주석 처리돼 실제로는 연결되지 않았습니다.

### drawrect, drawRect2 (WinForm)
화면 캡처 영역을 지정하는 방법을 실험한 테스트 프로젝트입니다.

- drawrect: 화면 전체를 덮는 반투명 레이어드 윈도우(WS_EX_LAYERED) 위에서 마우스로 드래그해 빨간 사각형 영역을 그립니다. 드래그하는 동안 배경을 비트맵으로 저장해 뒀다가 이전 사각형 테두리만 되돌려 지우는 방식으로, 깜빡임 없이 선택 영역을 갱신합니다. UpdateLayeredWindow, BitBlt, GetForegroundWindow, GetWindowRect, RegisterHotKey 등 캡처 툴에 필요한 Win32 API를 두루 선언해 뒀으나 실제로는 영역 그리기까지만 동작합니다.
- drawRect2: EnumChildWindows로 특정 프로세스 창의 자식 윈도우 핸들을 전부 열거합니다. 실행 시 자기 프로세스의 자식 핸들을 리스트로 수집하는 것까지만 하며, 화면에 표시하는 기능은 없습니다. 창 구조를 파악하려던 실험입니다.
