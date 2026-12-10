---
title: "[Hugo] 글 한 편이 4MB였다 - Toha 테마 대표 이미지 리사이즈 버그와 블로그 다듬기"
date: 2026-12-10T16:00:00+09:00
description: Hugo(Toha 기반 테마) 블로그를 점검하다 글 화면 4MB 중 3.9MB가 대표 이미지 한 장인 것을 발견했다. 리사이즈 결과를 버리는 템플릿 버그, 셸 변수를 수식으로 읽는 KaTeX 설정, 빠진 한국어 번역 문구를 고치고 첫 화면을 다시 구성한 기록
menu:
  sidebar:
    name: "[Hugo] 블로그 다듬기"
    identifier: hugo-toha-blog-diet
    parent: blog-migration
    weight: 40
tags:
- Hugo
- Hugo-Toha Theme
- Performance
- WebP
- KaTeX
---

## 계기

애드센스 심사를 기다리는 동안 블로그를 독자 입장에서 다시 열어 봤습니다. 첫인상은 "느리고 어수선하다"였습니다.
감으로 고치기 전에 먼저 숫자를 쟀습니다. PC(1440px)와 모바일(390px)로 첫 화면, 글 목록, 글 화면을 열고 브라우저 Performance API로 전송량을, 콘솔로 오류를 봤습니다.

```js
// 개발자 도구 콘솔에서 실행: 가장 큰 리소스 8개
performance.getEntriesByType('resource')
  .map(r => ({ url: r.name, kb: Math.round(r.transferSize / 1024) }))
  .sort((a, b) => b.kb - a.kb)
  .slice(0, 8)
```

결과는 이랬습니다.

| 항목 | 측정값 |
|---|---|
| 글 화면 전체 전송량 | 약 4.0MB |
| 그중 대표 이미지 한 장 | 3.9MB (원본 JPEG) |
| 작성자 아바타(GIF) | 1.86MB |
| 콘솔 오류 | KaTeX 파싱 오류 2건, 댓글 위젯 오류 |

글 한 편을 보는 데 사진 한 장이 거의 전부였습니다. 글 목록은 카드마다 이런 사진을 불러오니 모바일에서는 더 심했습니다.

## 1. 리사이즈했는데 원본이 나간다

Toha 계열 테마는 글에 대표 이미지(hero)가 없으면 `images/rand_images/` 에서 하나를 골라 씁니다. 테마의 `layouts/partials/helpers/get-hero.html` 끝부분은 이렇게 생겼습니다.

```go-html-template
{{ $heroImage := .Scratch.Get "heroScratch" }}

{{/* resize hero image. don't resize if the image is an svg */}}
{{ if and $heroImage (ne $heroImage.MediaType.SubType "svg") }}
  {{ $heroImage := $heroImage.Resize "148x" }}
{{ end }}

{{ return $heroImage.RelPermalink }}
```

리사이즈하는 코드가 분명히 있는데 원본이 나갑니다. 원인은 `if` 블록 안의 `:=` 입니다.

- Go 템플릿에서 `:=` 는 **새 변수를 선언**합니다. `if` 블록 안에서 선언한 `$heroImage` 는 블록이 끝나면 사라집니다.
- 그래서 블록 밖의 `return` 은 리사이즈 전 원본을 돌려줍니다.
- 기존 변수를 바꾸려면 `=` 를 써야 합니다.

```go-html-template
{{ if ... }}
  {{ $heroImage = $heroImage.Resize "148x" }}  {{/* := 가 아니라 = */}}
{{ end }}
```

한 글자 차이지만, 이 버그 때문에 0.9~4.9MB짜리 사진 18장이 그대로 배포되고 있었습니다.

### 고친 방법

테마를 직접 고치지 않고, 블로그 저장소에 같은 경로(`layouts/partials/helpers/get-hero.html`)의 파일을 만들어 덮어썼습니다. Hugo는 사이트의 `layouts/` 를 테마보다 먼저 봅니다.
고치는 김에 두 가지를 더 바꿨습니다.

1. **WebP로, 넉넉한 크기로**: 글 상단 배경으로도 쓰이니 148px은 너무 작습니다. 가로 1200px WebP(품질 75)로 줄였습니다.
2. **글마다 같은 사진**: 원래는 `math.Rand` 로 골라서 빌드할 때마다 사진이 바뀌었습니다. 글 주소의 해시로 고르게 해서 한 글에는 늘 같은 사진이 붙습니다.

```go-html-template
{{/* 기본 이미지: assets/images/rand_images 중 글 주소 해시로 하나 */}}
{{ if not $heroImage }}
  {{ $candidates := resources.Match "images/rand_images/*" }}
  {{ with $candidates }}
    {{ $idx := mod (hash.FNV32a $.RelPermalink) (len .) }}
    {{ $heroImage = index . $idx }}
  {{ end }}
{{ end }}

{{/* svg·gif 는 그대로, 나머지는 1200px webp 로 줄인다 */}}
{{ $url := "" }}
{{ with $heroImage }}
  {{ if in (slice "svg" "svg+xml" "gif") .MediaType.SubType }}
    {{ $url = .RelPermalink }}
  {{ else }}
    {{ $url = (.Resize "1200x webp q75").RelPermalink }}
  {{ end }}
{{ end }}

{{ return $url }}
```

글 카드의 `<img>` 에는 `loading="lazy"` 를 넣어 화면 밖 카드 사진은 스크롤할 때 받게 했고, `alt` 도 "Hero Image" 대신 글 제목으로 바꿨습니다.

원래 무작위 선택은 `readDir "static/images/rand_images"` 로 파일 목록만 읽고 실제 이미지는 `assets/` 에서 가져왔습니다. 그래서 같은 사진 43MB가 `static/` 에 한 벌 더 들어 있었는데, 이제 `resources.Match` 로 `assets/` 만 보므로 중복 폴더는 지웠습니다.

### 결과

| 항목 | 전 | 후 |
|---|---|---|
| 대표 이미지 | 3,209KB (원본 JPEG) | 29KB (1200px WebP) |
| 작성자 아바타 | 1,860KB (GIF) | 235KB (움직이는 WebP) |
| 빌드 결과물 폴더 | 82MB | 39MB |

## 2. 셸 변수를 수식으로 읽는 KaTeX

글 목록 콘솔에 이런 오류가 찍혔습니다.

```text
KaTeX auto-render: Failed to parse `GO_MOD_FILE" ]; then echo "❌ go.mod 파일을 찾을 수 없습니다!" ...
```

수식 렌더링 설정에 인라인 구분자로 `$ ... $` 가 켜져 있었습니다. 글 카드 요약에 셸 스크립트(`"$GO_MOD_FILE"`)가 들어가자, `$` 사이의 글자를 수식으로 해석하려다 실패한 것입니다. 실패하면 오류만 남지만, 해석에 성공하면 본문이 수식 글꼴로 바뀌어 버립니다.

기술 블로그에는 `$` 가 들어간 셸 코드가 많고 인라인 수식은 거의 쓰지 않으므로, 한 글자 `$` 구분자를 뺐습니다. 인라인 수식이 필요하면 `\( ... \)` 를 씁니다.

```yaml
katex:
  delimiters:
    - left: $$
      right: $$
      display: true
    # 한 글자 $ 구분자는 뺐다
    - left: \\(
      right: \\)
      display: false
```

바꾸기 전에 `content/` 에서 인라인 `$수식$` 을 쓰는 글이 없는지 먼저 확인했습니다. 변경 후 같은 페이지의 KaTeX 오류는 0건입니다.

## 3. "3" 과 빈 버튼 - 빠진 번역 문구

글 카드 아래에 `2026년 12월 6일 | 3` 처럼 숫자만 나오고, 오른쪽 아래 버튼은 글자 없이 빈 테두리만 보였습니다.
테마의 `i18n/ko.toml` 에 `minute`(분)과 `read`(읽기) 항목이 없어서 빈 문자열이 들어간 것입니다. 상단 메뉴도 `Home About Recent Posts | 게시글 Tags` 처럼 영어와 한국어가 섞여 있었습니다.

블로그 저장소에 `i18n/ko.toml` 을 만들면 테마의 같은 키를 덮어씁니다. 없는 것과 어색한 것만 넣었습니다.

```toml
[home]
other = "홈"

[posts]
other = "글"

[read]
other = "읽기"

[minute]
one = "분"
other = "분"
```

푸터에 영어로 나오던 테마 MIT 라이선스 고지는 `params.footer.disclaimer.enable: false` 로 껐습니다.
저작권 문구는 `data/ko/site.yaml` 의 `copyright` 를 바꿔도 화면에 나오지 않았는데, 테마 푸터가 credentials 영역이 켜져 있을 때만 저작권 줄을 그리기 때문이었습니다. 푸터 템플릿을 덮어써 저작권 한 줄을 따로 그리게 했습니다.

## 4. 첫 화면과 글 하단

숫자로 잴 수 있는 문제를 고친 뒤 구성을 손봤습니다.

- **첫 화면**: 화면 한 장을 다 차지하던 배경을 절반 높이로 줄이고, 제목을 블로그 이름으로 바꿨습니다. 영어 소개 문단과 "Leadership / Team Work / Hard Working" 원형 그래프는 한국어 두 문장으로 바꿨습니다.
- **웹앱 카드**: 직접 만들어 쓰는 웹앱 세 개(폰 교체 손익계산기, 아기 육아 리포트, 우리집 약장)를 첫 화면 카드로 올렸습니다. 섹션 데이터(`data/ko/sections/apps.yaml`)와 섹션 템플릿을 새로 만드는 방식이라 테마 수정은 없습니다.
- **최근 글**: 3개에서 6개로 늘렸습니다. 섹션 데이터의 `numShow: 6` 한 줄이면 됩니다.
- **글 하단**: 공유 버튼 아래에 관련 글 3개와 웹앱 안내 상자를 넣었습니다. 관련 글은 Hugo의 `.Site.RegularPages.Related` 로 태그가 겹치는 글을 고르고, 모자라면 같은 섹션 최근 글로 채웁니다.

## 정리

- 테마가 리사이즈를 "하는 것처럼 보이는" 코드는 실제 결과물로 확인해야 합니다. 빌드 결과물 폴더 크기나 브라우저 전송량을 한 번만 재도 바로 드러납니다.
- Go 템플릿의 `:=` 와 `=` 는 블록 범위에서 다르게 동작합니다. `if`·`range`·`with` 안에서 바깥 변수를 바꿀 때는 `=` 를 씁니다.
- 테마를 포크해서 고치기보다 사이트 저장소의 같은 경로에 파일을 두고 덮어쓰면, 테마를 올려도 고친 내용이 남습니다.
- 수식 플러그인의 `$` 구분자는 코드가 많은 블로그와 잘 맞지 않습니다.
