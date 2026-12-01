+++
title = "첫 노트 쓰기"
date = 2026-12-01
description = "노트의 front matter, 링크, 출처, 그리고 나머지 설명이 있는 곳."

[taxonomies]
tags = ["안내", "markdown"]
series = ["시작하기"]

[extra]
series_order = 2
+++

노트는 `content/posts`에 두는 Markdown 파일입니다. 이 노트는 `first-note.ko.md`입니다.

```toml
+++
title = "첫 노트 쓰기"
date = 2026-12-01
description = "제목 아래에 나오고, 검색엔진에도 쓰입니다."

[taxonomies]
tags = ["안내", "markdown"]
+++
```

꼭 필요한 것은 제목뿐입니다.

## 링크

다른 노트는 파일 경로로 링크합니다. 파일이 없으면 Zola가 빌드를 멈춥니다.

```md
[여기서 시작하세요](@/posts/start.ko.md)
```

사이트 밖으로 나가는 링크는 출처가 됩니다. 테마가 번호를 붙이고 노트 아래에 모읍니다.
[Zola 문서](https://www.getzola.org/documentation/)로 가는 이 링크가 그 예입니다.

## 코드

```rust
fn main() {
    println!("hello");
}
```

## 더 알아보기

테마 안내서에 자세한 설명이 있습니다.
[노트에 쓸 수 있는 것](https://1eedaegon.github.io/zola-theme-void/ko/posts/writing/ "void: 노트 쓰기"),
[설정](https://1eedaegon.github.io/zola-theme-void/ko/posts/configure/ "void: 테마 설정하기"),
[여러 언어와 검색](https://1eedaegon.github.io/zola-theme-void/ko/posts/site/ "void: 여러 언어, 페이지 나누기, 검색")을
참고하세요.
