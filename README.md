# Tarik — Open-Source Maintainer (`@tarikra1`)

Building production open-source infrastructure across **Arabic & Moroccan Darija speech/document engineering**, **programmatic video & Adobe NLE automation**, and **observable AI agent tooling**.

---

## Flagship Open-Source Projects

### 1. Multilingual Arabic / Moroccan Darija Speech & Document Engines
| Repository | Focus | Stack |
|---|---|---|
| [**`darija-word-aligner`**](https://github.com/tarikra1/darija-word-aligner) | Two-pass CTC acoustic word-level forced aligner for code-switched Moroccan Darija, Modern Standard Arabic, French, and English with BiDi `<bdi dir="ltr">` & WebVTT/SRT export | Python · WhisperX · wav2vec2 |
| [**`md-to-pdf-press`**](https://github.com/tarikra1/md-to-pdf-press) | Offline, zero-token Markdown-to-PDF desktop studio & CLI with automatic Arabic RTL / English LTR BiDi isolation, vector Mermaid diagrams, GitHub Alerts, and merged book TOCs | Python · Chromium CDP · GFM |
| [**`darija-fr-tts-phonetics`**](https://github.com/tarikra1/darija-fr-tts-phonetics) | Deterministic phonological vocalizer & linter resolving Classical/Darija homographs, consecutive sukūns, and French hiatus acronyms for neural Text-to-Speech | Python · Phonology · CLI |
| [**`arabic-kinetic-captions`**](https://github.com/tarikra1/arabic-kinetic-captions) | Programmatic 9:16 Arabic kinetic typography renderer with zero-dependency contextual glyph shaping, curved head-arc text, behind-subject calligraphy, and neon/glass shaders | Python · NumPy · Pillow |
| [**`arabic-bidi-agent-guard`**](https://github.com/tarikra1/arabic-bidi-agent-guard) | Linter, Unicode directional watermark sanitizer, and `AGENTS.md` ruleset preventing RTL/LTR Markdown scrambling in AI coding agents | Python · Unicode BiDi |

---

### 2. Programmatic Video, Computer Vision & Adobe NLE Tooling
| Repository | Focus | Stack |
|---|---|---|
| [**`adobe-cep-turbo`**](https://github.com/tarikra1/adobe-cep-turbo) | Sub-200ms atomic CEP ExtendScript dispatcher, ES3 static syntax linter, Dynamic-Link headless crash guard, and non-blocking FFmpeg UI-event scanner | Python · ExtendScript · FFmpeg |
| [**`video-deep-inspector`**](https://github.com/tarikra1/video-deep-inspector) | Low-token multimodal video audit CLI producing scene-aligned transcripts, cut-pacing telemetry, `#HEX` palettes, and single-grid timestamped contact sheets (>90% token savings) | Python · FFmpeg · faster-whisper |
| [**`reel-viral-auditor`**](https://github.com/tarikra1/reel-viral-auditor) | Empirical short-form video diagnostic engine measuring hook speech onset, cut cadence, dead air, static holds, and EBU R128 loudness with PNG scorecard output | Python · OpenCV · FFmpeg |
| [**`ransac-tracked-3d-words`**](https://github.com/tarikra1/ransac-tracked-3d-words) | Pyramidal Lucas-Kanade optical-flow & RANSAC planar homography camera analyzer + brushed-metal 3D extruded typography compositor & AE keyframe exporter | Python · OpenCV · NumPy |
| [**`real-estate-ae-cadastre`**](https://github.com/tarikra1/real-estate-ae-cadastre) | Zero-dependency ES3 ExtendScript compiler generating aerial drone parcel-boundary cadastre polygons, shoelace area readouts, and architectural spec grids in After Effects | Python · ExtendScript · GeoJSON |
| [**`ffmpeg-filtergraph-builder`**](https://github.com/tarikra1/ffmpeg-filtergraph-builder) | Composable FFmpeg `-filter_complex` builder for 9:16 smart crop, EBU R128 loudness normalization, and sidechain audio ducking | Python · FFmpeg |
| [**`srt-reels-formatter`**](https://github.com/tarikra1/srt-reels-formatter) · [**`silence-jumpcut-planner`**](https://github.com/tarikra1/silence-jumpcut-planner) · [**`ae-live-bridge`**](https://github.com/tarikra1/ae-live-bridge) · [**`premiere-lumetri-presets`**](https://github.com/tarikra1/premiere-lumetri-presets) | Focused NLE & short-form editing libraries for subtitle flicker smoothing, consonant-safe jump-cut EDLs, and Premiere Lumetri generation | Python · NLE |

---

### 3. Observable AI Agents, MCP Infrastructure & Maintainer Hygiene
| Repository | Focus | Stack |
|---|---|---|
| [**`agent-screen-cursor-hud`**](https://github.com/tarikra1/agent-screen-cursor-hud) | Human-speed cubic-Bezier cursor trajectory planner, click-through Win32 HUD action banner, and glowing click-ring overlay for transparent Computer-Use desktop agents | Python · Win32 UIA · Bezier |
| [**`telegram-user-mcp`**](https://github.com/tarikra1/telegram-user-mcp) | Async Model Context Protocol (MCP) server & CLI for personal Telegram MTProto workflows with zero-lock session pooling | Python · MCP · AsyncIO |
| [**`mcp-stdio-guardian`**](https://github.com/tarikra1/mcp-stdio-guardian) · [**`skillmd-validator`**](https://github.com/tarikra1/skillmd-validator) · [**`ai-media-cost-guard`**](https://github.com/tarikra1/ai-media-cost-guard) · [**`agent-memory-sync`**](https://github.com/tarikra1/agent-memory-sync) · [**`script-humanizer-lint`**](https://github.com/tarikra1/script-humanizer-lint) · [**`tarik-prompt`**](https://github.com/tarikra1/tarik-prompt) | MCP JSON-RPC stdout hygiene, `SKILL.md` schema/secret auditing, pre-flight generative budget gates, cross-PC SQLite sync, and spoken-copy linting | Python · MCP · DevTools |

---

## Maintainer Standards Across Repositories

Every flagship repository ships with:
- **Multi-Version CI Matrix** (`Python 3.10 / 3.11 / 3.12`) via GitHub Actions
- **Automated Tagged Releases** (`.github/workflows/release.yml`) gated on passing `pytest` suites
- **OpenAI Codex Maintainer Contract (`AGENTS.md`)** specifying architectural invariants, cross-platform lazy-import rules, BiDi UTF-8 guarantees, and automated PR review checklists
- **Permissive MIT Licensing** & zero-telemetry local-first execution
