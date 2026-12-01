+++
title = "여기서 시작하세요"
date = 2026-11-30
description = "이 템플릿으로 만든 사이트에서 가장 먼저 바꿀 것들."

[taxonomies]
tags = ["안내"]
series = ["시작하기"]

[extra]
series_order = 1
+++

이 사이트는 템플릿으로 만들어졌습니다. 지금 상태로도 빌드되고 발행됩니다. 세 가지만 바꾸면 내
사이트가 됩니다.

## 1. 사이트 이름 정하기

`config.toml`을 열어 `[languages.ko]` 아래의 두 줄을 바꿉니다.

```toml
[languages.ko]
title = "노트"
description = "Markdown으로 쓴 노트."
```

같은 파일의 `nav`에서 헤더의 링크를, `author`에서 저자를 정합니다.

## 2. 소개 쓰기

`content/about.ko.md`를 고쳐 씁니다.

## 3. 예시 노트 바꾸기

노트는 `content/posts`에 있는 파일입니다. `start.ko.md`와 `first-note.ko.md`는 읽고 나서 지우고,
자신의 노트를 추가하세요.

> [!TIP]
> 글을 쓰는 동안 `zola serve`를 켜 두세요. `http://127.0.0.1:1111`에서 사이트를 볼 수 있고,
> 파일을 저장하면 바로 반영됩니다.

## 언어를 하나만 쓰려면

이 사이트는 영어가 기본이고 한국어가 `/ko/` 아래에 함께 있습니다.

- 영어만 쓰려면 `config.toml`의 `[languages.ko]` 블록과 `*.ko.md` 파일을 지웁니다.
- 한국어만 쓰려면 `default_language = "ko"`로 바꾸고, `[languages.ko]` 블록을 지운 다음, 한국어
  파일의 이름에서 `.ko`를 뺍니다(`start.ko.md` → `start.md`). 영어 파일은 지웁니다.

[다음 노트](@/posts/first-note.ko.md)에서 노트에 무엇을 쓰는지 봅니다.
