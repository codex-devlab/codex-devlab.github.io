---
title: "[Hugo] 댓글을 Disqus 에서 giscus 로 - Toha 테마 템플릿의 .Site nil 함정과 다크모드 연동"
date: 2026-12-11T09:30:00+09:00
description: Toha 계열 Hugo 테마 블로그의 댓글을 Disqus 에서 GitHub Discussions 기반 giscus 로 바꾼 기록. Discussions 켜기와 ID 조회, 테마 giscus 템플릿의 언어 값이 비는 문제, 사이트 다크모드 토글과 giscus 테마 맞추기
menu:
  sidebar:
    name: "[Hugo] 댓글 giscus 로 교체"
    identifier: hugo-toha-giscus
    parent: blog-migration
    weight: 50
tags:
- Hugo
- Hugo-Toha Theme
- giscus
- GitHub Discussions
---

## 왜 바꿨나

블로그를 점검하다 보니 글 화면 콘솔 오류의 대부분이 Disqus 에서 나오고 있었습니다.

```text
Permissions policy violation: unload is not allowed in this document.
Access to XMLHttpRequest at 'https://links.services.disqus.com/api/ping' ... blocked by CORS policy
NotSupportedError: Failed to execute 'browsingTopics' on 'Document': document.browsingTopics() is deprecated and has been removed.
```

댓글 기능 자체는 돌아갔지만, 광고·추적 스크립트가 함께 들어오고 페이지도 무거워집니다. 기술 블로그 독자는 대부분 GitHub 계정이 있으니, 댓글을 GitHub Discussions 에 저장하는 **giscus** 로 바꿨습니다.

| | Disqus | giscus |
|---|---|---|
| 저장 위치 | Disqus 서버 | 블로그 레포의 GitHub Discussions |
| 비용·광고 | 무료 요금제에 광고·추적 | 무료, 광고·추적 없음 |
| 로그인 | Disqus·소셜 계정 | GitHub 계정 |
| 답글 | 지원 | 지원 (Utterances 는 Issues 기반이라 답글 없음) |

## 준비: Discussions 켜고 ID 얻기

giscus 는 레포 ID 와 Discussions 카테고리 ID 가 필요합니다. [giscus.app](https://giscus.app) 설정 화면에서 받을 수도 있지만, `gh` 로 바로 할 수 있습니다.

```bash
# Discussions 켜기
gh repo edit <owner>/<repo> --enable-discussions

# 레포 ID 와 카테고리 ID
gh api graphql -f query='
query {
  repository(owner: "<owner>", name: "<repo>") {
    id
    discussionCategories(first: 20) { nodes { id name } }
  }
}'
```

카테고리는 **Announcements** 를 골랐습니다. 이 카테고리는 관리자와 giscus 앱만 새 글을 만들 수 있어서, 방문자가 Discussions 에 아무 글이나 올리지 못합니다. giscus 문서에서도 권장하는 설정입니다.

그다음 [giscus 앱](https://github.com/apps/giscus)을 설치하면서 "Only select repositories" 로 블로그 레포 하나만 허용합니다. 앱 권한은 메타데이터 읽기와 Discussions 읽기·쓰기뿐입니다.

설치가 됐는지는 giscus 공개 API 로 확인할 수 있습니다.

```bash
curl -s "https://giscus.app/api/discussions/categories?repo=<owner>/<repo>"
# 설치 전: {"error":"giscus is not installed on this repository"}
# 설치 후: {"repositoryId":"R_...","categories":[...]}
```

## 설정

Toha 테마는 `params.features.comment.services` 아래에 서비스 하나를 적으면 됩니다.

```yaml
params:
  features:
    comment:
      enable: true
      services:
        giscus:
          repo: <owner>/<repo>
          repoID: R_xxxxxxxx
          category: Announcements
          categoryID: DIC_xxxxxxxx
          theme: preferred_color_scheme
          map: pathname
          reaction: "1"
          metadata: "0"
          inputPosition: top
```

`map: pathname` 은 글 주소의 경로로 Discussions 글을 찾습니다. 글 제목을 바꿔도 댓글이 이어지도록 제목(`title`) 대신 경로를 썼습니다.

## 함정: 테마 템플릿에서 언어 값이 비어 있다

테마의 `layouts/partials/comments/giscus.html` 은 이렇게 생겼습니다.

```go-html-template
{{ with .giscus }}
  ...
  <script src="https://giscus.app/client.js"
          data-repo="{{ $repo }}"
          ...
          data-lang="{{ .Site.Language.Lang }}"
          async>
  </script>
{{ end }}
```

`with .giscus` 안에서 `.` 은 **페이지가 아니라 giscus 설정 map** 입니다. 이 map 에는 `Site` 키가 없으니 `.Site.Language.Lang` 은 빈 값이 됩니다. 이 테마는 댓글 partial 에 페이지 대신 `site.Params.features.comment.services` 를 넘기기 때문에, 블록 밖에서도 `.Site` 는 없습니다.

Hugo 전역 함수 `site` 를 쓰면 어디서든 사이트에 접근할 수 있습니다. 블로그 레포에 같은 경로의 파일을 만들어 덮어썼습니다.

```go-html-template
data-lang="{{ site.Language.Lang }}"
```

## 다크모드 토글과 맞추기

`theme: preferred_color_scheme` 은 **운영체제** 설정을 따릅니다. 그런데 이 블로그에는 사이트 자체 다크모드 버튼이 있고, 누르면 `<html data-theme="dark">` 가 바뀝니다. 운영체제는 라이트인데 사이트만 다크로 바꾸면 댓글 창만 하얗게 남습니다.

giscus 는 iframe 에 `postMessage` 로 설정을 바꿀 수 있습니다. `data-theme` 속성 변화를 지켜보다가 테마를 보내면 됩니다.

```html
<script>
  (function () {
    function sync() {
      var f = document.querySelector('iframe.giscus-frame');
      if (!f) return;
      var t = document.documentElement.getAttribute('data-theme') === 'dark' ? 'dark' : 'light';
      f.contentWindow.postMessage({ giscus: { setConfig: { theme: t } } }, 'https://giscus.app');
    }
    // 토글을 누를 때
    new MutationObserver(sync).observe(document.documentElement, { attributes: true, attributeFilter: ['data-theme'] });
    // giscus iframe 이 처음 준비됐을 때
    window.addEventListener('message', function (e) {
      if (e.origin === 'https://giscus.app') sync();
    });
  })();
</script>
```

스크립트 태그에는 `data-loading="lazy"` 도 넣어, 댓글 영역까지 스크롤해야 iframe 을 불러오게 했습니다.

## 배포 후 콘솔의 404 는 정상

바꾼 뒤 글을 열면 콘솔에 이런 404 가 두 번 찍힙니다.

```text
Failed to load resource: the server responded with a status of 404 ()
@ https://giscus.app/api/discussions?repo=...&term=posts%2F...&category=Announcements...
```

이 글에 연결된 Discussions 글이 아직 없다는 뜻입니다. 첫 댓글이 달릴 때 giscus 가 Discussions 글을 만들고, 그 뒤로는 사라집니다.

## 정리

- giscus 는 레포 ID·카테고리 ID 가 필요하다. `gh api graphql` 로 바로 얻을 수 있다.
- 카테고리는 Announcements, 앱 설치는 블로그 레포 하나로 좁힌다.
- `with` 블록 안의 `.` 은 바뀐다. 사이트 정보는 `.Site` 대신 전역 `site` 로 읽는다.
- 사이트 자체 다크모드가 있으면 `postMessage` 로 giscus 테마를 맞춘다.
- 기존 Disqus 댓글은 옮겨지지 않는다. 옮겨야 한다면 바꾸기 전에 Disqus 에서 내보내기를 해 두어야 한다.
