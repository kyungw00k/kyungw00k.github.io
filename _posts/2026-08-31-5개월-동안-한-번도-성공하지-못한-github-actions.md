---
layout: post
title: "5개월 동안 한 번도 성공하지 못한 GitHub Actions"
date: 2026-08-31 23:50:00 +0900
categories:
  - Development
---

[upbit CLI](https://github.com/kyungw00k/upbit)에는 업비트 API 문서를 매일 내려받아서, 바뀐 내용이 있으면 자동으로 PR을 만드는 워크플로가 있다. 3월에 만들었는데, 실행 기록을 열어 보니 지금까지 한 번도 성공한 적이 없었다. 남아 있는 실패 기록만 140번이다.

## 저장할 디렉터리가 없었다

실패한 곳은 문서를 내려받는 첫 단계였다.

```yaml
- name: Download latest llms.txt
  run: |
    curl -sf https://docs.upbit.com/kr/llms.txt -o docs/upbit-api/llms.txt.new
```

로그에는 종료 코드 23만 남아 있었다. 찾아보니 받은 내용을 파일에 쓰지 못했다는 뜻이다. 저장소에 `docs/upbit-api` 디렉터리가 없었던 건데, `-s` 옵션 때문에 에러 메시지도 안 나오고 있었다.

내려받기 전에 디렉터리를 만들어 주면 된다.

```yaml
  run: |
    mkdir -p docs/upbit-api
    curl -sf https://docs.upbit.com/kr/llms.txt -o docs/upbit-api/llms.txt.new
```

## 성공했는데 PR이 없다

수동으로 돌려 보니 이번엔 성공했다. 그런데 PR이 안 생겼다.

> 바뀐 게 없나?

그건 아니었고, `.gitignore`에 이런 게 있었다.

```
docs/upbit-api/
```

애초에 디렉터리가 저장소에 없었던 것도 이것 때문이었다. 문서를 받아 와도 git 입장에서는 바뀐 게 없으니, `create-pull-request` 액션도 만들 PR이 없다고 보고 그냥 정상 종료한다.

이 줄을 지우고 다시 돌리니 [첫 PR](https://github.com/kyungw00k/upbit/pull/1)이 올라왔다. 성공 표시만 보고 PR은 확인 안 했으면 그대로 지나갈 뻔했다.
