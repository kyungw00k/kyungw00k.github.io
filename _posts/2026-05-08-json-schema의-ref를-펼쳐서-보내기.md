---
layout: post
title: "JSON Schema의 $ref를 펼쳐서 보내기"
date: 2026-05-08 15:00:00 +0900
categories:
  - Development
---

[anthropic-openai-proxy-go](https://github.com/kyungw00k/anthropic-openai-proxy-go)는 Anthropic API 요청을 OpenAI 호환 서버로 넘겨 주는 프록시다. LLM에 도구를 알려 줄 때는 도구의 입력 형식을 JSON Schema로 같이 보내는데, 이 스키마에 `$ref`가 있으면 문제가 생길 수 있다.

SDK로 스키마를 만들면 중첩된 타입은 보통 이렇게 나온다.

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

JSON Schema 규격에는 맞지만, 모든 OpenAI 호환 서버가 `$ref`를 지원하지는 않는다. 지원하지 않는 서버에서는 모델이 스키마에 맞지 않는 값을 만들어도 걸러지지 않는다.

그렇다고 서버마다 고칠 수는 없으니, 프록시에서 `$ref`를 실제 정의로 바꿔서 보내기로 했다.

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

`$ref`가 있는 자리에 정의를 복사해 넣고 `$defs`는 지우면 끝날 줄 알았는데, 만들다 보니 따로 챙겨야 할 게 몇 가지 나왔다.

## 자기 자신을 참조하면?

트리 같은 타입은 자기 자신을 참조한다. `Node`의 `children`이 `Node`의 배열이면, 정의를 끝없이 복사하게 된다.

그래서 지금 처리 중인 정의의 이름을 적어 두고, 같은 이름이 또 나오면 거기서 멈추게 했다.

```go
if stack[name] {
    return v // 순환이면 $ref를 그대로 둔다
}
stack[name] = true
resolved := visit(deepCopyJSON(def), depth+1, stack)
delete(stack, name)
```

처리가 끝나면 적어 둔 이름을 꼭 지워야 한다. 안 그러면 집 주소와 회사 주소에 `Address`를 한 번씩 쓴 평범한 스키마도 순환 참조로 처리된다.

순환이 아니어도 중첩이 아주 깊은 스키마가 들어올 수 있으니 깊이는 100단계까지만 허용했다.

## $ref와 같이 있는 필드

위 예제의 `description`처럼 `$ref`와 다른 필드가 같이 있을 수도 있다. 이때 `$ref`를 정의로 바꾸기만 하면 "배송지"라는 설명이 사라진다. 모델이 값을 채울 때 참고하는 설명이라 정의와 합쳐서 남겼다. 같은 필드가 양쪽에 있으면 정의 쪽 값을 쓰게 했다.

## 아직 안 되는 것

멈추게는 했지만, 순환 참조가 있는 스키마를 완전히 풀지는 못한다. 한 번 바꾼 뒤에도 안쪽에 `$ref`가 남는데, `$defs`는 이미 지워서 참조할 정의가 없다. 그래서 `$ref`를 지원하지 않는 서버에서는 여전히 문제가 된다.

외부 URL을 참조하는 `$ref`는 건드리지 않는다. 스키마를 파싱하지 못하면 원본을 그대로 보낸다. 이 기능 때문에 멀쩡한 요청이 실패하면 안 되기 때문이다.

코드는 [이 커밋](https://github.com/kyungw00k/anthropic-openai-proxy-go/commit/5f47068)에 있다. 표준 라이브러리만 썼고 170줄이 조금 안 된다.
