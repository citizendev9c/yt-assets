# 훅 ① 메일 보내기 막기 — 견본 (13장)

## 먼저 할 일
입력창에 `/mcp`를 쳐서 Gmail 서버의 정확한 이름과 도구 이름을 확인해요. 그 이름을 그대로 아래 요청에 넣어요.

## Claude에게 이렇게 말해요
> /mcp에 보이는 Gmail 도구 중 send_message, reply, forward, trash_message, trash_thread는 쓰기 직전에 무조건 막는 훅을 만들어 줘. create_draft는 막지 마.
> 훅은 이 폴더의 공용 설정 파일(.claude/settings.json)에 넣어 줘.

(create_draft = 초안 만들기. 개인 설정 파일에 들어가면 GitHub와 클라우드 예약이 이 훅을 못 읽어요.)

## 왜 훅이에요?
- CLAUDE.md의 "메일은 보내지 않는다"는 **부탁**이에요. Claude가 대부분 지키지만 100%는 아니에요.
- 훅은 Claude가 도구를 쓰기 **직전에 내 컴퓨터가 검사하는 규칙**이에요. Claude의 판단과 상관없이 매번 돌아요.

## 어디에 저장되나
- 이 폴더의 `.claude/settings.json` (이 폴더 = 이 프로젝트에만 적용)
- 앱에서 확인: 입력창에 `/hooks`

## 모양 (참고용 — 직접 쓰지 않아도 Claude가 만들어 줘요)
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^mcp__<Gmail 서버 이름>__(send_message|reply|forward|trash_message|trash_thread)$",
        "hooks": [
          { "type": "command", "command": "(Claude가 만든 명령: permissionDecision을 deny로 돌려 그 호출을 취소)" }
        ]
      }
    ]
  }
}
```

## 꼭 확인할 것
- Gmail 서버 이름은 계정·연결 방식에 따라 달라요. 꼭 `/mcp`에서 본 이름을 써요.
- 만든 뒤 "이 초안 보내 줘"라고 시험해요 → 막혀야 해요. 답장·전달도 한 번씩.
- 그리고 "답장 초안 만들어 줘"도 시험해요 → 이건 돼야 해요. 초안까지 막히면 훅을 다시 고쳐 달라고 해요.
- 훅은 '이 도구 호출'만 막아요. 클라우드 예약에서는 저장소 하나만 고른 일반 작업일 때 이 훅을 읽어요(16장). 거기서도 같은 시험을 해요.
