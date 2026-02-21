<p align="center">
  <strong>Tashih</strong><br>
  <em>Turkish long-form text enhancement powered by local AI</em>
</p>

<p align="center">
  <a href="https://tash.ih">Website</a> &middot;
  <a href="https://tash.ih/privacy.html">Privacy</a>
</p>

---

**Tashih** (تصحيح — "correction/proofreading" in Ottoman Turkish) is a native macOS application that analyzes, corrects, and enhances Turkish prose using locally-running large language models. All processing happens entirely on-device — no text ever leaves your Mac. Privacy-first by design.

## Architecture

<p align="center">
  <picture>
    <img alt="TashihApp System Architecture" src="https://raw.githubusercontent.com/TashihApp/.github/main/profile/architecture.svg" width="100%">
  </picture>
</p>

Tashih is structured as a **modular Swift Package Manager monorepo** with 9 local packages, each with clearly defined responsibilities and minimal cross-dependencies. The host app target depends on these packages through a clean dependency graph:

```
                        ┌──────────────┐
                        │  TashihApp   │
                        │   (target)   │
                        └──────┬───────┘
               ┌───────┬───────┼────────┬──────────┐
               ▼       ▼       ▼        ▼          ▼
         ┌─────────┐┌──────┐┌──────┐┌────────┐┌─────────┐
         │ Feature ││Feat. ││Feat. ││Feature ││ Feature │
         │ Enhance ││Import││Export││Storage ││  Store  │
         └────┬────┘└──┬───┘└──┬───┘└───┬────┘└────┬────┘
              │        │       │        │          │
    ┌─────────┼────┐   │       │        │          │
    ▼         ▼    ▼   ▼       ▼        ▼          ▼
┌────────┐┌──────┐┌────────┐ ┌──────────────────────────┐
│Muharrir││Swift ││Ensemble│ │       TashihCore          │
│  Kit   ││Ensem.││Hardnng│ │   (zero dependencies)     │
└───┬────┘└──────┘└────────┘ └──────────────────────────┘
    │                                    ▲
    └────────────────────────────────────┘
```

## Repositories

### Core & Infrastructure

| Repository | Description |
|---|---|
| [`tashih-core`](https://github.com/TashihApp/tashih-core) | Zero-dependency foundation — shared domain models, error types, structured logging, and dependency injection |
| [`tashih-muharrir-kit`](https://github.com/TashihApp/tashih-muharrir-kit) | Turkish text analysis and LLM integration engine — Ollama HTTP client, prompt library for 6 writing profiles, LCS-based diff engine, RAG support |

### Feature Modules

| Repository | Description |
|---|---|
| [`tashih-feature-enhance`](https://github.com/TashihApp/tashih-feature-enhance) | Core AI enhancement pipeline — concurrent chunk processing (6 parallel tasks), three LLM backends, user feedback loop |
| [`tashih-feature-import`](https://github.com/TashihApp/tashih-feature-import) | Multi-format document import — PDF (with Vision OCR fallback for scanned docs), DOCX, Markdown, plain text |
| [`tashih-feature-export`](https://github.com/TashihApp/tashih-feature-export) | Multi-format text export — clipboard, Markdown (with YAML frontmatter), plain text, PDF (A4), DOCX (Office XML), styled HTML |
| [`tashih-feature-storage`](https://github.com/TashihApp/tashih-feature-storage) | SwiftData persistence — actor-isolated session store, per-hunk feedback records, custom prompts, aggregate statistics for the feedback loop |
| [`tashih-feature-ui`](https://github.com/TashihApp/tashih-feature-ui) | Design system and shared SwiftUI components — colors, typography, spacing, corner radii, diff view, font manager with 20 Turkish-compatible fonts |
| [`tashih-feature-store`](https://github.com/TashihApp/tashih-feature-store) | StoreKit 2 monetization — 14-day trial with 30-enhancement quota, 48-hour grace period, daily free tier, lifetime purchase |

### Website

| Repository | Description |
|---|---|
| [`www-tash-ih`](https://github.com/TashihApp/www-tash-ih) | Landing page and privacy policy at [tash.ih](https://tash.ih) — static HTML, GitHub Pages, Cloudflare DNS |

## LLM Backends

Tashih supports three on-device LLM backends — no cloud APIs, no data leaves the Mac:

| | Ollama | Apple Intelligence | MLX Swift |
|---|---|---|---|
| **Acceleration** | CPU / GPU | ANE + GPU | Metal GPU |
| **Min macOS** | Any | 26+ | 14+ |
| **Model** | Any GGUF | Apple's model | Any MLX |
| **Install** | External (`ollama.ai`) | Built-in | In-app download |
| **App Store** | No | Yes | Yes |
| **Model Size** | ~2.5 GB | 0 (system) | ~2.5 GB |

## Use Cases

Six Turkish writing profiles, each tuning the LLM prompt for a specific register and style:

1. **Akademik Metin** — Academic writing, theses, research papers
2. **Haber Metni** — News articles, journalistic clarity
3. **Teknik Blog** — Technical accuracy, accessible explanations
4. **Resmi Yazışma** — Official correspondence, formal register
5. **Deneme / Edebî Metin** — Literary essays, voice preservation
6. **Çeviri İnceleme** — Translation review, naturalness checks

## Tech Stack

| | |
|---|---|
| **Language** | Swift 6.0 with strict concurrency (`SWIFT_STRICT_CONCURRENCY=complete`) |
| **UI** | SwiftUI |
| **Platform** | macOS 15.0+ (Sequoia) |
| **Persistence** | SwiftData |
| **Monetization** | StoreKit 2 |
| **Build** | XcodeGen + Makefile |
| **Testing** | Swift Testing (`@Test`) — 152+ tests across all packages |
| **CI** | `make ci` — generate project, build, lint, test |
| **Localization** | Turkish-first (every label, error, and prompt) |

## Key Design Decisions

- **Privacy-first** — All processing happens on-device. No analytics, no telemetry, no cloud sync
- **Actor-based concurrency** — `SessionStore`, `EnhancementPipeline`, `TrialManager` are all Swift actors
- **Feedback loop** — Every accept/reject decision is persisted and injected into future prompts via `PromptBuilder`
- **Modular SPM packages** — Clear separation of concerns with minimal cross-dependencies
- **XcodeGen** — `.xcodeproj` generated from `project.yml`, eliminating merge conflicts

---

<p align="center">
  <a href="https://tash.ih">tash.ih</a>
</p>
