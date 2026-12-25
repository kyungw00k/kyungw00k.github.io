---
layout: post
title: "5개월 동안 한 번도 성공하지 못한 GitHub Actions"
date: 2026-08-31 23:50:00 +0900
categories:
  - Development
---

[upbit CLI](https://github.com/kyungw00k/upbit)에는 업비트 API 문서를 매일 받아 두는 워크플로가 있다. 문서가 바뀌면 자동으로 PR을 만들어 주는 용도다. 3월에 만들었는데, 열어 보니 실행 기록이 온통 빨간색이었다.

> 기록에 남은 실패만 140번

성공은 0번.

## curl exit 23

실패한 곳은 문서를 내려받는 첫 단계였다.

```yaml
- name: Download latest llms.txt
  run: |
    curl -sf https://docs.upbit.com/kr/llms.txt -o docs/upbit-api/llms.txt.new
```

curl의 종료 코드 23은 받은 내용을 파일에 쓰지 못했다는 뜻이다. `docs/upbit-api` 디렉터리가 저장소에 없었다. `-s` 때문에 에러 메시지도 안 나와서 숫자만 덩그러니 남아 있었다.

`mkdir -p` 한 줄이면 끝난다.

```yaml
  run: |
    mkdir -p docs/upbit-api
    curl -sf https://docs.upbit.com/kr/llms.txt -o docs/upbit-api/llms.txt.new
```

## 초록불인데 PR이 없다

수동으로 돌려 보니 이번엔 성공했다. 그런데 PR이 안 생겼다.

범인은 `.gitignore`였다.

```
docs/upbit-api/
```

저장소에 디렉터리가 없었던 이유도 이거다. 파일을 아무리 받아 와도 git 입장에서는 바뀐 게 없으니, `create-pull-request` 액션은 할 일이 없다고 보고 조용히 끝난다. 실패도 아니다.

저 줄을 지우고 다시 돌리니 [첫 PR](https://github.com/kyungw00k/upbit/pull/1)이 올라왔다.

첫 번째 문제만 고치고 초록불을 본 다음 덮었으면, 그다음부터는 매일 성공하면서 아무것도 안 하는 워크플로가 됐을 거다.
