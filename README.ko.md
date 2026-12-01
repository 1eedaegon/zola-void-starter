# zola-void-starter

[void](https://github.com/1eedaegon/zola-theme-void/blob/main/README.ko.md) 테마를 쓰는 Zola 사이트의 템플릿 저장소입니다. 테마(submodule), 영어·한국어 예시 노트 두 편, push할 때마다 사이트를 빌드해 GitHub Pages에 발행하는 GitHub Actions 워크플로가 들어 있습니다.

기본 언어는 영어입니다. 이 문서는 [영어 README](https://github.com/1eedaegon/zola-void-starter/blob/main/README.md)와 같은 내용입니다.

[발행된 사이트](https://1eedaegon.github.io/zola-void-starter/ko/) · [시작하기](https://github.com/1eedaegon/zola-void-starter/blob/main/README.ko.md#시작하기) · [글쓰기](https://github.com/1eedaegon/zola-void-starter/blob/main/README.ko.md#글쓰기) · [언어](https://github.com/1eedaegon/zola-void-starter/blob/main/README.ko.md#언어) · [English](https://github.com/1eedaegon/zola-void-starter/blob/main/README.md)

## 시작하기

1. **Use this template**을 눌러 저장소를 만듭니다.
2. 만든 저장소의 **Settings → Pages**에서 **Source**를 **GitHub Actions**로 설정합니다.
3. **Actions**에서 **Publish**를 선택하고 **Run workflow**를 누릅니다. 이후에는 `main`에 push할 때마다 실행됩니다.

사이트 주소는 `https://<계정>.github.io/<저장소>/`입니다. 워크플로가 이 주소를 GitHub에서 받아 쓰므로 `base_url`은 바꾸지 않아도 됩니다.

## 글쓰기

1. [`config.toml`](https://github.com/1eedaegon/zola-void-starter/blob/main/config.toml)의 `title`과 `description`을 바꿉니다.
2. `content/about.md`를 고쳐 씁니다.
3. `content/posts`의 예시 노트 두 편을 자신의 글로 바꿉니다.

노트에는 제목만 있으면 됩니다.

```toml
+++
title = "첫 노트"
date = 2026-12-01

[taxonomies]
tags = ["노트"]
+++

본문은 Markdown으로 씁니다.
```

로컬에서 미리 보려면 [Zola](https://www.getzola.org/documentation/getting-started/installation/) 0.23 이상을 설치합니다.

```sh
git clone --recurse-submodules https://github.com/<계정>/<저장소>
cd <저장소>
zola serve
```

clone한 뒤 `themes/void`가 비어 있으면 테마를 받습니다.

```sh
git submodule update --init || git submodule add https://github.com/1eedaegon/zola-theme-void themes/void
```

[노트 쓰기](https://1eedaegon.github.io/zola-theme-void/ko/posts/writing/) · [테마 설정](https://1eedaegon.github.io/zola-theme-void/ko/posts/configure/) · [여러 언어, 페이지 나누기, 검색](https://1eedaegon.github.io/zola-theme-void/ko/posts/site/)

## 검색엔진

설정이 필요 없습니다. 테마가 meta description, 저자 정보(사이트를 발행한 GitHub 계정), 링크 미리보기 그림, JSON-LD, sitemap을 생성합니다.

검색엔진 등록은 직접 해야 합니다. Google Search Console과 네이버 서치어드바이저에서 받은 코드를 `config.toml`의 `google_site_verification`, `naver_site_verification`에 넣으세요.

## 언어

기본 언어는 영어이고, 한국어가 두 번째 언어로 `/ko/` 아래에 켜져 있습니다.

| 목표 | 바꿀 것 |
| --- | --- |
| 한국어만 | `default_language = "ko"`로 바꾸고, `[languages.ko]` 블록과 영어 파일을 지우고, 한국어 파일 이름에서 `.ko`를 뺍니다(`start.ko.md` → `start.md`). 사이트 제목과 설명은 `config.toml` 맨 위의 `title`, `description`에 씁니다 |
| 영어만 | `config.toml`의 `[languages.ko]` 블록과 `*.ko.md` 파일을 지웁니다 |
| 영어와 한국어 | 그대로 둡니다. 한국어 노트는 원본 옆에 `note.ko.md`로 둡니다 |

한국어만 쓸 때는 헤더 링크 이름도 바꿉니다.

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

테마는 특정 커밋에 고정되어 있습니다. 업데이트하려면 다음을 실행합니다.

```sh
git submodule update --remote themes/void
git commit -am "Update the theme"
```

## 구성

| 경로 | 설명 |
| --- | --- |
| `config.toml` | 사이트 제목, 언어, 켜 둔 Zola·테마 기능 |
| `content/posts/` | 노트. `_index.md`가 최신순으로 나열합니다 |
| `content/about.md`, `content/search.md` | 헤더에 링크된 페이지 |
| `themes/void` | 테마(submodule) |
| `.github/workflows/publish.yml` | Zola 0.23.6으로 빌드해 GitHub Pages에 배포 |

## 검증 범위

| 확인 항목 | 범위 |
| --- | --- |
| 빌드 | 이 저장소를 Zola 0.23.6으로 빌드 |
| 발행 | 이 저장소의 워크플로가 위에 링크한 사이트를 발행 |

확인하지 않은 것: **Use this template**으로 만든 저장소. 복사본에 submodule이 없으면 워크플로가 테마를 직접 clone합니다.

Zola 0.23.6은 `$…$` 수식을 변환하지 않습니다. [테마 README](https://github.com/1eedaegon/zola-theme-void/blob/main/README.ko.md#검증-범위)를 참고하세요.

## 라이선스

MIT.
