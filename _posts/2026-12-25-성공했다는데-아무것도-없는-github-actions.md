---
layout: post
title: "성공했다는데 아무것도 없는 GitHub Actions"
date: 2026-12-25 17:00:00 +0900
categories:
  - Development
---

이 블로그에는 한 주 동안의 GitHub 활동을 모아 글로 올려 주는 워크플로가 있다. 1월에 만들었다. 그런데 올라온 글이 하나도 없다.

실행 기록을 보면 남아 있는 네 번 모두 성공이다.

> 그럼 글은 어디 갔지?

## 파일이 중간에 끊겨 있었다

글을 만드는 부분은 줄이면 이렇게 생겼다.

```yaml
      - name: Generate weekly log
        run: |
          echo "..."
          cat > "_posts/${FILENAME}" <<EOF
---
layout: post
title: "Weekly Log"
---

${CONTENT}
EOF

      - name: Commit and push
        run: |
          git add _posts/
```

heredoc 안의 내용은 앞에 공백이 있으면 안 되니까 왼쪽 끝에 붙여 썼다. 셸만 생각하면 맞다. 문제는 이게 YAML 안이라는 거다.

`run: |` 블록은 들여쓰기가 줄어들면 끝난다. 게다가 왼쪽 끝의 `---`는 YAML에서 "여기부터 새 문서"라는 뜻이다. 글머리를 쓰려던 `---`가 워크플로 파일을 둘로 잘라 버렸다.

직접 읽어 보면 바로 보인다.

```sh
ruby -ryaml -e '
  d = YAML.load(File.read(".github/workflows/weekly-log.yml"))
  p d["jobs"]["generate"]["steps"].map { |s| s["name"] || s["uses"] }
'
# ["actions/checkout@v4", "Generate weekly log"]
```

`Commit and push`가 없다. 커밋을 안 하니 글이 올라올 리가 없다.

## 그런데 왜 성공일까

첫 번째 문서만 보면 스크립트는 `<<EOF`에서 끝난다. 닫는 `EOF`가 없는데도 bash는 경고만 하고 넘어간다.

```
warning: here-document at line 2 delimited by end-of-file (wanted `EOF')
```

종료 코드는 0이고 빈 파일이 하나 생긴다. 당시 로그는 이미 지워져서 확인하지 못했지만, GitHub도 첫 문서만 읽었다면 초록불인 게 설명된다.

들여쓰기를 맞춰 쓰면 해결된다. YAML이 블록의 공통 들여쓰기를 떼어 주므로 셸이 받을 때는 왼쪽 끝에 붙어 있다.

```yaml
          cat > "_posts/${FILENAME}" <<EOF
          ---
          layout: post
          ---

          ${CONTENT}
          EOF
```

## 사라진 코드

블로그를 손보다가 비슷한 걸 하나 더 찾았다. 1월에 쓴 [GitHub Actions Matrix Strategy 글](/2026/01/27/github-actions-matrix-strategy-삽질기/)의 예제가 이렇게 나오고 있었다.

```yaml
matrix: $
```

{% raw %}
원래는 `${{ steps.set-matrix.outputs.matrix }}`다. Jekyll이 쓰는 Liquid도 `{{ }}`를 쓰기 때문에, 자기 변수인 줄 알고 바꿔 버린 거다. 그런 변수는 없으니 빈칸이 됐다.
{% endraw %}

해당 부분을 `raw` 태그로 감싸면 그대로 나온다. 같은 문제가 있던 글이 세 개 더 있었다. 하나는 2016년 글이라 10년 동안 그 상태였던 셈이다.
