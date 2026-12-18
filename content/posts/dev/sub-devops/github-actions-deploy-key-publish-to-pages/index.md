---
title: "[GitHub Actions] 앱 레포의 릴리즈를 블로그(GitHub Pages)에 자동 배포하기 - deploy key 한 개로"
date: 2026-12-18T16:30:00+09:00
description: 앱마다 따로 둔 레포에서 만든 단일 HTML 웹앱을, 릴리즈할 때마다 공개 블로그 레포(GitHub Pages)의 하위 경로로 자동 복사·배포하는 구성. deploy key 발급, 시크릿 유무로 단계 건너뛰기, 동시 푸시 충돌 재시도까지 정리했다
menu:
  sidebar:
    name: "[Actions] 앱 릴리즈를 블로그에 자동 배포"
    identifier: github-actions-deploy-key-publish-to-pages
    parent: sub-devops
    weight: 40
tags:
- GitHub Actions
- GitHub Pages
- CI/CD
- Deploy Key
- Hugo
---

## 하고 싶었던 것

생활에 쓰려고 만든 작은 웹앱이 세 개 있습니다. 폰 교체 손익계산기, 아기 육아 리포트, 우리집 약장입니다. 셋 다 `index.html` 파일 하나로 동작하고, 각자 **따로 둔** 레포에 있습니다. 처음에는 앱 레포를 비공개로 시작했고, 지금은 공개로 바꿨습니다. 아래 구성은 두 경우 모두 같습니다.

이 앱들을 블로그 주소 아래에서 열리게 하고 싶었습니다.

```text
https://codex-devlab.github.io/phone-switch-calc/
https://codex-devlab.github.io/baby-care-report/
https://codex-devlab.github.io/home-medicine-box/
```

조건은 세 가지였습니다.

- 앱 레포와 블로그 레포는 분리한다. 블로그에는 완성된 `index.html` 만 나간다.
- 앱 레포에서 버전을 올리면 블로그까지 **사람 손 없이** 반영된다.
- 블로그 레포에 쓰기 권한을 주되, 범위는 블로그 레포 하나로 좁힌다.

## 구조

```text
앱 레포 (앱마다 하나)                    블로그 레포 (공개, Hugo)
VERSION 수정 → main 푸시
   └─ Release 워크플로우
        ├─ 태그·GitHub Release 생성
        └─ 블로그 레포 체크아웃 (deploy key)
             └─ static/apps/<앱>/index.html 복사 → 커밋 → 푸시 ──▶ 배포 워크플로우 → gh-pages
```

블로그는 Hugo 라서, `static/apps` 를 사이트 루트에 마운트해 두면 `static/apps/phone-switch-calc/index.html` 이 `/phone-switch-calc/` 로 나갑니다.

```yaml
# 블로그 hugo.yaml
module:
  mounts:
  - source: static/apps
    target: static
```

사용자 정의 `module.mounts` 를 쓰면 Hugo 의 기본 `static` 마운트가 사라지므로, 필요한 경로를 이렇게 하나씩 적어야 합니다.

## 왜 deploy key 인가

다른 레포에 푸시하려면 워크플로우에 그 레포 쓰기 권한이 있어야 합니다. 기본 `GITHUB_TOKEN` 은 **자기 레포에만** 권한이 있어서 블로그 레포에는 쓸 수 없습니다. 앱 레포가 공개든 비공개든 마찬가지입니다.

선택지는 셋이었습니다.

| 방법 | 범위 | 비고 |
|---|---|---|
| 개인 액세스 토큰(PAT) | 계정의 여러 레포 | 만료·회전 관리, 범위가 넓어지기 쉬움 |
| GitHub App | 설치한 레포 | 앱 생성·키 관리가 이 규모에선 과함 |
| **Deploy key** | **레포 하나** | SSH 키 한 쌍. 블로그 레포에 쓰기 키로 등록 |

레포 하나에만 쓰는 키라서, 키가 새더라도 피해 범위가 블로그 레포로 제한됩니다. 앱 세 개가 같은 키를 씁니다. 나중에 네 번째 앱(우리집 가전 매뉴얼)을 붙일 때는 키를 하나 더 만들어 따로 등록했습니다. 키 하나를 여러 레포에 나눠 넣으면 관리할 키가 적고, 앱마다 키를 두면 한 앱의 키만 골라 회수할 수 있습니다.

### 키 만들고 등록하기

```bash
# 1) 키 한 쌍 생성 (비밀번호 없이)
ssh-keygen -t ed25519 -N "" -C "apps-release" -f apps-release

# 2) 공개 키를 블로그 레포에 '쓰기' deploy key 로 등록
gh api -X POST repos/<owner>/<blog-repo>/keys \
  -f title=apps-release -F read_only=false -f key="$(cat apps-release.pub)"

# 3) 비밀 키를 각 앱 레포의 시크릿으로
for r in phone-switch-calc baby-care-report home-medicine-box; do
  gh secret set BLOG_DEPLOY_KEY -R <owner>/$r < apps-release
done

# 4) 로컬 키 파일 삭제
rm apps-release apps-release.pub
```

비밀 키는 시크릿에만 남기고 로컬 파일은 지웁니다.

## 워크플로우

앱 레포의 `.github/workflows/release.yml` 입니다. 트리거는 `VERSION` 파일이 바뀐 `main` 푸시, `v*` 태그, 수동 실행입니다.

```yaml
on:
  push:
    tags: ['v*']
    branches: [main]
    paths: ['VERSION']
  workflow_dispatch:

permissions:
  contents: write

concurrency:
  group: release-${{ github.repository }}
  cancel-in-progress: false
```

버전 결정, 태그 생성, GitHub Release 업로드 단계는 흔한 구성이라 생략하고, 블로그로 보내는 부분만 보겠습니다.

### 시크릿이 없으면 건너뛰기

처음에는 이렇게 썼습니다.

```yaml
- name: Checkout blog repo
  if: env.BLOG_DEPLOY_KEY != ''
  env:
    BLOG_DEPLOY_KEY: ${{ secrets.BLOG_DEPLOY_KEY }}
```

동작하지 않습니다. **단계의 `if` 는 그 단계의 `env` 가 설정되기 전에 평가**되기 때문입니다. 그리고 `if` 에서는 `secrets` 를 직접 쓸 수 없습니다.

그래서 시크릿 유무만 출력으로 내는 단계를 하나 둡니다.

```yaml
- name: Check blog deploy key
  id: blogkey
  env:
    BLOG_DEPLOY_KEY: ${{ secrets.BLOG_DEPLOY_KEY }}
  run: |
    if [ -n "$BLOG_DEPLOY_KEY" ]; then echo "has=true" >> "$GITHUB_OUTPUT"; else echo "has=false" >> "$GITHUB_OUTPUT"; fi
```

뒤 단계는 `steps.blogkey.outputs.has == 'true'` 로 조건을 겁니다. 키가 없는 포크나 새 레포에서도 릴리즈 자체는 성공하고, 블로그 배포만 경고와 함께 건너뜁니다.

### 블로그 레포 체크아웃과 푸시

```yaml
- name: Checkout blog repo
  if: steps.blogkey.outputs.has == 'true'
  uses: actions/checkout@v4
  with:
    repository: <owner>/<blog-repo>
    ref: main
    path: _blog
    ssh-key: ${{ secrets.BLOG_DEPLOY_KEY }}

- name: Publish to blog
  if: steps.blogkey.outputs.has == 'true'
  run: |
    set -euo pipefail
    NAME="$(basename "$GITHUB_REPOSITORY")"
    TAG="${{ steps.ver.outputs.tag }}"
    mkdir -p "_blog/static/apps/$NAME"
    cp index.html "_blog/static/apps/$NAME/index.html"
    cd _blog
    git config user.name  "github-actions[bot]"
    git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
    git add "static/apps/$NAME/index.html"
    if git diff --cached --quiet; then
      echo "블로그의 $NAME 가 이미 최신입니다"; exit 0
    fi
    git commit -m "app: $NAME $TAG 배포"
    for i in 1 2 3; do
      if git push origin HEAD:main; then exit 0; fi
      git pull --rebase origin main
    done
    echo "::error::블로그 레포 푸시 실패"; exit 1
```

`actions/checkout` 에 `ssh-key` 를 주면 그 키로 클론하고, 이후 `git push` 도 같은 키로 나갑니다.

두 가지를 신경 썼습니다.

- **변경이 없으면 커밋하지 않기**: 같은 버전을 다시 돌려도 빈 커밋이 쌓이지 않습니다.
- **동시 푸시 재시도**: 앱 세 개를 한꺼번에 릴리즈하면 세 워크플로우가 거의 동시에 블로그 `main` 에 푸시합니다. 먼저 들어간 커밋 때문에 뒤의 푸시가 거절되므로, `pull --rebase` 후 최대 세 번 다시 시도합니다. 각 앱은 자기 폴더만 바꾸니 리베이스 충돌은 나지 않습니다.

## 실제로 돌려 보니

앱 세 개의 `VERSION` 을 1.0.1 로 올리는 PR 을 연달아 머지했습니다.

```text
06:33:31  app: phone-switch-calc v1.0.1 배포
06:33:56  app: baby-care-report v1.0.1 배포
06:34:22  app: home-medicine-box v1.0.1 배포
```

블로그 레포에 커밋 세 개가 25초 간격으로 들어왔고, 각 커밋이 블로그 배포 워크플로우를 띄워 세 번 모두 성공했습니다. 중간 배포 일부는 다음 배포에 밀려 취소됐지만, 마지막 배포에는 세 앱이 모두 들어 있었습니다.

## 정리

- 다른 레포에 쓰기가 필요하면 범위가 레포 하나로 제한되는 **deploy key** 가 이 규모에 가장 단순합니다.
- 단계 `if` 에서는 시크릿과 그 단계의 `env` 를 못 쓴다. 시크릿 유무는 **앞 단계의 출력**으로 넘깁니다.
- 여러 워크플로우가 같은 브랜치에 푸시하면 거절될 수 있습니다. 각자 다른 경로만 바꾸게 하고 `pull --rebase` 재시도를 둡니다.
- 블로그 쪽은 `static/apps` 를 사이트 루트에 마운트해 두기만 하면 됩니다. 사용자 정의 마운트를 쓰면 기본 `static` 마운트가 사라진다는 점만 기억하면 됩니다.
