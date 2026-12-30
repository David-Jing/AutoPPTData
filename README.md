# AutoPPTData

Shared hymns and settings for [AutoPPT](https://github.com/David-Jing/AutoPPT), the worship slide creator for FCNABC's English Congregation.

Every AutoPPT app downloads this repository at start-up and on **Check for updates**, and keeps a copy on the computer. Nothing here is secret.

## Layout

- `config/`: the template list and the rules for each slide type (`app.yaml`, `slide-types.yaml`, `layout.yaml`, `fonts.yaml`, `presets/`). Only the developer edits these; see [config/README.md](config/README.md).
- `hymns/`: one Markdown file per hymn, named `<id>.md`.

## Hymn files

```
---
schemaVersion: 1
id: "amazing-grace"
title: "Amazing Grace"
language: "en"
aliases:
- "Amazing Grace How Sweet the Sound"
updated: "2026-12-29"
updatedBy: "David"
---
Amazing grace how sweet the sound
That saved a wretch like me

I once was lost but now am found
```

- `id` matches the file name: lower-case letters and digits joined by hyphens.
- `aliases` (optional) are other titles the hymn search also finds.
- `language` is `en`, or `zh-Hant` for Chinese lyrics.
- `updated` and `updatedBy` (written by the app) are the date of the last save from the app and the name of the person who saved it. Migrated hymns that nobody has saved since have neither.
- The lyrics are in sung order. A blank line starts a new slide.

## How hymns change

- Operators edit, add and delete hymns in the app with **Save for everyone**, **⊕** and **Delete for everyone**. Each one is a commit here, so any hymn can be brought back from the history.
- If two people change the same hymn, the first save wins and the second is asked to check for updates first.
- Other computers see a change after their next start or **Check for updates**.
- The first library was made from past service PPTs and the old `HymnDatabase.db` with `./gradlew :app:migrateHymns` in AutoPPT (December 2026). It is not run again.
