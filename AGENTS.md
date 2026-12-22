# AGENTS.md — ielts-cbt-web-data

Instructions for AI coding agents (Google Antigravity, Claude Code, etc.). Reply to the teacher (Thầy Phước) in Vietnamese.

## What this is
Static media for the IELTS CBT platform: Cambridge test audio (`.mp3`, `.m4a`) and images (`.png`), one folder per book (`Cambridge 09` ... `Cambridge 21`), plus `Writing Task 1/` with the chart images of the Writing Task 1 bank (`WT_T1_001.png` ...), and `Original Tests/` with the audio and pictures of the tests written for this site (`<section code>.mp3`, `<section code>-<name>.png`; source in `ielts-cbt-backend/tools/original_tests/`). No code, no build, no tests. The web client (`ielts-cbt-frontend`) and the exam records in the database refer to these files by URL/path.

## Credits
`Original Tests/*.mp3` are synthetic speech (Qwen3-TTS) based on voices given for this use: CSTR VCTK Corpus 0.92, Centre for Speech Technology Research, University of Edinburgh, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modified (speakers p231, p232, p250, p254, p280, p374), and one speaker of the Unmute voice donations (CC0). Keep this credit while those files are here.

## Rules
- **Do not rename, move or delete existing files.** Exam content in the database links to the current paths; a rename breaks live tests. Add new files instead.
- Follow the existing naming (e.g. `2112.mp3` = book test/part/section style numbers inside a `Cambridge NN` folder); check neighbours before adding.
- Large binaries only: never commit secrets, `.env`, student data or exports. Do not commit `.DS_Store`.
- Keep files reasonably small (compress audio, avoid huge PNGs). `.gitattributes` is `* text=auto`; do not touch binary files' line endings.
- Check any file you add actually plays or opens before committing.

## Git
Feature branch (`claude/...` or `antigravity/...`); the teacher decides merges to `main`. No force-push, no history rewriting (the repo is served by URL).
