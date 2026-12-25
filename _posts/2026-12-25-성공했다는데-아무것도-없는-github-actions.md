---
layout: post
title: "성공했다는데 아무것도 없는 GitHub Actions"
date: 2026-12-25 17:00:00 +0900
categories:
  - Development
---

이 블로그에는 한 주 동안의 GitHub 활동을 모아 글로 올려 주는 워크플로가 있다. 1월에 만들었는데 지금까지 올라온 글이 하나도 없다. 그런데 남아 있는 실행 기록 네 개는 모두 성공으로 되어 있다.

> 그럼 글은 어디 갔지?

## YAML이 중간에 끊겨 있었다

워크플로에서 글을 만드는 부분만 간단히 옮기면 이렇다.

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

글 파일에 불필요한 공백이 들어가지 않도록 heredoc의 내용을 들여쓰지 않고 작성했다. 셸 스크립트라면 문제가 없지만, 이건 YAML 안에 들어 있다.

`run: |` 블록은 들여쓰기가 줄어드는 곳에서 끝난다. 게다가 줄 맨 앞에 있는 `---`는 YAML에서 새 문서의 시작을 뜻한다. 글의 머리말로 쓰려던 `---` 때문에 워크플로 파일이 여러 문서로 나뉘어 버렸다.

어디까지 남아 있나 YAML 파서로 읽어 봤다.

```sh
ruby -ryaml -e '
  d = YAML.load(File.read(".github/workflows/weekly-log.yml"))
  p d["jobs"]["generate"]["steps"].map { |s| s["name"] || s["uses"] }
'
# ["actions/checkout@v4", "Generate weekly log"]
```

마지막에 있어야 할 `Commit and push`가 없다. 커밋을 안 하는데 글이 올라올 리가 없다.

## 그런데 왜 성공일까

첫 번째 문서만 읽으면 스크립트는 `<<EOF`가 있는 줄에서 끝난다. heredoc을 닫는 `EOF`가 없으니 에러가 날 것 같은데, bash는 경고만 하고 넘어간다.

```
warning: here-document at line 2 delimited by end-of-file (wanted `EOF')
```

종료 코드는 0이고 빈 파일만 하나 만들어진다. 당시 로그는 이미 지워져서 확인할 수 없었지만, GitHub도 첫 번째 문서만 읽었다면 성공으로 나온 게 이해된다.

heredoc의 내용도 `run` 블록에 맞춰 들여쓰면 해결된다. YAML 파서가 블록의 공통 들여쓰기를 제거하기 때문에 셸에 전달될 때는 앞에 공백이 남지 않는다.

```yaml
          cat > "_posts/${FILENAME}" <<EOF
          ---
          layout: post
          ---

          ${CONTENT}
          EOF
```

## 예제 코드가 사라진 글

블로그를 정리하다가 비슷한 문제를 하나 더 찾았다. 1월에 쓴 [GitHub Actions Matrix Strategy 글](/2026/01/27/github-actions-matrix-strategy-삽질기/)의 예제가 이렇게 나오고 있었다.

```yaml
matrix: $
```

{% raw %}
원래는 `${{ steps.set-matrix.outputs.matrix }}`다. Jekyll의 템플릿 엔진인 Liquid도 `{{ }}` 문법을 쓰기 때문에, 이걸 자기 변수인 줄 알고 처리하면서 내용이 사라졌다.
{% endraw %}

코드를 `raw` 태그로 감싸면 원래대로 나온다. 찾아보니 같은 문제가 있는 글이 세 개 더 있었고, 그중 하나는 2016년에 쓴 글이다. 10년 동안 이렇게 나오고 있었는데 몰랐다.
