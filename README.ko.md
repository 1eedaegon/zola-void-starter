# zola-void-starter

바로 글을 쓸 수 있게 준비된 사이트입니다. Zola와 [void](https://github.com/1eedaegon/zola-theme-void) 테마, 그리고 push할 때마다 GitHub Pages에 발행하는 워크플로가 들어 있습니다. 이 템플릿으로 저장소를 만들고 Pages를 켜면 예시 노트 두 편이 바로 올라갑니다. 검색, 코드 색, 어두운 화면과 밝은 화면, 두 번째 언어가 이미 설정되어 있습니다.

기본 언어는 영어이고 한국어가 함께 들어 있습니다. 이 문서는 [영어 README](https://github.com/1eedaegon/zola-void-starter/blob/main/README.md)와 같은 내용입니다.

[이 저장소가 발행한 사이트](https://1eedaegon.github.io/zola-void-starter/ko/) · [시작하기](https://github.com/1eedaegon/zola-void-starter/blob/main/README.ko.md#시작하기) · [글쓰기](https://github.com/1eedaegon/zola-void-starter/blob/main/README.ko.md#글쓰기) · [언어 정하기](https://github.com/1eedaegon/zola-void-starter/blob/main/README.ko.md#언어-정하기) · [English](https://github.com/1eedaegon/zola-void-starter/blob/main/README.md)

## 시작하기

1. 이 페이지 위쪽의 **Use this template**을 눌러 내 저장소를 만듭니다.
2. 만든 저장소의 **Settings → Pages**에서 **Source**를 **GitHub Actions**로 바꿉니다.
3. **Actions**에서 **Publish**를 고르고 **Run workflow**를 누릅니다. 그다음부터는 push할 때마다 자동으로 실행됩니다.

사이트 주소는 `https://<내 계정>.github.io/<저장소 이름>/`입니다. 이 주소를 어디에도 적을 필요가 없습니다. 워크플로가 GitHub에 물어서 씁니다.

## 글쓰기

[`config.toml`](https://github.com/1eedaegon/zola-void-starter/blob/main/config.toml)에서 제목과 설명을 바꾸고, `content/about.md`를 고쳐 쓰고, `content/posts`의 예시 노트 두 편을 내 글로 바꿉니다. 노트에 꼭 필요한 것은 제목뿐입니다.

```toml
+++
title = "첫 노트"
date = 2026-12-01

[taxonomies]
tags = ["노트"]
+++

본문은 Markdown으로 씁니다.
```

쓰면서 사이트를 보려면 [Zola](https://www.getzola.org/documentation/getting-started/installation/) 0.23 이상을 설치하고, 테마까지 함께 받은 사본에서 실행합니다.

```sh
git clone --recurse-submodules https://github.com/<내 계정>/<저장소 이름>
cd <저장소 이름>
zola serve
```

`themes/void`가 비어 있으면 테마가 함께 오지 않은 것입니다. 한 번만 받아 주면 됩니다.

```sh
git submodule update --init || git submodule add https://github.com/1eedaegon/zola-theme-void themes/void
```

[노트에 쓸 수 있는 것](https://1eedaegon.github.io/zola-theme-void/ko/posts/writing/) · [테마 설정](https://1eedaegon.github.io/zola-theme-void/ko/posts/configure/) · [여러 언어, 페이지 나누기, 검색](https://1eedaegon.github.io/zola-theme-void/ko/posts/site/)

## 검색엔진

설정할 것이 없습니다. 페이지별 설명, 저자(사이트를 발행한 GitHub 계정), 링크 미리보기 그림, 구조화 데이터, 정리된 sitemap을 테마가 알아서 넣습니다. Google Search Console이나 네이버 서치어드바이저에 사이트를 등록할 때 받는 확인 코드만 `config.toml`의 `google_site_verification`, `naver_site_verification`에 붙여 넣으면 됩니다.

## 언어 정하기

처음에는 영어가 기본이고 한국어가 `/ko/` 아래에 함께 있습니다.

| 원하는 구성 | 할 일 |
| --- | --- |
| 한국어만 | `default_language = "ko"`로 바꾸고, `[languages.ko]` 블록과 영어 파일을 지우고, 한국어 파일 이름에서 `.ko`를 뺍니다(`start.ko.md` → `start.md`). 사이트 제목과 설명은 `config.toml` 맨 위의 `title`, `description`에 씁니다 |
| 영어만 | `config.toml`의 `[languages.ko]` 블록과 `*.ko.md` 파일을 지웁니다 |
| 영어와 한국어 | 그대로 씁니다. 한국어 노트는 원본 옆에 `note.ko.md`로 둡니다 |

한국어만 쓸 때는 헤더 링크의 이름도 한국어로 바꾸세요.

```toml
[extra]
eyebrow = "노트"
nav = [
    { name = "시리즈", url = "series" },
    { name = "태그", url = "tags" },
    { name = "검색", url = "search" },
    { name = "소개", url = "about" },
]
```

## 테마 업데이트

테마는 submodule이고, 이 템플릿을 만들 때의 커밋에 고정되어 있습니다.

```sh
git submodule update --remote themes/void
git commit -am "Update the theme"
```

## 들어 있는 것

| 경로 | 내용 |
| --- | --- |
| `config.toml` | 사이트 이름, 언어, Zola와 테마에 켜 둔 기능 |
| `content/posts/` | 노트. `_index.md`가 최신순으로 나열합니다 |
| `content/about.md`, `content/search.md` | 헤더에 링크된 두 페이지 |
| `themes/void` | 테마 |
| `.github/workflows/publish.yml` | Zola 0.23.6으로 빌드해 GitHub Pages에 발행 |

## 검증 범위

| 확인한 것 | 범위 |
| --- | --- |
| 빌드 | 이 저장소를 Zola 0.23.6으로 빌드했습니다 |
| 발행 | 이 저장소의 워크플로가 위에 링크한 사이트를 발행합니다 |

**Use this template**으로 만든 저장소에서 처음부터 끝까지 해 보지는 않았습니다. 템플릿으로 복사할 때 submodule이 함께 오지 않더라도 워크플로가 테마를 직접 받아 오게 해 두었습니다. `$…$`로 쓴 수식은 Zola 0.23.6이 변환하지 않습니다. [테마의 안내](https://github.com/1eedaegon/zola-theme-void/blob/main/README.ko.md#검증-범위)를 참고하세요.

## 라이선스

MIT.
