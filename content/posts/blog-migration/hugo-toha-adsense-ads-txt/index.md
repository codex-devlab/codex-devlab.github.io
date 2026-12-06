---
title: "[Hugo] Toha 테마 블로그에 애드센스와 ads.txt 붙이기 - 첫 화면 누락과 static 마운트 함정"
date: 2026-12-06T20:20:00+09:00
description: Hugo(Toha 기반 테마) 블로그에 Google AdSense 코드를 모든 페이지에 넣고 ads.txt와 개인정보처리방침을 추가하면서 만난 두 가지 함정(첫 화면 템플릿 누락, 모듈 마운트 때문에 사라진 static 파일)과 해결 방법
menu:
  sidebar:
    name: "[Hugo] 애드센스·ads.txt 붙이기"
    identifier: hugo-toha-adsense-ads-txt
    parent: blog-migration
    weight: 30
tags:
- Hugo
- Hugo-Toha Theme
- AdSense
- GitHub Pages
- SEO
---

## 할 일

블로그에 Google AdSense를 신청하면서 사이트에 세 가지를 준비해야 했습니다.

1. 모든 페이지 `<head>`에 애드센스 코드 넣기
2. 사이트 루트에 `ads.txt` 올리기
3. 광고 쿠키를 안내하는 개인정보처리방침 페이지 만들기

애드센스가 주는 코드는 이렇게 생겼습니다.

```html
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX"
     crossorigin="anonymous"></script>
```

간단해 보였는데 함정이 두 개 있었습니다.

## 함정 1: SEO 템플릿에 넣었더니 첫 화면에만 없다

이 테마의 `baseof.html`에는 사이트에서 원하는 파셜을 `<head>`에 끼워 넣는 자리가 있습니다.

```go-html-template
{{ with site.Params.seoTemplate }}
  {{ if templates.Exists (printf "partials/%s" .) }}
    {{ partial . $ }}
  {{ end }}
{{ end }}
```

`hugo.yaml`에 `seoTemplate: "custom-seo.html"`을 지정해 두었으니 여기에 넣으면 될 것 같았습니다. 그런데 실제 사이트를 확인해 보니 **첫 화면에는 이 파셜이 들어가지 않았습니다.**

```bash
curl -s https://codex-devlab.github.io/ | grep -c 'rel="canonical"'        # 0
curl -s https://codex-devlab.github.io/posts/ | grep -c 'rel="canonical"'  # 1
```

이유는 첫 화면이 `baseof.html`이 아니라 테마의 `layouts/index.html`로 따로 그려지기 때문입니다. `index.html`의 `<head>`는 이렇게 생겼습니다.

```go-html-template
{{- partial "header.html" . -}}
{{- partial "opengraph.html" . -}}
{{- partial "analytics.html" . -}}
```

`seoTemplate`은 없지만 `analytics.html`은 첫 화면과 `baseof.html` **양쪽에 다 들어갑니다.** 애드센스는 사이트 루트를 확인하기 때문에 첫 화면에 코드가 빠지면 안 됩니다.

### 해결: analytics.html 덮어쓰기

Hugo는 사이트의 `layouts/`에 테마와 같은 경로의 파일이 있으면 사이트 쪽을 씁니다. 테마의 `layouts/partials/analytics.html`을 그대로 복사해 사이트 `layouts/partials/analytics.html`에 두고, 끝에 애드센스 코드를 붙였습니다.

```go-html-template
<!-- (테마 원본 analytics.html 내용 그대로) -->

<!-- Google AdSense -->
{{ with site.Params.adsense.client }}
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client={{ . }}"
     crossorigin="anonymous"></script>
{{ end }}
```

게시자 ID는 템플릿에 직접 쓰지 않고 설정으로 뺐습니다.

```yaml
params:
  adsense:
    client: "ca-pub-XXXXXXXXXXXXXXXX"
```

테마 파일을 복사해 덮어쓰는 방식이라, 나중에 테마의 `analytics.html`이 바뀌면 사이트 쪽 복사본도 맞춰 줘야 한다는 점은 기억해 둡니다.

## 함정 2: static/ads.txt가 빌드 결과에 없다

`ads.txt`는 정적 파일이니 `static/ads.txt`에 두면 끝이라고 생각했습니다.

```text
google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0
```

그런데 빌드 결과(`public/`)에 `ads.txt`가 없었습니다. 원인은 `hugo.yaml`의 모듈 마운트였습니다.

```yaml
module:
  imports:
  - path: github.com/codex-devlab/customs_theme/v4
  mounts:
  - source: static/files
    target: static/files
  - source: ./node_modules/flag-icons/flags
    target: static/flags
  # ...
```

Hugo는 `mounts`를 직접 정의하면 **기본 마운트(`static` → `static`)를 더 이상 자동으로 넣지 않습니다.** 그래서 `static/files` 아래만 결과물에 들어가고, `static/` 바로 아래 둔 파일은 빠졌습니다.

### 해결: 마운트 추가

```yaml
  mounts:
  - source: static/files
    target: static/files
  - source: static/ads.txt
    target: static/ads.txt
```

다시 빌드하니 `public/ads.txt`가 생겼습니다. `static/`에 새 파일을 둘 때마다 마운트가 필요하다는 점이 불편하다면 `source: static`, `target: static`으로 통째로 마운트하는 방법도 있습니다.

## 개인정보처리방침 페이지

애드센스는 광고 쿠키 사용을 방문자에게 알리도록 요구합니다. `content/privacy.md`를 만들고 머리말에 `url`을 지정해 `/privacy/` 주소로 나오게 했습니다.

```yaml
---
title: "개인정보처리방침"
url: /privacy/
---
```

본문에는 직접 수집하는 정보가 없다는 점, Google Analytics와 AdSense가 쿠키를 쓴다는 점, [Google 광고 설정](https://adssettings.google.com)에서 맞춤 광고를 끌 수 있다는 점, 문의 메일을 적었습니다.

## 배포 후 확인

```bash
B=https://codex-devlab.github.io
curl -s $B/ads.txt
curl -s -o /dev/null -w '%{http_code}\n' $B/privacy/
for p in / /posts/ /privacy/; do
  printf '%s %s\n' "$p" "$(curl -s $B$p | grep -c 'adsbygoogle.js?client=ca-pub-')"
done
```

`ads.txt`가 나오고, `/privacy/`가 200, 각 페이지에 애드센스 스크립트가 한 번씩 들어간 것을 확인한 뒤 애드센스에서 사이트 검토를 요청했습니다.

## 정리

- 테마가 페이지 종류마다 `<head>`를 따로 그리는지 확인해야 합니다. **첫 화면과 글 페이지 둘 다** 실제 HTML을 열어 보는 게 가장 확실합니다.
- `module.mounts`를 정의했다면 `static/`에 둔 파일이 결과물에 들어가는지 꼭 확인합니다.
