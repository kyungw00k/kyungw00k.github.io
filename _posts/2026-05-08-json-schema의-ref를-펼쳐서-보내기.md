---
layout: post
title: "JSON Schema의 $ref를 펼쳐서 보내기"
date: 2026-05-08 15:00:00 +0900
categories:
  - Development
---

[anthropic-openai-proxy-go](https://github.com/kyungw00k/anthropic-openai-proxy-go)는 Anthropic API 요청을 OpenAI 호환 서버로 넘겨 주는 프록시다. LLM에 도구를 쥐여 줄 때는 입력 형식을 JSON Schema로 같이 보내는데, 여기에 `$ref`가 있으면 문제가 될 수 있다.

SDK로 스키마를 만들면 중첩된 타입이 보통 이런 모양으로 나온다.

```json
{
  "type": "object",
  "properties": {
    "address": { "$ref": "#/$defs/Address", "description": "배송지" }
  },
  "$defs": {
    "Address": {
      "type": "object",
      "properties": { "city": { "type": "string" } }
    }
  }
}
```

규격에는 맞다. 그런데 뒤에 붙는 서버가 `$ref`를 다 풀어 주는 건 아니다. 그러면 모델이 스키마를 안 지켜도 막아 줄 게 없다.

서버마다 고쳐 달라고 할 수는 없으니 프록시에서 미리 펼쳐서 보내기로 했다.

```json
{
  "type": "object",
  "properties": {
    "address": {
      "type": "object",
      "description": "배송지",
      "properties": { "city": { "type": "string" } }
    }
  }
}
```

`$ref` 자리에 정의를 복사해 넣고 `$defs`는 지운다. 그런데 몇 가지 더 챙길 게 있었다.

## 자기 자신을 가리키면

트리 같은 타입은 자기 자신을 참조한다. `Node`의 `children`이 다시 `Node`의 배열이면 끝없이 펼쳐진다.

그래서 지금 펼치는 중인 이름을 기억해 두고, 같은 이름을 또 만나면 거기서 멈춘다.

```go
if stack[name] {
    return v // 순환이면 $ref를 그대로 둔다
}
stack[name] = true
resolved := visit(deepCopyJSON(def), depth+1, stack)
delete(stack, name)
```

끝나고 `delete`를 하는 게 중요하다. 안 지우면 `Address`를 집 주소와 회사 주소에 두 번 쓴 평범한 스키마까지 순환으로 오해한다.

순환은 아니어도 아주 깊은 스키마가 올 수 있으니 깊이도 100단계로 막았다.

## 옆에 붙은 설명

위 예제의 `description`처럼 `$ref` 옆에 다른 필드가 붙기도 한다. 정의로 통째로 갈아 끼우면 "배송지"라는 설명이 사라진다. 모델은 이 설명을 보고 값을 채우니까 합쳐서 남겼다. 같은 이름이 양쪽에 있으면 정의 쪽을 쓴다.

## 안 되는 것

순환 참조는 결국 못 푼다. 한 단계 펼친 뒤 안쪽 `$ref`는 남는데, `$defs`는 지웠으니 가리킬 곳이 없다. 이런 스키마를 거절하는 서버라면 여전히 거절할 거다.

외부 URL을 가리키는 `$ref`는 건드리지 않고, 스키마를 읽다가 실패하면 원본을 그대로 보낸다. 고쳐 보려다 멀쩡한 요청까지 막으면 곤란하니까.

코드는 [이 커밋](https://github.com/kyungw00k/anthropic-openai-proxy-go/commit/5f47068)에 있다. 표준 라이브러리만 썼고 170줄이 안 된다.
