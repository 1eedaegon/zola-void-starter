+++
title = "Write your first note"
date = 2026-12-01
description = "The front matter of a note, links, sources, and where the rest is explained."

[taxonomies]
tags = ["guide", "markdown"]
series = ["getting started"]

[extra]
series_order = 2
+++

A note is a Markdown file in `content/posts`. This one is `first-note.md`.

```toml
+++
title = "Write your first note"
date = 2026-12-01
description = "Printed under the title, and shown by search engines."

[taxonomies]
tags = ["guide", "markdown"]
+++
```

Only the title is required.

## Links

Link to another note by the path of its file. Zola stops the build when the file is missing.

```md
[Start here](@/posts/start.md)
```

A link that leaves the site is a source. The theme numbers it and lists it under the note, as
it does for [the documentation of Zola](https://www.getzola.org/documentation/) here.

## Code

```rust
fn main() {
    println!("hello");
}
```

## The rest

The guide of the theme covers
[what a note can hold](https://1eedaegon.github.io/zola-theme-void/posts/writing/ "void: Write a note"),
[the settings](https://1eedaegon.github.io/zola-theme-void/posts/configure/ "void: Configure the theme")
and
[languages, pages and search](https://1eedaegon.github.io/zola-theme-void/posts/site/ "void: Languages, pages and search").
