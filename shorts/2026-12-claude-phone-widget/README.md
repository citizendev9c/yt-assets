# 클로드로 휴대폰 홈 화면 위젯 만들기 — 다음 회의 준비물, 답 안 한 견적 메일

쇼츠: https://www.youtube.com/shorts/2EXjgYxe1Go

클로드 앱에 부탁하면 휴대폰 홈 화면에 올릴 위젯을 만들어 줍니다. 위젯은 앱을 열지 않아도 내용이 바뀝니다. 이 문서는 아이폰에서 위젯 두 개(다음 회의, 답 안 한 견적 메일)를 만들어 본 순서와 요청문, 회사 구글 계정에서 메일이 가려질 때 고치는 곳을 정리했어요.

## 준비

- 클로드 Pro·Max·Ultra 요금제 (위젯은 베타예요)
- 아이폰·아이패드는 iOS 26.4 이상, 안드로이드는 Android 12 이상에 최신 클로드 앱
- 위젯에 띄울 앱 연결: 구글 캘린더, 지메일 (클로드가 처음 읽을 때 '읽어도 될까요?'를 물어봐요)

### 앱 연결하기

위젯이 쓸 앱이 연결돼 있지 않으면, 대화창의 위젯 미리보기에 `This widget needs Gmail`과 `Connect...` 버튼이 떠요.

1. `Connect...`를 눌러요. `Plugins` 화면의 `Connectors` 칸이 Gmail을 찾아 둔 채로 열려요.
2. `Gmail`을 누르고 내 구글 계정을 연결해요. 연결된 계정은 `Accounts`에 `Connected`로 보여요.
3. 대화로 돌아가면 위젯 미리보기에 내용이 떠요. 캘린더 위젯에 같은 안내가 뜨면 `Google Calendar`를 같은 순서로 연결해요.

![Connect...를 누르면 열리는 Plugins 화면과 연결된 계정](images/connect.jpg)

## 1. 위젯 만들기

클로드 앱 입력창에 그대로 붙여 넣어요.

**다음 회의 위젯**

```
다음 회의 제목·시간과 준비할 것을 보여 주는 홈 화면 위젯 만들어 줘. 누르면 바로 회의에 들어갈 수 있게. 내 기본 캘린더 일정만 봐 줘.
```

**답 안 한 견적 메일 위젯**

```
아직 답 안 한 견적 문의 메일 개수와 제목 세 개를 보여 주는 홈 화면 위젯 만들어 줘.
```

- 클로드가 대화창에 위젯 미리보기를 그려 줘요. 미리보기 아래 `Show all sizes`로 크기별 모양을 볼 수 있어요.
- 준비할 것은 캘린더 일정의 메모 칸에 적어 두면 위젯에 그대로 떠요. 작은 크기는 자리가 좁아 '준비 2개'처럼 개수만 나오니, 내용까지 보려면 중간 크기 이상을 쓰세요.
- 메일 위젯은 '최근 60일, 제목에 견적이 들어간 메일 중 마지막 메일이 내가 보낸 것이 아닌 것'을 셌어요. 세는 기준이 마음에 안 들면 대화로 바꿔 달라고 하면 돼요.

## 2. 홈 화면에 올리기

1. 홈 화면 빈 곳을 길게 누르고 위젯 추가로 들어가요.
2. `위젯 검색`에서 `Claude`를 찾아요.
3. 옆으로 넘겨 **`Widgets`**(Ask Claude to build one.)를 고르고 `위젯 추가`를 눌러요. `Claude quick actions`·`Code shortcuts`는 다른 위젯이에요.

![위젯 검색에서 Claude를 찾고 Widgets에서 위젯 추가](images/add-widget.jpg)

4. 올라간 위젯을 길게 누르고 `위젯 편집` → `위젯` 칸의 `Choose`에서 방금 만든 위젯을 골라요.

![위젯 편집의 Choose와 만든 위젯 목록](images/choose-widget.jpg)

## 3. 앱을 안 열어도 바뀌는지

밤 11시에 회의를 넣어 두고 기다려 봤어요. 회의 중에는 '진행 중'이 떴고, 회의가 끝난 뒤 앱을 열지 않았는데 위젯이 다음 날 미팅으로 넘어가 있었어요.

![회의 위젯: 회의 중 → 회의 끝난 뒤](images/meeting-before-after.jpg)

- 클로드 안내로는 보통 15&#126;60분마다 새 내용을 받아요(실제 시점은 휴대폰이 정해요).
- **일주일에 한 번은 클로드 앱을 열어 주세요.** 캘린더·메일처럼 연결한 앱을 읽는 위젯은 7일쯤 앱을 열지 않으면 새 내용을 받지 못하고 'Update in Claude'가 떠요.

## 4. 회사 구글 계정에서 메일 제목이 가려질 때

회사 구글 계정(Google Workspace)으로 만들었더니 메일 위젯에 개수만 있고 제목이 가려졌어요. 위젯 고장이 아니라 회사 계정의 기본 보안 설정 때문이었어요. 회사 밖 사람이 보낸 메일을 클로드 같은 외부 AI가 읽으려면 그때마다 사용자 승인을 받게 되어 있는데, 홈 화면 위젯에서는 그 승인을 받지 못했어요.

관리자가 아래 설정을 바꾸니 제목이 떴어요.

- Google 관리 콘솔 → **AI and agents** → **Agent access controls** → **User review for external agents** → **External data access**를 **Allow**(허용)로

![메일 위젯: 설정 바꾸기 전 → 허용 뒤](images/mail-before-after.jpg)

**주의:** 이 설정은 클로드만이 아니라, 그 사용자가 구글 Workspace 연결(MCP·CLI)로 붙인 외부 AI 모두에 걸려요. 허용하면 다른 외부 AI도 회사 밖에서 온 메일을 승인 없이 읽게 돼요. 회사 전체에 켜지 말고 위젯을 쓸 사람만 조직 단위나 그룹으로 골라 허용하세요. 관리자가 아니면 회사 관리자에게 이 경로를 전해 주세요.

- 내 캘린더에 직접 넣은 일정은 이 설정 없이도 회의 위젯에 바로 떴어요. 거래처가 보낸 초대 일정은 시험하지 않았어요(같은 규칙이 회사 밖 일정에도 걸린다고 구글 도움말에 나와요).

## 이렇게도 써 보세요

자주 확인하는 정보면 무엇이든 위젯으로 부탁해 볼 수 있어요.

```
오늘 일정 중 장소가 있는 일정만 시간순으로 보여 주는 위젯 만들어 줘.
```

```
이번 주에 마감인 일정과 남은 날짜를 보여 주는 위젯 만들어 줘.
```

(위 두 요청문은 이 시험에서 돌려 보지 않았어요. 만든 뒤 미리보기로 한 번 확인하세요.)

## 원문

- 클로드 도움말: Make your own Home Screen widgets with Claude for iOS — https://support.claude.com/en/articles/18999074
- 클로드 글: Make your own phone widgets with Claude — https://claude.com/resources/articles/make-widgets
- 클로드 업데이트 소식 — https://claude.com/changelog/home-screen-widgets-from-claude
- 구글 워크스페이스 관리자 도움말: Control which apps access Google Workspace data — https://knowledge.workspace.google.com/admin/apps/control-which-apps-access-google-workspace-data
