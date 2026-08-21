# Rust Pocket Coach — v2

A single-file Rabbit R1 Creation that teaches Rust in short, interactive lessons — built to run entirely inside the R1's 240x282 screen.

## What's new in v2
- **Much deeper chapters** — every one of the 17 chapters now has about 9 teaching segments (up from 1), roughly 150 short concept + quiz cards total, going from a first idea all the way through nuances and edge cases for that topic.
- **Remembers exactly where you left off** — progress (chapter, segment, and step) saves continuously, not just when you finish a lesson. Turn the R1 off mid-chapter and "Continue" picks up at the same spot when you turn it back on.
- **Jump to Chapter** — a new Home menu option lets you skip ahead to any of the 17 chapters or jump back to review one you've already done, instead of only moving forward one lesson at a time.
- **Scroll back within a chapter** — scrolling backward on a concept or example card steps back to the previous segment (and into the previous chapter if you're at the start of one), for quick review without leaving the lesson flow.

## What's inside
- 17 chapters, ~9 segments each, covering Rust basics through ownership, borrowing, structs, enums, match, error handling, collections, modules, and traits
- Multiple-choice, true/false, predict-the-output, and "will this compile?" quiz questions, mixed throughout
- Home screen with Continue / Jump to Chapter / Practice / Review
- Practice mode drills all ~150 quiz questions in one queue; Review mode repeats anything you missed this session
- No backend, no login, no external dependencies — everything runs client-side with localStorage progress saving (falls back to in-memory if storage is unavailable)

## How this is used
This repo is meant to be hosted as a static site (e.g. GitHub Pages) so the single `index.html` file is reachable at a public URL. That URL is then turned into a QR code and scanned on a Rabbit R1 device to install it as a Creation.

To upload this version to your existing `rust-pocket-coach` GitHub repo: download this package, unzip it, then in your repo drag in `index.html` and `README.md` to replace the old files (GitHub doesn't auto-extract zips, so upload the two files directly, not the zip itself). If GitHub Pages is already enabled for the repo, your existing R1 QR code will automatically point to this new version — no need to regenerate it.

## Reference material
Lesson content is adapted from the official Rust Book (https://doc.rust-lang.org/book/) and the Brown University interactive edition (https://rust-book.cs.brown.edu).
