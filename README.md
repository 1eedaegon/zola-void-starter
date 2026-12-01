# zola-void-starter

A site ready to write in: Zola, the [void](https://github.com/1eedaegon/zola-theme-void) theme, and a workflow that publishes it on GitHub Pages each time you push. Make a repository from this template, turn Pages on, and the two sample notes are online. Search, coloured code, a dark and a light scheme and a second language are already set up.

[The site this repository publishes](https://1eedaegon.github.io/zola-void-starter/) · [Start](https://github.com/1eedaegon/zola-void-starter#start) · [Write](https://github.com/1eedaegon/zola-void-starter#write) · [One language or two](https://github.com/1eedaegon/zola-void-starter#one-language-or-two) · [한국어](https://github.com/1eedaegon/zola-void-starter/blob/main/README.ko.md)

## Start

1. Press **Use this template** at the top of this page and create your repository.
2. In your repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Open **Actions**, pick **Publish** and press **Run workflow**. Later runs start by themselves when you push.

The site is then at `https://<you>.github.io/<repository>/`. You do not have to write that address anywhere: the workflow asks GitHub for it.

## Write

Change the title and the description in [`config.toml`](https://github.com/1eedaegon/zola-void-starter/blob/main/config.toml), rewrite `content/about.md`, and replace the two notes of `content/posts` with yours. A note needs a title and nothing else.

```toml
+++
title = "A first note"
date = 2026-12-01

[taxonomies]
tags = ["notes"]
+++

The text, in Markdown.
```

To see the site while you write, install [Zola](https://www.getzola.org/documentation/getting-started/installation/) 0.23 or later and run it in a copy that has the theme.

```sh
git clone --recurse-submodules https://github.com/<you>/<repository>
cd <repository>
zola serve
```

If `themes/void` is empty, the theme did not come with the copy. Fetch it once:

```sh
git submodule update --init || git submodule add https://github.com/1eedaegon/zola-theme-void themes/void
```

[What a note can hold](https://1eedaegon.github.io/zola-theme-void/posts/writing/) · [The settings of the theme](https://1eedaegon.github.io/zola-theme-void/posts/configure/) · [Languages, pages and search](https://1eedaegon.github.io/zola-theme-void/posts/site/)

## Search engines

Nothing to set. The theme gives each page a description, the author (the GitHub account the site is published under), a picture for link previews, structured data and a clean sitemap. When you register the site with Google Search Console or Naver Search Advisor, paste the code they give you in `google_site_verification` or `naver_site_verification` of `config.toml`.

## One language or two

The site is in English, with Korean beside it under `/ko/`.

| For | Do |
| --- | --- |
| English only | Delete the `[languages.ko]` block of `config.toml` and the files named `*.ko.md` |
| Korean only | Set `default_language = "ko"`, delete the `[languages.ko]` block and the English files, and take `.ko` out of the names of the Korean ones |
| Another second language | Rename the block and the files to its code. The words of the theme stay English in a language it does not know |

## Keep the theme up to date

The theme is a submodule, pinned to the commit this template was made with.

```sh
git submodule update --remote themes/void
git commit -am "Update the theme"
```

## What is here

| Path | What it is |
| --- | --- |
| `config.toml` | The name of the site, its languages, and what Zola and the theme are asked for |
| `content/posts/` | The notes. `_index.md` lists them, newest first |
| `content/about.md`, `content/search.md` | The two pages of the header |
| `themes/void` | The theme |
| `.github/workflows/publish.yml` | Builds with Zola 0.23.6 and publishes on GitHub Pages |

## Verification

| Check | Scope |
| --- | --- |
| Build | This repository, with Zola 0.23.6 |
| Publish | The workflow of this repository publishes the site linked above |

A repository made with **Use this template** has not been tried from start to end. The workflow fetches the theme by itself if the copy came without it, which covers the one step that depends on how GitHub copies a submodule. Math written as `$…$` is not converted by Zola 0.23.6: see [the theme](https://github.com/1eedaegon/zola-theme-void#verification).

## License

MIT.
