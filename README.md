<a href="https://renwarkarim.github.io/kurdish-translator-showcase/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.svg">
    <img src="images/hero-light.svg" alt="Kurdish Translator: a segment is pasted with Ctrl+V, translated into Kurdish (Sorani) and copied back" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://renwarkarim.github.io/kurdish-translator-showcase/"><img src="https://img.shields.io/badge/%E2%96%B6%20Interactive%20demo-open%20the%20website-0b57d0?style=for-the-badge" alt="Interactive demo: open the website"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-0b57d0" alt="Platform: Windows">
  <img src="https://img.shields.io/badge/languages-English%20%E2%86%94%20Sorani-0b57d0" alt="Languages: English and Sorani Kurdish">
  <img src="https://img.shields.io/badge/AI-Google%20Gemini-0b57d0" alt="AI: Google Gemini">
  <img src="https://img.shields.io/badge/status-in%20daily%20use-146c2e" alt="Status: in daily use">
  <img src="https://img.shields.io/badge/source-private-444746" alt="Source: private">
</p>

<p align="center">
  <a href="#translate">Translate</a> ·
  <a href="#ocr">OCR</a> ·
  <a href="#transcribe">Transcribe</a> ·
  <a href="#team">Team</a> ·
  <a href="#data-and-privacy">Privacy</a> ·
  <a href="https://renwarkarim.github.io/kurdish-translator-showcase/">Website</a>
</p>

<p align="center"><sub>Current version: <!-- version -->1.11 (17 December 2026)<!-- /version --> · The source code is private. All texts in the pictures are made-up samples.</sub></p>

---

**Kurdish Translator** is a desktop tool that a translation team uses every day for English ↔ Kurdish (Sorani) work.
It fits into the way translators already work in a CAT tool: copy a segment, paste it, and a clean translation is ready to paste back.
Around that core it reads text out of photos and scans, turns bilingual recordings into finished transcripts, and shares what the team learns.

<p align="center"><img src="images/features.png" alt="Four areas: Translate, OCR, Transcribe and Team" width="100%"></p>

## Why it exists

Sorani Kurdish is written right to left, and general translation tools often break it: stray line breaks, extra quotation marks,
lost direction marks and wording that does not match the team's style. Each one is a fix by hand, segment after segment, and a
warning in the CAT tool's quality checks. Kurdish Translator removes that work: what it copies is ready to paste.

## Translate

**One paste in. One paste out.** Press Ctrl+V on the page: the language is detected, the translation streams in, and it is
copied for the CAT tool. Kurdish typed in Latin letters, the way people write it on phones ("zor spas, choni?"), is
understood too and comes out in English. Several segments at once come back as numbered rows, with Copy next and a translation memory file.

<p align="center"><img src="images/demo.gif" alt="Demo: a segment is pasted, translated and copied; then several segments at once; then Kurdish to English" width="88%"></p>

## OCR

**From a photo to text you can trust.** Photos, screenshots and scanned PDFs become editable text in Kurdish, English and
Arabic script, exactly as written. Tables and right-to-left lines keep their layout, and the result goes to Word, text or Translate.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/site-ocr-dark.gif">
    <img src="images/site-ocr-light.gif" alt="OCR demo: a scanned notice is read, and its Kurdish and English text, table and signature mark appear" width="88%">
  </picture>
</p>

## Transcribe

**Recordings in two languages, one finished transcript.** Interviews that switch between English and Kurdish become a transcript:
speakers found and labelled by themselves, Kurdish parts translated in the house style, and the client's own Word template filled in.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/site-transcribe-dark.gif">
    <img src="images/site-transcribe-light.gif" alt="Transcription demo: rows appear with times and speakers, and Kurdish markers turn into English translations" width="88%">
  </picture>
</p>

## Team

**Teach it once, and every translator benefits.** A correction that one translator saves becomes a shared rule, and every PC
in the team picks it up by itself. Setup is one click, and new versions arrive on every PC automatically.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/site-team-dark.gif">
    <img src="images/site-team-light.gif" alt="Team demo: a correction goes from one translator to the shared rules, then to every other translator" width="88%">
  </picture>
</p>

## Highlights

| | |
|---|---|
| ⚡ **One paste, done** | Paste a segment and the translation is copied back, clean and ready. |
| 🎯 **House style built in** | The team's glossary, style rules and spelling conventions apply to each result. |
| 🧠 **Learns from the team** | A correction that one translator teaches the tool helps every translator. |
| 📄 **Documents in, documents out** | PDFs, scans and recordings go in; text, Word files and translation memory files come out. |
| 🛡️ **Reliable under load** | When the AI service is busy, the tool keeps the work going and says clearly what happened. |
| 🔒 **Private by design** | The tool runs on each translator's own PC. There is no server of its own in the cloud. |
| 🔄 **Always up to date** | One-click setup. New versions arrive on every PC by themselves, with a safe way back. |

## How it fits together

```mermaid
flowchart LR
    CAT["CAT tool"] -- "copy" --> APP["Kurdish Translator<br/>(on the translator's PC)"]
    APP -- "paste" --> CAT
    APP <--> AI["Google Gemini"]
    APP --> DOC["Word, text and<br/>translation memory files"]
    TEAM[("Shared team rules")] <--> APP
    UPD["Updates"] --> APP
```

## Engineering

- **Lightweight.** A small local app with a fast, simple interface: no heavy frameworks.
- **Streaming.** Translations appear while the model writes them.
- **Right-to-left safe.** Kurdish text and its direction marks stay correct from paste to copy.
- **Resilient.** The preferred model always goes first; when it is busy, another model finishes the segment.
- **Tested before each release.** An automated test suite with a simulated AI service runs before every version goes out.
- **One-step releases.** A single command tests, versions and ships each update to the whole team, and refreshes this page.

## Data and privacy

Text, images and audio go only from the translator's PC to the Google Gemini API, under Google's UK data terms:
Google does not use them to improve its products. Client material stays with the team.

<details>
<summary><b>Screenshots</b></summary>
<br>
<p><img src="images/translate-segment.png" alt="One segment translated from English to Kurdish and copied" width="49%"> <img src="images/translate-rows.png" alt="Several segments translated in numbered rows" width="49%"></p>
</details>

## About

Designed and built by [RenwarKarim](https://github.com/RenwarKarim) with AI pair programming (Claude Code).
The code, the prompts and all client material are private. The [website](https://renwarkarim.github.io/kurdish-translator-showcase/)
has an interactive simulation of each part, with made-up samples.
