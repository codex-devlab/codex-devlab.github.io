---
title: "[Hugo] GitHub Actions 배포가 석 달 동안 조용히 깨져 있었다 - _internal/opengraph.html 오류와 Hugo 버전 고정"
date: 2026-12-06T20:00:00+09:00
description: hugo-version을 latest로 둔 GitHub Actions 배포가 Hugo 0.166/0.171에서 "no such template _internal/opengraph.html" 오류로 실패하고 있었던 것을 찾아내고, 버전을 0.145.0으로 고정해 복구한 기록
menu:
  sidebar:
    name: "[Hugo] Actions 배포 실패와 버전 고정"
    identifier: hugo-actions-internal-opengraph-template-error
    parent: sub-devops
    weight: 30
tags:
- Hugo
- GitHub Actions
- GitHub Pages
- CI/CD
- Troubleshooting
---

## 시작: 글을 올렸는데 사이트가 그대로다

이 블로그는 `main` 브랜치에 푸시하면 GitHub Actions가 Hugo로 빌드해서 `gh-pages` 브랜치에 배포하는 구조입니다. 그런데 글을 머지해도 사이트가 바뀌지 않았습니다.

Actions 실행 기록을 보니 배포 워크플로우가 **연속으로 실패**하고 있었습니다.

```bash
gh run list -R codex-devlab/codex-devlab.github.io -L 5
```

```
completed  failure  Merge pull request #2 ...  Deploy to Github Pages  main  push  2026-12-05
completed  failure  Merge pull request #1 ...  Deploy to Github Pages  main  push  2026-09-28
```

9월 28일 글을 올렸을 때부터 이미 실패하고 있었습니다. GitHub Pages는 마지막으로 성공한 `gh-pages` 내용을 계속 보여 주기 때문에, 사이트는 멀쩡해 보이고 **새 글만 반영되지 않는** 상태가 석 달 가까이 이어졌습니다.

## 원인 찾기: 실패한 단계의 로그만 보기

`--log-failed` 옵션을 쓰면 실패한 단계의 로그만 볼 수 있습니다.

```bash
gh run view <run-id> -R codex-devlab/codex-devlab.github.io --log-failed | grep -E 'hugo v0|ERROR'
```

12월 실행 결과:

```
hugo v0.171.0 ... linux/amd64
ERROR html/template:list.html:13:16: no such template "_internal/opengraph.html"
```

9월 실행 결과:

```
hugo v0.166.0 ... linux/amd64
ERROR html/template:single.html:13:16: no such template "_internal/opengraph.html"
```

두 번 모두 같은 오류입니다. 실패한 단계는 `hugo mod tidy`를 실행하는 **Update Hugo Modules** 단계였습니다. 실행할 때마다 Hugo 버전이 다르다는 점이 눈에 띕니다.

## 원인: hugo-version: 'latest'

워크플로우의 Hugo 설치 단계가 이렇게 되어 있었습니다.

```yaml
- name: Setup Hugo
  uses: peaceiris/actions-hugo@v3
  with:
    hugo-version: 'latest'
    extended: true
```

`latest`라서 실행할 때마다 그 시점의 최신 Hugo가 설치됩니다. 이 블로그가 쓰는 테마(Toha 기반 커스텀 테마 v4.7.4)의 `baseof.html`은 Hugo 내장 템플릿을 이렇게 부릅니다.

```go-html-template
{{ template "_internal/opengraph.html" . }}
{{ template "_internal/twitter_cards.html" . }}
```

Hugo는 0.146.0에서 템플릿 시스템을 새로 바꿨고, 최신 버전에서는 이 `_internal/...` 이름으로 내장 템플릿을 찾지 못해 빌드가 멈춥니다. 테마를 만들 당시에는 문제가 없었는데, 워크플로우가 최신 Hugo를 자동으로 받아 오면서 어느 순간 깨진 것입니다.

## 해결: Hugo 버전 고정

가장 빠른 복구는 테마가 동작하는 버전으로 Hugo를 고정하는 것입니다. 로컬에서 같은 조건으로 빌드해 보니 **0.145.0에서는 정상**이었습니다.

```yaml
- name: Setup Hugo
  uses: peaceiris/actions-hugo@v3
  with:
    hugo-version: '0.145.0'  # 0.146+ 에서 _internal/opengraph.html 오류
    extended: true
```

이 한 줄을 바꿔 머지하자 배포 워크플로우가 성공했고, 석 달 동안 반영되지 않던 글이 사이트에 올라왔습니다.

### 로컬에서 CI와 같은 버전으로 확인하기

로컬 Hugo 버전이 CI와 다르면 "내 컴퓨터에선 되는데"가 반복됩니다. 릴리즈 바이너리를 받아 같은 버전으로 빌드해 보는 게 확실합니다.

```bash
curl -sSL -o hugo.tgz \
  https://github.com/gohugoio/hugo/releases/download/v0.145.0/hugo_extended_0.145.0_darwin-universal.tar.gz
tar xzf hugo.tgz hugo
./hugo version
./hugo --minify -d /tmp/public
```

테마를 Hugo 모듈로 가져오는데 로컬 Go 버전이 낮아 `go.mod`를 못 읽는다면, 테마 저장소를 받아 두고 모듈 경로를 로컬 폴더로 바꿔 끼울 수 있습니다.

```bash
export HUGO_MODULE_REPLACEMENTS="github.com/codex-devlab/customs_theme/v4 -> /path/to/customs_theme"
./hugo --minify
```

## 정리

- CI에서 도구 버전을 `latest`로 두면, 내가 아무것도 바꾸지 않아도 어느 날 빌드가 깨질 수 있습니다. **버전은 고정**하고, 올릴 때는 일부러 올립니다.
- 정적 사이트는 배포가 실패해도 이전 버전이 계속 서비스되기 때문에 실패를 알아차리기 어렵습니다. 글을 올린 뒤 **Actions 결과까지 확인**하는 습관이 필요합니다. GitHub 알림 설정에서 워크플로우 실패 메일을 켜 두는 것도 방법입니다.
- 버전 고정은 임시 처방입니다. 근본적으로는 테마의 `{{ template "_internal/opengraph.html" . }}`를 새 방식(`{{ partial "opengraph.html" . }}`)으로 바꿔야 최신 Hugo로 올릴 수 있습니다. 이 작업은 테마 저장소에서 따로 진행할 예정입니다.
