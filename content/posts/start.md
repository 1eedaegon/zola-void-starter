+++
title = "Start here"
date = 2026-11-30
description = "What to change first in a site made from this template."

[taxonomies]
tags = ["guide"]
series = ["getting started"]

[extra]
series_order = 1
+++

This site was made from a template. It builds and publishes as it is. Three things make it
yours.

## 1. Name the site

Open `config.toml` and change the first lines.

```toml
title = "notes"
description = "Notes, written in Markdown."
```

The same file names the links of the header, under `nav`, and the author of the notes.

## 2. Say who you are

Rewrite `content/about.md`.

## 3. Replace these notes

The notes are the files of `content/posts`. Delete `start.md` and `first-note.md` once you have
read them, and add your own.

> [!TIP]
> Run `zola serve` while you write. The site is at `http://127.0.0.1:1111` and reloads when a
> file is saved.

## One language or two

The site is in English, with Korean beside it under `/ko/`. For English only, delete the
`[languages.ko]` block of `config.toml` and the files named `*.ko.md`.

[The next note](@/posts/first-note.md) shows what goes in a note.
