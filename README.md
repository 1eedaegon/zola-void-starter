# zola-void-starter

A template repository for a Zola site with the [void](https://github.com/1eedaegon/zola-theme-void) theme. It contains the theme as a submodule, two sample notes in English and Korean, and a GitHub Actions workflow that builds the site and publishes it on GitHub Pages on every push.

[Published site](https://1eedaegon.github.io/zola-void-starter/) · [Start](https://github.com/1eedaegon/zola-void-starter#start) · [Write](https://github.com/1eedaegon/zola-void-starter#write) · [Languages](https://github.com/1eedaegon/zola-void-starter#languages) · [한국어](https://github.com/1eedaegon/zola-void-starter/blob/main/README.ko.md)

## Start

1. Click **Use this template** and create your repository.
2. In the new repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Open **Actions**, select **Publish** and click **Run workflow**. Later runs start on every push to `main`.

The site is published at `https://<you>.github.io/<repository>/`. The workflow gets this address from GitHub, so `base_url` does not need to be changed.

## Write

1. Change `title` and `description` in [`config.toml`](https://github.com/1eedaegon/zola-void-starter/blob/main/config.toml).
2. Rewrite `content/about.md`.
3. Replace the two notes in `content/posts` with your own.

A note needs only a title.

```toml
+++
title = "A first note"
date = 2026-12-01

[taxonomies]
tags = ["notes"]
+++

The text, in Markdown.
```

To preview locally, install [Zola](https://www.getzola.org/documentation/getting-started/installation/) 0.23 or later.

```sh
git clone --recurse-submodules https://github.com/<you>/<repository>
cd <repository>
zola serve
```

If `themes/void` is empty after cloning, fetch the theme:

```sh
git submodule update --init || git submodule add https://github.com/1eedaegon/zola-theme-void themes/void
```

[Writing notes](https://1eedaegon.github.io/zola-theme-void/posts/writing/) · [Theme settings](https://1eedaegon.github.io/zola-theme-void/posts/configure/) · [Languages, pagination and search](https://1eedaegon.github.io/zola-theme-void/posts/site/)

## Search engines

No configuration is needed. The theme generates meta descriptions, author data (from the GitHub account the site is published under), a link preview image, JSON-LD and a sitemap.

Registering the site with search engines is manual. Put the codes from Google Search Console and Naver Search Advisor in `google_site_verification` and `naver_site_verification` in `config.toml`.

## Languages

The default language is English. Korean is enabled as a second language under `/ko/`.

| Goal | Change |
| --- | --- |
| English only | Delete the `[languages.ko]` block in `config.toml` and the `*.ko.md` files |
| Korean only | Set `default_language = "ko"`, delete the `[languages.ko]` block and the English files, and remove `.ko` from the Korean file names |
| A different second language | Rename the block and the files to its language code. Theme text falls back to English for languages other than English and Korean |

## Update the theme

The theme is pinned to a commit. To update it:

```sh
git submodule update --remote themes/void
git commit -am "Update the theme"
```

## Contents

| Path | Description |
| --- | --- |
| `config.toml` | Site title, languages, enabled Zola and theme features |
| `content/posts/` | Notes. `_index.md` lists them newest first |
| `content/about.md`, `content/search.md` | Pages linked from the header |
| `themes/void` | The theme (submodule) |
| `.github/workflows/publish.yml` | Builds with Zola 0.23.6 and deploys to GitHub Pages |

## Verification

| Check | Scope |
| --- | --- |
| Build | This repository, with Zola 0.23.6 |
| Publish | The workflow in this repository publishes the site linked above |

Not tested: a repository created with **Use this template**. If the copy does not include the submodule, the workflow clones the theme itself.

Zola 0.23.6 does not convert `$…$` math. See the [theme README](https://github.com/1eedaegon/zola-theme-void#verification).

## License

MIT.
