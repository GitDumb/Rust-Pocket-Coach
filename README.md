# Rust Pocket Coach

A single-file Rabbit R1 Creation that teaches beginner Rust in short, interactive lessons — built to run entirely inside the R1's 240x282 screen.

## What's inside
- 17 bite-sized lessons covering Rust basics through structs, enums, match, error handling, collections, modules, and traits
- Multiple-choice, true/false, predict-the-output, and "will this compile?" quiz questions
- Home screen with Continue / Practice / Review
- Review mode that repeats missed questions during the session
- No backend, no login, no external dependencies — everything runs client-side with localStorage progress saving

## How this is used
This repo is meant to be hosted as a static site (e.g. GitHub Pages) so the single `index.html` file is reachable at a public URL. That URL is then turned into a QR code and scanned on a Rabbit R1 device to install it as a Creation.

See the full deployment walkthrough shared in the Rust Pocket Coach chat thread for step-by-step GitHub + QR code + R1 install instructions.

## Reference material
Lesson content is adapted from the official Rust Book (https://doc.rust-lang.org/book/) and the Brown University interactive edition (https://rust-book.cs.brown.edu).
