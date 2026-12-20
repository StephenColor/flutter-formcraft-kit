**English** | [简体中文](README_ZH.md)

# FormCraft Kit for Flutter

> ### 🎮 [Try the interactive live demo →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> A clickable HTML demo of the kits in this series — streamed markdown chat, a full voice turn and a kanban board — and all ten kits in one place. No install, no signup.

**A multi-step form engine that keeps its promises: async validation that does not race, drafts that survive a restart, and a review screen buyers expect.**

<p align="center">
  <img src="showcase/screens-overview.png" alt="Nine screens: draft resume, a filled step, validation errors, an async check, dark mode, preferences, review light and dark, and a 320 dp phone" width="880">
</p>

This repository is the public showcase. The source code is a commercial package, sold on
[Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-formcraft-kit) and
[Codester](https://www.codester.com/items/78028/formcraft-kit-flutter-multi-step-form-engine).
No `.dart` files live here.

---

## The three bugs this kit designs out

Multi-step forms are a solved problem right up until they are in front of a user.

**1. Validation that lies.** A step passes because every field was valid 800 ms ago. The
email check is still in flight when the user taps Continue, so the form advances with a
server-side rejection already on its way. FormCraft awaits the check for the value that is
on screen, and throws away an answer that arrives after the user typed again.

**2. Drafts that drift.** Someone closes the app at step 3. You ship an update that renames
a field. Their draft now maps to a form that no longer exists — or, worse, maps correctly and
silently drops half of it. FormCraft drafts carry an explicit `schemaVersion` and a safe
restore path; a draft from another version is ignored, not half-applied.

**3. A review screen nobody built.** Users cannot check what they typed, so support gets
"I entered the wrong postcode" emails. `FormCraftSummary` is generated from the same specs
the wizard renders, so it cannot drift from the form.

<p align="center">
  <img src="showcase/screen-3-step-errors.png" width="270" alt="Validation errors with the per-step banner">
  <img src="showcase/screen-4-checking.png" width="270" alt="An async service-area check in flight">
  <img src="showcase/screen-7-review.png" width="270" alt="The generated review screen">
</p>

## What is inside

- **Declarative schema.** `StepSpec` and `FormFieldSpec`: ten field kinds (text, multiline,
  email, phone, number, single choice, multi choice, toggle, date, consent), conditional
  fields with `visibleWhen`, custom rules and custom review formatting.
- **A controller, not a framework.** `FormCraftController` is a `ChangeNotifier`: navigation,
  per-step and full validation, sync and debounced async rules, an error map, single-flight
  submit, draft autosave and restore. No state management package.
- **A wizard widget.** `FormCraftWizard` renders the progress header, the per-step ticks,
  the "n fields need attention" banner, the fields and the footer. It is a `Scaffold` with no
  `Navigator` dependency, so it works under `Navigator`, `go_router` or a custom shell.
- **Drafts and resume.** Autosave with a debounce, JSON draft with a schema version,
  a `FormCraftStore` interface you implement against `shared_preferences` or a file, and
  `FormCraftResumeCard` ("Saved 4 minutes ago · step 2 of 4").
- **A demo app.** *Harbor*: a four-step rental application with a simulated service-area
  postcode check, draft resume, review and a success reference.

<table>
  <tr>
    <td><img src="showcase/screen-1-home-resume.png" width="220" alt="Home with a stored draft"></td>
    <td><img src="showcase/screen-5-household-dark.png" width="220" alt="Dark mode choice cards"></td>
    <td><img src="showcase/screen-6-preferences.png" width="220" alt="Multi-choice chips"></td>
    <td><img src="showcase/screen-9-narrow-320.png" width="220" alt="320 dp at large text"></td>
  </tr>
</table>

## Quality

| | |
| --- | --- |
| Dependencies | Flutter SDK only — zero third-party pub packages |
| Analysis | `flutter analyze` — no issues |
| Tests | **282**, all passing |
| Layout | 320 dp, 2.0× and 3.0× text scale, RTL, keyboard insets |
| Themes | Light and dark, status-bar styling for both, 48 dp targets |
| Platforms | iOS, Android, web, macOS, Windows, Linux |

The test suite covers the controller (navigation, blocking, single-flight submit, reset),
every validator, draft JSON round-trips and corrupt input, debounce timing, late async
answers, the widget tree at 320 dp with 2.0×/3.0× text in light, dark and RTL, and a full
demo run from the home screen to a stored draft. The delivered ZIP is re-tested from a
clean directory.

## Get it

- **Gumroad** — [FormCraft Kit for Flutter, $1.90](https://stephencolor.gumroad.com/l/flutter-formcraft-kit)
- **Codester** — [FormCraft Kit - Flutter Multi-Step Form Engine](https://www.codester.com/items/78028/formcraft-kit-flutter-multi-step-form-engine) — Regular or Extended licence
- **Licence** — commercial: unlimited apps, modify, ship closed source; no reselling the source.

<p align="center">
  <img src="showcase/cover-1280x720.png" alt="FormCraft Kit for Flutter" width="880">
</p>

---

Flutter and Dart are trademarks of Google LLC. This kit is not affiliated with Google.

---

## The Flutter Production Suite

Ten zero-dependency Flutter kits, 1,677 tests between them. This one is part of the series — the
[10-in-1 bundle](https://stephencolor.gumroad.com/l/flutter-production-suite) is all ten for **$14.90**, against $19.00 bought one at a time.

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite">
    <img src="showcase/series-cover-1280x720.png" alt="The ten kits of the Flutter Production Suite" width="880">
  </a>
</p>

| # | Kit | What it does |
|---|-----|--------------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | streaming AI chat plus the subscription paywall behind it |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | full-screen voice assistant: waveform, states and barge-in |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | streamed Markdown chat UI with code blocks and tool-call cards |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | six paywall and trial-funnel layouts on one purchase machine |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | offline-first sync queue and the sync-status UI for it |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | first-run onboarding, permission priming and a spotlight tour |
| 07 | **FormCraft Kit** *(this kit)* | multi-step forms: async validation, branching and draft resume |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | command palette with fuzzy, ranked, faceted search |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | booking slots, agenda and time-zone-safe wall-clock time |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | kanban engine: fractional rank keys, WIP limits, batch undo |

The licence in each repository is the same one: use it in unlimited apps, modify it, ship it closed
source. Bundle buyers get the same ten packages, with a bundle README and a manifest listing every
kit's version and test count.
