# PRD: Whispr AI — Privacy-First AI Meeting Notepad for macOS

**Version**: 1.1
**Date**: February 18, 2026
**Status**: Draft
**Author**: Product & Engineering

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Core Feature: Bot-Free System Audio Capture](#2-core-feature-bot-free-system-audio-capture)
3. [Core Feature: Pluggable Speech-to-Text](#3-core-feature-pluggable-speech-to-text)
4. [Core Feature: Pluggable AI-Enhanced Note-Taking](#4-core-feature-pluggable-ai-enhanced-note-taking)
5. [Core Feature: Meeting Chat — Ask Your Notes](#5-core-feature-meeting-chat--ask-your-notes)
6. [Core Feature: Templates & Recipes](#6-core-feature-templates--recipes)
7. [Core Feature: Note Organization & Search](#7-core-feature-note-organization--search)
8. [Core Feature: Calendar Integration & Meeting Auto-Detection](#8-core-feature-calendar-integration--meeting-auto-detection)
9. [Core Feature: Settings & Preferences](#9-core-feature-settings--preferences)
10. [System Architecture](#10-system-architecture)
11. [Technical Requirements](#11-technical-requirements)
12. [Known Limitations & Future Considerations](#12-known-limitations--future-considerations)

---

## 1. Product Overview

### 1.1 Vision

Build a **fully local, privacy-by-architecture AI meeting notepad** for macOS — inspired by Granola — where zero data ever leaves the user's MacBook. Transcription and AI enhancement are **pluggable** — ship with Whisper.cpp and Ollama as defaults, but allow the user to swap in any compatible local STT engine or LLM backend. No cloud. No accounts. No subscriptions. No external integrations. Unlimited notes and recordings forever.

### 1.2 Problem Statement

Knowledge workers spend 31 hours per month in meetings (Atlassian). Existing AI note-takers like Granola, Otter.ai, and Fireflies.ai require cloud processing, enforce usage limits behind paywalls, and transmit sensitive meeting audio to third-party servers. Users dealing with confidential conversations — investor calls, HR discussions, legal reviews, medical consultations — need a solution where their data never touches the internet.

### 1.3 Target User

A single power user on macOS who:
- Attends frequent video/audio meetings (Zoom, Google Meet, Teams, Slack, etc.)
- Values absolute privacy — no meeting content should leave their machine
- Already runs or is willing to run a local LLM backend (Ollama, LM Studio, llama.cpp, etc.)
- Wants unlimited, uncapped usage with no subscription
- Is comfortable with a native macOS app and local model management

### 1.4 Design Principles

| Principle | Description |
|---|---|
| **Local-first** | Every byte of audio, transcript, and AI output stays on-device. No telemetry, no analytics, no phoning home. |
| **Zero-config start** | First launch: grant mic + screen audio permissions, pick a STT engine + model, confirm AI backend is running. Done. |
| **Pluggable backends** | STT and AI enhancement are abstracted behind provider protocols. Ship with Whisper.cpp and Ollama as defaults, but users can swap in any compatible engine without app changes. |
| **Human-AI hybrid** | The user drives the notes; AI enhances them. User-typed content is always primary. AI additions are clearly distinguished. |
| **Platform-agnostic capture** | Works with any meeting platform — Zoom, Meet, Teams, WebEx, Slack, Discord, FaceTime, phone calls — because it captures system audio, not app-specific hooks. |
| **Invisible operation** | Lives in the menu bar. No meeting bot. No "recorder has joined." No awkward participant list entries. |

### 1.5 Product Name

**Whispr AI**

---

## 2. Core Feature: Bot-Free System Audio Capture

### 2.1 Overview

The app captures meeting audio directly from the macOS system audio output and microphone input — never by joining a call as a bot participant. This is the foundational capability that everything else builds on.

### 2.2 Audio Sources

| Source | API | Purpose |
|---|---|---|
| **System audio** | `ScreenCaptureKit` (macOS 13+) | Captures all audio the user hears — the remote participants' voices from any meeting platform |
| **Microphone** | `AVAudioEngine` / Core Audio | Captures the user's own voice for inclusion in the transcript |

Both streams are mixed into a single audio buffer for transcription. The user can configure which sources are active (system only, mic only, or both).

### 2.3 Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| AC-01 | Capture system audio output using ScreenCaptureKit without joining any meeting as a participant | P0 |
| AC-02 | Capture microphone input using AVAudioEngine | P0 |
| AC-03 | Mix system audio + mic into a unified audio stream for transcription | P0 |
| AC-04 | Allow user to select which microphone to use (built-in, AirPods, external) | P1 |
| AC-05 | Show a real-time audio level indicator in the menu bar to confirm capture is active | P0 |
| AC-06 | Optionally save raw audio to a local file (WAV/M4A) for later re-processing | P1 |
| AC-07 | Auto-pause capture when system audio is silent for > 60 seconds (configurable) | P2 |
| AC-08 | Handle audio device changes mid-meeting (e.g., switching from speakers to AirPods) gracefully without dropping the session | P1 |

### 2.4 User Flow

```
1. User joins a meeting on any platform (Zoom, Meet, etc.)
2. App detects the meeting (via calendar) OR user manually clicks "Start Recording" in menu bar
3. Menu bar icon turns red/active — audio capture begins
4. System audio + mic streams are captured and piped to Whisper.cpp in real-time
5. User sees a live transcript appearing in the notepad window
6. When the meeting ends (user clicks "Stop" or call disconnects), capture stops
7. Final transcript is generated and AI enhancement begins
```

### 2.5 Permissions Required

- **Screen Recording** permission (for ScreenCaptureKit system audio capture)
- **Microphone** permission (for mic input)
- First-launch onboarding walks the user through granting both

---

## 3. Core Feature: Pluggable Speech-to-Text

### 3.1 Overview

Speech-to-text is abstracted behind a **provider protocol**, allowing the user to choose any compatible local STT engine. The app ships with **Whisper.cpp** as the built-in default — no audio data is ever sent to any server.

### 3.2 STT Provider Architecture

```swift
protocol STTProvider {
    var id: String { get }
    var displayName: String { get }
    var availableModels: [STTModel] { get }

    func transcribe(audioBuffer: AVAudioPCMBuffer) async throws -> [TranscriptSegment]
    func startStreaming(audioStream: AsyncStream<AVAudioPCMBuffer>) -> AsyncStream<TranscriptSegment>
    func isAvailable() async -> Bool
}
```

Any STT engine that conforms to this protocol can be plugged in. The app discovers providers at launch and lists them in Settings.

### 3.3 Built-in Provider: Whisper.cpp

The default provider uses [whisper.cpp](https://github.com/ggerganov/whisper.cpp) — a high-performance C/C++ port of OpenAI's Whisper model, embedded directly in the app binary.

**Model Options:**

| Model | Size | RAM Required | Relative Speed | Best For |
|---|---|---|---|---|
| `tiny.en` | 75 MB | ~1 GB | Fastest | Quick drafts, low-resource machines |
| `base.en` | 142 MB | ~1 GB | Fast | Daily use, good accuracy |
| `small.en` | 466 MB | ~2 GB | Moderate | Better accuracy, reasonable speed |
| `medium.en` | 1.5 GB | ~5 GB | Slow | High accuracy |
| `large-v3` | 3.1 GB | ~10 GB | Slowest | Maximum accuracy, multilingual |

Ships with `base.en` as the default. Users can download additional models from Settings. Models are stored in `~/Library/Application Support/WhisprAI/models/whisper/`.

### 3.4 Compatible Third-Party Providers

Users can configure additional STT providers that run locally. The app supports any engine that exposes a local HTTP API or can be embedded as a library:

| Provider | Type | How It Connects | Notes |
|---|---|---|---|
| **Whisper.cpp** (built-in) | Embedded C library | In-process, no network | Default. Ships with the app. |
| **MLX Whisper** | Local HTTP API | `localhost` configurable port | Apple-optimized Whisper via MLX framework. Fast on Apple Silicon. |
| **Faster Whisper** | Local HTTP API | `localhost` configurable port | CTranslate2-based, significantly faster than vanilla Whisper. |
| **Vosk** | Embedded / HTTP API | In-process or `localhost` | Lightweight offline STT. Lower accuracy but very fast. |
| **Custom** | Local HTTP API | User-configured `localhost:PORT` endpoint | Any engine exposing a compatible transcription endpoint. |

**Third-party provider configuration** is done in Settings → Transcription → Provider. The user specifies:
- Provider name
- Endpoint URL (must be `localhost` / `127.0.0.1`)
- API format (OpenAI-compatible `/v1/audio/transcriptions` or custom)
- Model identifier

### 3.5 Transcription Modes

| Mode | Description | Use Case |
|---|---|---|
| **Real-time streaming** | Process audio in ~30-second chunks as the meeting progresses. Transcript appears live with ~5-10 second delay. | Default — user sees transcript during the meeting |
| **Post-meeting batch** | Buffer all audio, then transcribe after the meeting ends. Higher accuracy since the engine can process longer context. | Slower machines, or when user prefers speed during the call |

User selects their preferred mode in Settings. The app auto-recommends based on detected hardware (Apple Silicon generation, RAM).

### 3.6 Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| ST-01 | Define a `STTProvider` protocol that all speech-to-text engines conform to | P0 |
| ST-02 | Ship Whisper.cpp as the built-in default provider (embedded C library) | P0 |
| ST-03 | Support real-time streaming transcription with < 10 second latency | P0 |
| ST-04 | Support post-meeting batch transcription | P0 |
| ST-05 | Allow user to select STT provider and model in Settings | P0 |
| ST-06 | Support adding third-party local STT providers via localhost HTTP API | P1 |
| ST-07 | Download and manage Whisper models locally (download progress, delete, switch) | P1 |
| ST-08 | Display live transcript in the notepad window during the meeting | P0 |
| ST-09 | Detect language automatically (for multilingual models) | P2 |
| ST-10 | Leverage Apple Silicon Neural Engine / Metal GPU acceleration via whisper.cpp's Core ML backend | P1 |
| ST-11 | Show estimated transcription accuracy and processing speed in the UI | P2 |
| ST-12 | Allow re-transcription of saved audio files with a different provider or model | P1 |
| ST-13 | Validate that third-party provider endpoints are `localhost` only — reject external URLs | P0 |

### 3.5 Speaker Diarization

Basic speaker diarization (distinguishing "Speaker 1" vs "Speaker 2") is handled by analyzing audio channel separation:

- **Mic input** = "You" (the user)
- **System audio** = "Others" (remote participants)

This gives a reliable 2-way split (you vs. everyone else). Multi-speaker diarization among remote participants is a known limitation (see Section 11).

### 3.6 Transcript Format

Each transcript segment is stored as:

```json
{
  "id": "seg_001",
  "start_ms": 12400,
  "end_ms": 17800,
  "speaker": "you",
  "text": "I think we should prioritize the API integration first.",
  "confidence": 0.94
}
```

Segments are linked to timestamps, enabling clickable navigation from enhanced notes back to the original transcript context.

---

## 4. Core Feature: Pluggable AI-Enhanced Note-Taking

### 4.1 Overview

This is the core Granola-inspired workflow: the user types rough notes/keywords during the meeting, and after the meeting ends, a local LLM merges those notes with the full transcript to produce clean, structured, enhanced notes. The user's typed content is always treated as the primary signal — AI additions supplement, never replace.

The AI backend is **pluggable** — ship with Ollama as the default, but support any local LLM server that exposes an OpenAI-compatible chat API on localhost.

### 4.2 How It Works

```
DURING THE MEETING:
┌─────────────────────────────────────┐
│  Notepad Window                     │
│                                     │
│  [Live transcript scrolling...]     │
│                                     │
│  --- Your Notes ---                 │
│  • discussed API timeline           │
│  • budget approved $50k             │
│  • John concerned about security    │
│  • follow up: send SOC2 docs        │
│                                     │
└─────────────────────────────────────┘

AFTER THE MEETING (AI Enhancement):
┌─────────────────────────────────────┐
│  Enhanced Notes                     │
│                                     │
│  ## API Integration Timeline        │
│  • discussed API timeline           │  ← user note (black)
│    The team agreed to a 6-week      │  ← AI addition (gray)
│    sprint starting March 1st.       │
│    Jane will lead backend work.     │
│                                     │
│  ## Budget                          │
│  • budget approved $50k             │  ← user note (black)
│    Approved by CFO for Q2. Covers   │  ← AI addition (gray)
│    infrastructure + 2 contractors.  │
│                                     │
│  ## Security Concerns               │
│  • John concerned about security    │  ← user note (black)
│    Raised questions about data      │  ← AI addition (gray)
│    residency in EU regions and      │
│    requested SOC 2 Type II report.  │
│                                     │
│  ## Action Items                    │
│  • follow up: send SOC2 docs        │  ← user note (black)
│    → Send to John by Friday.        │  ← AI addition (gray)
│    → Jane to draft API spec by 3/5. │
│                                     │
│  [transcript↗] links on each block  │
└─────────────────────────────────────┘
```

### 4.3 AI Provider Architecture

```swift
protocol AIProvider {
    var id: String { get }
    var displayName: String { get }
    var availableModels: [AIModel] { get }

    func enhance(prompt: String, context: MeetingContext) async throws -> AsyncStream<String>
    func chat(messages: [ChatMessage], context: MeetingContext) async throws -> AsyncStream<String>
    func isAvailable() async -> Bool
}
```

Any LLM backend that conforms to this protocol can be plugged in. In practice, any server exposing an **OpenAI-compatible `/v1/chat/completions` endpoint** on localhost works out of the box.

### 4.4 Built-in Provider: Ollama

| Aspect | Detail |
|---|---|
| **Connection** | HTTP API at `http://localhost:11434` (Ollama's default) |
| **Recommended models** | `llama3.1:8b` (fast, good quality), `mistral:7b` (alternative), `llama3.1:70b` (best quality, needs 48GB+ RAM) |
| **Fallback** | If the AI backend is not running, the app shows a clear error with instructions to start it. Enhancement is skipped; raw transcript + user notes are preserved. |
| **Context window** | For long meetings, the transcript is chunked into sections that fit within the model's context window. User notes are included in every chunk as priority context. |

### 4.5 Compatible Third-Party AI Providers

Users can swap in any local LLM server. The app connects to any endpoint serving an OpenAI-compatible chat completions API on localhost:

| Provider | Default Endpoint | Notes |
|---|---|---|
| **Ollama** (built-in default) | `localhost:11434` | Native Ollama API + OpenAI-compatible mode. Ships as default. |
| **LM Studio** | `localhost:1234` | Popular local LLM GUI. Serves OpenAI-compatible API. |
| **llama.cpp server** | `localhost:8080` | Lightweight, CLI-based. `--api-key` optional. |
| **Jan** | `localhost:1337` | Desktop LLM app with OpenAI-compatible API. |
| **LocalAI** | `localhost:8080` | Drop-in OpenAI API replacement. Supports many model formats. |
| **Custom** | User-configured | Any server on `localhost:PORT` with `/v1/chat/completions`. |

**Configuration** in Settings → AI Enhancement → Provider:
- Provider name (display label)
- Endpoint URL (must be `localhost` / `127.0.0.1`)
- Model identifier (e.g., `llama3.1:8b`, `mistral-7b-instruct`)
- API key (optional, for servers that require one locally)
- Context window size (auto-detected if possible, or user-specified)

### 4.6 Enhancement Prompt Strategy

The AI enhancement uses a structured prompt:

```
You are a meeting notes assistant. You have two inputs:
1. USER NOTES: Brief notes the user typed during the meeting (these are HIGH PRIORITY — preserve them exactly)
2. TRANSCRIPT: The full meeting transcript

Your job:
- Use the user's notes as section headers / anchor points
- Expand each note with relevant context from the transcript
- Add an "Action Items" section at the end
- Keep the user's exact wording in bold/black — your additions go in regular weight
- Link each section to the relevant transcript timestamp range
- Be concise. Don't repeat information. Don't editorialize.
```

### 4.7 Visual Distinction

User-typed content and AI-generated content must be **visually distinct**:

| Content Type | Styling |
|---|---|
| User's typed notes | **Bold black text** — always preserved exactly as typed |
| AI-generated additions | Regular gray text — clearly supplementary |
| Transcript links | Small blue `[transcript↗]` links — click to jump to that moment in the raw transcript |

The user can toggle AI additions on/off to see just their original notes.

### 4.8 Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| AE-01 | Define an `AIProvider` protocol that all AI backends conform to | P0 |
| AE-02 | Ship Ollama as the built-in default AI provider | P0 |
| AE-03 | Support any OpenAI-compatible `/v1/chat/completions` endpoint on localhost as an alternative provider | P1 |
| AE-04 | Send structured prompt combining user notes + transcript to the active AI provider for enhancement | P0 |
| AE-05 | Stream AI response tokens in real-time (show enhancement being generated) | P1 |
| AE-06 | Visually distinguish user notes (black/bold) from AI additions (gray/regular) | P0 |
| AE-07 | Add clickable transcript links on each enhanced section | P1 |
| AE-08 | Allow user to toggle AI additions on/off | P1 |
| AE-09 | Allow user to select which AI provider and model to use in Settings | P0 |
| AE-10 | Handle long transcripts by chunking with user notes as priority context | P1 |
| AE-11 | Allow user to re-run enhancement with a different provider, model, or prompt | P1 |
| AE-12 | Show clear error/instructions if the active AI provider is not running | P0 |
| AE-13 | Allow user to manually edit enhanced notes after generation | P0 |
| AE-14 | Validate that AI provider endpoints are `localhost` only — reject external URLs | P0 |

---

## 5. Core Feature: Meeting Chat — Ask Your Notes

### 5.1 Overview

After a meeting (or even during), the user can **chat with their meeting** — asking natural language questions that are answered using the transcript and notes as context. Powered by whatever local AI provider the user has configured.

### 5.2 Chat Modes

| Mode | When | Context | Example |
|---|---|---|---|
| **In-meeting chat** | During an active recording | Transcript up to current point + user notes so far | "What did they say about the deadline?" |
| **Post-meeting chat** | After a meeting is finished | Full transcript + enhanced notes | "Draft a follow-up email to the client" |
| **Cross-meeting chat** | From the search/library view | Multiple selected meetings' transcripts + notes | "What has John said about the budget across all our 1:1s?" |

### 5.3 Implementation

Chat uses the active AI provider's chat endpoint with the meeting context injected as system/context messages:

```
System: You are a helpful assistant with access to the following meeting transcript and notes.
Use this context to answer the user's questions accurately.

[MEETING CONTEXT]
Title: API Integration Planning — Feb 18, 2026
Transcript: ...
User Notes: ...
Enhanced Notes: ...

[USER QUESTION]
What were the main action items?
```

For cross-meeting chat, relevant meetings are selected via embedding-based similarity search (see Section 7) or manual multi-select.

### 5.4 Suggested Questions

After each meeting, the app auto-generates 3-4 contextual starter questions:

- "What were the key decisions made?"
- "What action items were assigned?"
- "Summarize the discussion about [detected topic]"
- "Draft a follow-up email based on this meeting"

These are generated by a quick call to the active AI provider with the transcript summary.

### 5.5 Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| MC-01 | Chat interface accessible from any meeting's note view | P0 |
| MC-02 | In-meeting chat using transcript context up to current point | P1 |
| MC-03 | Post-meeting chat with full transcript + notes as context | P0 |
| MC-04 | Cross-meeting chat with multiple meetings selected as context | P2 |
| MC-05 | Stream chat responses token-by-token from the active AI provider | P1 |
| MC-06 | Auto-generate suggested questions after each meeting | P1 |
| MC-07 | Support common post-meeting tasks: "Draft follow-up email", "List action items", "Write a summary" | P0 |
| MC-08 | Chat history persisted per meeting | P1 |

---

## 6. Core Feature: Templates & Recipes

### 6.1 Overview

**Templates** control how the AI structures the enhanced notes (the output format). **Recipes** are reusable prompt workflows that perform specific tasks on the meeting content — accessible via a `/` command in the chat interface.

### 6.2 Templates

Templates define the structure and style of AI-enhanced notes. Each template is a prompt instruction set stored as a local JSON/Markdown file.

**Built-in Templates:**

| Template | Description | Output Structure |
|---|---|---|
| **Default Meeting Notes** | General-purpose structured summary | Agenda → Discussion → Decisions → Action Items |
| **1:1 Meeting** | Optimized for manager-report 1:1s | Check-in → Topics Discussed → Feedback → Action Items → Next Meeting Agenda |
| **Standup** | Quick daily standup format | Yesterday → Today → Blockers (per person) |
| **Sales Call** | CRM-friendly sales meeting format | Prospect Needs → Product Fit → Objections → Next Steps → Deal Stage |
| **Interview** | Candidate evaluation format | Questions Asked → Candidate Responses → Strengths → Concerns → Recommendation |
| **Brainstorm** | Idea capture and organization | Ideas Generated → Themes → Top 3 Picks → Next Steps |
| **Project Kickoff** | Project initiation format | Goals → Scope → Timeline → Roles → Risks → Action Items |

**Custom Templates**: Users can create their own templates by writing a prompt instruction file. Stored in `~/Library/Application Support/WhisprAI/templates/`.

### 6.3 Recipes

Recipes are **post-processing workflows** — not note formats, but actions you perform on your meeting content. Accessed via the `/` command in the chat interface.

**Built-in Recipes:**

| Recipe | Command | Description |
|---|---|---|
| **Coach Me** | `/coach` | Analyzes how you showed up in the meeting — talk time ratio, question quality, listening patterns, communication style feedback |
| **Write a Brief** | `/brief` | Turns a brainstorm or planning meeting into a structured project brief / mini-PRD |
| **Draft Email** | `/email` | Generates a follow-up email based on meeting content and action items |
| **Extract Action Items** | `/actions` | Pulls out every action item with assignee and deadline |
| **Meeting Scorecard** | `/scorecard` | Rates meeting effectiveness: agenda adherence, participation balance, decision clarity, time management |
| **Prep Next Meeting** | `/prep` | Generates a suggested agenda for the next meeting based on open items and unresolved topics |
| **TLDR** | `/tldr` | One-paragraph summary of the entire meeting |
| **Decision Log** | `/decisions` | Extracts only the decisions made, with context and rationale |

**Custom Recipes**: Users can create custom recipes as prompt files. Each recipe is a Markdown file with:

```markdown
---
name: My Custom Recipe
command: /myrecipe
description: Does something specific with my meeting
---

## Prompt

Analyze the following meeting transcript and notes.
[Your custom instructions here]

Focus on: ...
Output format: ...
```

Stored in `~/Library/Application Support/WhisprAI/recipes/`.

### 6.4 Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| TR-01 | Ship with 7+ built-in note templates | P0 |
| TR-02 | Allow user to select a template before or after a meeting | P0 |
| TR-03 | Allow user to create/edit/delete custom templates | P1 |
| TR-04 | Ship with 8+ built-in recipes | P0 |
| TR-05 | `/` command interface in the chat panel to invoke recipes | P0 |
| TR-06 | Allow user to create/edit/delete custom recipes as Markdown files | P1 |
| TR-07 | Recipe output displayed in the chat panel, with option to copy or append to notes | P0 |
| TR-08 | Remember the user's preferred template per calendar event type (if calendar is connected) | P2 |

---

## 7. Core Feature: Note Organization & Search

### 7.1 Overview

All meeting notes, transcripts, and metadata are stored locally in a SQLite database. The user can organize notes into folders, tag them, and perform full-text search across their entire meeting history.

### 7.2 Storage

| Data | Format | Location |
|---|---|---|
| **Database** | SQLite | `~/Library/Application Support/WhisprAI/data/meetings.db` |
| **Audio files** (optional) | M4A / WAV | `~/Library/Application Support/WhisprAI/audio/` |
| **Whisper models** | GGML | `~/Library/Application Support/WhisprAI/models/whisper/` |
| **Templates** | Markdown | `~/Library/Application Support/WhisprAI/templates/` |
| **Recipes** | Markdown | `~/Library/Application Support/WhisprAI/recipes/` |
| **App preferences** | UserDefaults / plist | Standard macOS preferences |

### 7.3 Data Model

```
Meeting
├── id (UUID)
├── title (String — from calendar event or user-entered)
├── date (DateTime)
├── duration_seconds (Int)
├── calendar_event_id (String? — link to calendar event)
├── participants (String? — from calendar event)
├── folder_id (UUID?)
├── tags ([String])
├── template_id (String — which template was used)
├── user_notes_raw (String — what the user typed during the meeting)
├── transcript (JSON — array of transcript segments)
├── enhanced_notes (String — Markdown output from AI enhancement)
├── ai_model_used (String — e.g., "llama3.1:8b")
├── audio_file_path (String? — path to saved audio, if enabled)
├── chat_history (JSON — array of chat messages)
├── created_at (DateTime)
└── updated_at (DateTime)

Folder
├── id (UUID)
├── name (String)
├── parent_id (UUID? — for nested folders)
└── color (String?)

Tag
├── id (UUID)
└── name (String)
```

### 7.4 Search

| Search Type | Implementation | Description |
|---|---|---|
| **Full-text search** | SQLite FTS5 | Search across titles, user notes, enhanced notes, and transcript text. Instant results. |
| **Tag filter** | SQL query | Filter meetings by one or more tags |
| **Folder browsing** | Tree navigation | Hierarchical folder structure in the sidebar |
| **Date range** | SQL query | Filter by date range, "this week", "last month", etc. |
| **Semantic search** (future) | Local embeddings via AI provider | Find meetings by meaning, not just keywords. Uses the active AI provider's embedding models. |

### 7.5 Views

| View | Description |
|---|---|
| **Timeline** | Chronological list of all meetings, most recent first. Default view. |
| **Folders** | Sidebar folder tree for manual organization |
| **Search results** | Filtered list with highlighted matches |
| **Meeting detail** | Full view: enhanced notes + transcript + chat panel |

### 7.6 Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| NO-01 | Store all data in local SQLite database | P0 |
| NO-02 | Full-text search across all meeting content using FTS5 | P0 |
| NO-03 | Create, rename, delete, and nest folders | P0 |
| NO-04 | Tag meetings with user-defined tags | P1 |
| NO-05 | Timeline view as default home screen | P0 |
| NO-06 | Filter meetings by date range | P1 |
| NO-07 | Export individual meeting notes as Markdown, PDF, or plain text | P1 |
| NO-08 | Bulk export all meetings | P2 |
| NO-09 | Delete meetings with confirmation (also deletes associated audio if saved) | P0 |
| NO-10 | Auto-title meetings from calendar event name or AI-generated summary | P1 |

---

## 8. Core Feature: Calendar Integration & Meeting Auto-Detection

### 8.1 Overview

The app optionally connects to **Apple Calendar** (via EventKit — fully on-device, no network) to:
1. **Auto-detect** when a meeting is about to start and prompt the user
2. **Auto-label** notes with meeting title, participants, and event metadata
3. **Suggest the right template** based on meeting type

No external calendar services are used. If the user syncs Google Calendar or Outlook to Apple Calendar on their Mac, those events are automatically available via EventKit with zero additional configuration or network calls from the app.

Manual start/stop is always available regardless of calendar connection.

### 8.2 Meeting Auto-Detection Flow

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  Calendar says "API Planning" starts at 2:00 PM          │
│                           │                              │
│                           ▼                              │
│  2:00 PM: macOS notification appears                     │
│  ┌──────────────────────────────────┐                    │
│  │ 📋 "API Planning" is starting   │                    │
│  │                                  │                    │
│  │  [Start Recording]  [Skip]       │                    │
│  └──────────────────────────────────┘                    │
│                           │                              │
│              User clicks "Start Recording"               │
│                           │                              │
│                           ▼                              │
│  Audio capture begins. Menu bar icon turns active.       │
│  Note is pre-populated with:                             │
│  - Title: "API Planning"                                 │
│  - Date: Feb 18, 2026 2:00 PM                           │
│  - Participants: John, Jane, Mike (from calendar)        │
│                           │                              │
│                           ▼                              │
│  Meeting ends (user clicks Stop, or calendar event ends  │
│  + audio silence detected for 2 min)                     │
│                           │                              │
│                           ▼                              │
│  AI enhancement runs automatically.                      │
│  Notification: "Notes ready for API Planning"            │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### 8.3 Calendar Source

| Source | Integration Method | Data Accessed | Network? |
|---|---|---|---|
| **Apple Calendar** | EventKit framework (native, on-device) | Event title, start/end time, participants, notes, recurrence | **None** — fully local |

EventKit reads from the local macOS calendar store. If the user has Google Calendar, Outlook, or any other calendar synced to their Mac's Calendar app, those events are accessible to EventKit automatically — no additional APIs or OAuth flows needed from the app.

### 8.4 Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| CI-01 | Manual start/stop recording via menu bar (always available, no calendar needed) | P0 |
| CI-02 | Connect to Apple Calendar via EventKit (fully local, no network) | P1 |
| CI-03 | Show macOS notification when a calendar meeting is about to start with "Start Recording" / "Skip" actions | P1 |
| CI-04 | Auto-populate note title and participants from calendar event | P1 |
| CI-05 | Auto-stop recording when calendar event ends + audio silence detected (configurable) | P2 |
| CI-06 | Post-meeting notification: "Notes ready for [Meeting Title]" — click to open | P1 |
| CI-07 | Allow user to set default template per recurring meeting | P2 |
| CI-08 | Show upcoming meetings in the menu bar dropdown | P1 |
| CI-09 | Detect ad-hoc calls (microphone becomes active outside a scheduled meeting) and offer to start recording | P2 |

---

## 9. Core Feature: Settings & Preferences

### 9.1 Overview

A comprehensive settings panel accessible from the menu bar, modeled on Granola's preferences. All settings are stored locally in macOS UserDefaults / plist. No account or login required.

### 9.2 Settings Categories

#### 9.2.1 General

| Setting | Type | Default | Description |
|---|---|---|---|
| **Launch at login** | Toggle | Off | Start the app automatically when macOS boots |
| **Show in menu bar** | Toggle | On | Display the app icon in the macOS menu bar |
| **Show in Dock** | Toggle | Off | Show/hide the app icon in the Dock |
| **Meeting notifications** | Toggle | On | Show notifications before scheduled meetings |
| **Notification lead time** | Dropdown | 1 minute | How early to notify before a meeting starts (1 min, 2 min, 5 min) |
| **Post-meeting notification** | Toggle | On | Notify when AI-enhanced notes are ready |
| **Default note view** | Dropdown | Enhanced Notes | What to show after a meeting: Enhanced Notes, Raw Transcript, or Side-by-Side |

#### 9.2.2 Audio

| Setting | Type | Default | Description |
|---|---|---|---|
| **Audio source** | Multi-select | System audio + Microphone | Which audio inputs to capture: system audio, microphone, or both |
| **Microphone selection** | Dropdown | System default | Choose which microphone to use (built-in, AirPods, external USB, etc.) |
| **Save audio recordings** | Toggle | Off | Optionally save raw audio files locally for later re-processing |
| **Audio format** | Dropdown | M4A | File format for saved audio (M4A, WAV) |
| **Silence detection** | Toggle | On | Auto-pause capture when audio is silent |
| **Silence threshold** | Slider | 60 seconds | How long silence must last before auto-pausing |
| **Audio level indicator** | Toggle | On | Show real-time audio levels in the menu bar during recording |

#### 9.2.3 Transcription

| Setting | Type | Default | Description |
|---|---|---|---|
| **STT provider** | Dropdown | Whisper.cpp (built-in) | Select the speech-to-text engine |
| **Model** | Dropdown | base.en | Select the transcription model for the active provider |
| **Transcription mode** | Dropdown | Real-time streaming | Real-time streaming or post-meeting batch |
| **Language** | Dropdown | English | Primary transcription language |
| **Auto-detect language** | Toggle | Off | Automatically detect and switch language mid-meeting (multilingual models only) |
| **Custom vocabulary** | Text list | Empty | Add company-specific terms, names, acronyms, and jargon to improve transcription accuracy. One term per line. |
| **Hardware acceleration** | Dropdown | Auto | Core ML (Neural Engine), Metal (GPU), or CPU-only. Auto selects the fastest available. |
| **Add third-party provider** | Button | — | Configure a custom local STT endpoint (name, localhost URL, API format) |
| **Manage models** | Button | — | Download, delete, and switch between available models |

#### 9.2.4 AI Enhancement

| Setting | Type | Default | Description |
|---|---|---|---|
| **AI provider** | Dropdown | Ollama | Select the AI backend for note enhancement and chat |
| **Model** | Dropdown | llama3.1:8b | Select the LLM for the active provider |
| **Auto-enhance after meeting** | Toggle | On | Automatically run AI enhancement when a recording ends |
| **Enhancement style** | Dropdown | Balanced | Concise (shorter, just key points), Balanced (default), Detailed (comprehensive expansion) |
| **Include action items** | Toggle | On | Always extract and append action items section |
| **Show AI additions** | Toggle | On | Display AI-generated content in the enhanced notes (toggle off to see only your typed notes) |
| **Context window size** | Number | Auto | Override the model's context window size (auto-detected by default) |
| **Add third-party provider** | Button | — | Configure a custom local AI endpoint (name, localhost URL, model ID, optional API key) |

#### 9.2.5 Templates & Recipes

| Setting | Type | Default | Description |
|---|---|---|---|
| **Default template** | Dropdown | Default Meeting Notes | Template used when no specific template is selected |
| **Auto-select template** | Toggle | Off | Automatically pick a template based on calendar event title keywords (e.g., "1:1" → 1:1 template, "standup" → Standup template) |
| **Template directory** | Path | `~/Library/.../templates/` | Where custom templates are stored |
| **Recipe directory** | Path | `~/Library/.../recipes/` | Where custom recipes are stored |
| **Open templates folder** | Button | — | Open the templates directory in Finder for editing |
| **Open recipes folder** | Button | — | Open the recipes directory in Finder for editing |

#### 9.2.6 Calendar

| Setting | Type | Default | Description |
|---|---|---|---|
| **Calendar integration** | Toggle | Off | Connect to Apple Calendar via EventKit |
| **Calendars to watch** | Multi-select | All | Select which calendars to monitor for meetings |
| **Minimum attendees** | Number | 2 | Only notify for meetings with at least N attendees |
| **Ignore all-day events** | Toggle | On | Don't treat all-day calendar events as meetings |
| **Auto-detect ad-hoc calls** | Toggle | Off | Detect when mic activates outside scheduled meetings and offer to record |

#### 9.2.7 Storage & Data

| Setting | Type | Default | Description |
|---|---|---|---|
| **Data directory** | Path | `~/Library/.../WhisprAI/` | Where all app data is stored |
| **Storage usage** | Display | — | Show total disk usage: database, audio files, models |
| **Export all notes** | Button | — | Bulk export all meetings as Markdown / JSON |
| **Clear all data** | Button (destructive) | — | Delete all meetings, transcripts, and notes (with confirmation) |
| **Backup data** | Button | — | Copy the entire data directory to a user-chosen location |

#### 9.2.8 Appearance

| Setting | Type | Default | Description |
|---|---|---|---|
| **Theme** | Dropdown | System | Light, Dark, or follow macOS system setting |
| **Font size** | Slider | Medium | Note and transcript text size |
| **Transcript font** | Dropdown | Monospace | Font style for raw transcript view |
| **Note editor font** | Dropdown | System (SF Pro) | Font style for the note editing view |

#### 9.2.9 Keyboard Shortcuts

| Setting | Type | Default | Description |
|---|---|---|---|
| **Start/stop recording** | Hotkey | `⌘⇧R` | Global hotkey to toggle recording |
| **Open notepad** | Hotkey | `⌘⇧N` | Global hotkey to open/focus the notepad window |
| **New meeting** | Hotkey | `⌘N` | Start a new empty meeting note |
| **Search** | Hotkey | `⌘⇧F` | Open the global search panel |
| **Toggle transcript** | Hotkey | `⌘T` | Show/hide the raw transcript in the note view |

### 9.3 Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| SE-01 | Settings panel accessible from menu bar icon → Preferences | P0 |
| SE-02 | All settings stored locally in UserDefaults / plist (no account needed) | P0 |
| SE-03 | Audio source and microphone selection with live preview | P0 |
| SE-04 | STT provider selection with model management (download, delete, switch) | P0 |
| SE-05 | AI provider selection with model picker and endpoint configuration | P0 |
| SE-06 | Custom vocabulary editor (add/remove terms) | P1 |
| SE-07 | Template and recipe directory management | P1 |
| SE-08 | Calendar integration configuration (which calendars, minimum attendees) | P1 |
| SE-09 | Configurable keyboard shortcuts for all primary actions | P1 |
| SE-10 | Storage usage display and data management (export, backup, clear) | P1 |
| SE-11 | Theme and font customization | P2 |
| SE-12 | First-launch setup wizard: permissions → STT provider → AI provider → optional calendar | P0 |

---

## 10. System Architecture

### 10.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     macOS App (Swift/SwiftUI)             │
│                                                          │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐   │
│  │  Menu Bar   │  │  Notepad     │  │  Settings     │   │
│  │  Controller │  │  Window      │  │  Window       │   │
│  └──────┬──────┘  └──────┬───────┘  └───────────────┘   │
│         │                │                               │
│  ┌──────▼────────────────▼───────────────────────────┐   │
│  │              Core Services Layer                  │   │
│  │                                                   │   │
│  │  ┌──────────────┐  ┌──────────────────────────┐   │   │
│  │  │ Audio Capture │  │ Calendar Manager         │   │   │
│  │  │ Service       │  │ (EventKit — local only)  │   │   │
│  │  └──────┬───────┘  └──────────────────────────┘   │   │
│  │         │                                         │   │
│  │  ┌──────▼────────────────┐ ┌──────────────────┐   │   │
│  │  │  STT Provider         │ │ AI Provider      │   │   │
│  │  │  Protocol             │ │ Protocol         │   │   │
│  │  │  ┌─────────────────┐  │ │ ┌──────────────┐ │   │   │
│  │  │  │ Whisper.cpp     │  │ │ │ Ollama       │ │   │   │
│  │  │  │ (default)       │  │ │ │ (default)    │ │   │   │
│  │  │  ├─────────────────┤  │ │ ├──────────────┤ │   │   │
│  │  │  │ MLX Whisper     │  │ │ │ LM Studio    │ │   │   │
│  │  │  ├─────────────────┤  │ │ ├──────────────┤ │   │   │
│  │  │  │ Faster Whisper  │  │ │ │ llama.cpp    │ │   │   │
│  │  │  ├─────────────────┤  │ │ ├──────────────┤ │   │   │
│  │  │  │ Custom (HTTP)   │  │ │ │ Custom (HTTP)│ │   │   │
│  │  │  └─────────────────┘  │ │ └──────────────┘ │   │   │
│  │  └───────────────────────┘ └──────────────────┘   │   │
│  │         │                          │              │   │
│  │  ┌──────▼──────────────────────────▼──────────┐   │   │
│  │  │           SQLite Data Store                │   │   │
│  │  │  (meetings, transcripts, notes, FTS)       │   │   │
│  │  └────────────────────────────────────────────┘   │   │
│  └───────────────────────────────────────────────────┘   │
│                                                          │
└──────────────────────────────────────────────────────────┘
         │                              │
         ▼                              ▼
  ┌──────────────┐              ┌──────────────┐
  │ STT Engine   │              │ LLM Server   │
  │ (whisper.cpp │              │ (Ollama,     │
  │  or custom)  │              │  LM Studio,  │
  │              │              │  or custom)  │
  └──────────────┘              └──────────────┘

  ─── ALL LOCAL. ZERO OUTBOUND NETWORK. ───
```

### 10.2 Data Flow — Recording a Meeting

```
Microphone ──┐
             ├──► Audio Mixer ──► STT Provider ──► Transcript Segments
System Audio ─┘        │         (Whisper.cpp       │
                       │          or custom)         ▼
                       ▼                      SQLite (segments)
                 Optional: save                      │
                 audio to disk                       │
                                                     │
                                  User Notes ────────┤
                                                     │
                                                     ▼
                                             AI Provider
                                             (Ollama or custom)
                                                     │
                                                     ▼
                                            Enhanced Notes (Markdown)
                                                     │
                                                     ▼
                                              SQLite (final)
```

### 10.3 Network Policy

| Connection | Allowed? | Purpose |
|---|---|---|
| `localhost:*` (STT provider) | Yes | Speech-to-text (Whisper.cpp is in-process; others use localhost HTTP) |
| `localhost:*` (AI provider) | Yes | AI enhancement and chat (Ollama, LM Studio, etc.) |
| Apple Calendar (EventKit) | Local | On-device calendar access via macOS framework — no network |
| Everything else | **Blocked** | No telemetry, no analytics, no cloud sync, no updates check, no external APIs |

The app makes **zero outbound network requests**. Period. All connections are to `localhost` or in-process. Even calendar access is a local macOS framework call.

### 10.4 Process Management

| Process | Lifecycle |
|---|---|
| **Whisper.cpp** (default STT) | Embedded as a C library within the app binary. Runs in-process on a background thread. No separate process to manage. |
| **Custom STT providers** | External processes managed by the user. The app checks the configured localhost endpoint on launch. If down, shows a non-blocking warning. |
| **Ollama** (default AI) | External process managed by the user. The app checks `localhost:11434/api/tags` on launch to verify availability. If down, shows a non-blocking warning with a "Start Ollama" button (launches Ollama.app). |
| **Custom AI providers** | External processes managed by the user. The app checks the configured localhost endpoint on launch. If down, shows a non-blocking warning. |

---

## 11. Technical Requirements

### 11.1 Development Stack

| Component | Technology |
|---|---|
| **Language** | Swift 5.9+ |
| **UI Framework** | SwiftUI (macOS 14+) |
| **Audio Capture** | ScreenCaptureKit (system audio), AVAudioEngine (microphone) |
| **Speech-to-Text** | Pluggable `STTProvider` protocol. Default: whisper.cpp (C library, Swift bridging header) |
| **AI / LLM** | Pluggable `AIProvider` protocol. Default: Ollama HTTP API (`localhost:11434`). Supports any OpenAI-compatible localhost endpoint. |
| **Database** | SQLite with FTS5 (via GRDB.swift) |
| **Calendar** | EventKit (Apple Calendar — fully local) |
| **Notifications** | UserNotifications framework |
| **Build System** | Xcode 15+ / Swift Package Manager |

### 11.2 Minimum System Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| **macOS** | 14.0 (Sonoma) | 15.0 (Sequoia) |
| **Chip** | Apple M1 | Apple M2 Pro or later |
| **RAM** | 8 GB | 16 GB+ |
| **Disk** | 2 GB free (app + base model) | 10 GB+ (for larger models + audio storage) |
| **AI backend** | At least one local LLM server (Ollama, LM Studio, etc.) installed and running | Ollama (latest version) |

### 11.3 App Distribution

| Method | Description |
|---|---|
| **Primary** | Direct `.app` bundle download (notarized and signed with a Developer ID) |
| **Alternative** | Homebrew cask (`brew install --cask whispr-ai`) |
| **Not planned** | Mac App Store (sandboxing restrictions conflict with ScreenCaptureKit and localhost access) |

### 11.4 Entitlements & Permissions

```xml
<key>com.apple.security.device.audio-input</key>        <!-- Microphone -->
<true/>
<key>com.apple.security.screen-capture</key>             <!-- System audio via ScreenCaptureKit -->
<true/>
<key>com.apple.security.personal-information.calendars</key> <!-- EventKit (local calendar) -->
<true/>
<key>com.apple.security.network.client</key>             <!-- localhost only: STT + AI providers -->
<true/>
```

---

## 12. Known Limitations & Future Considerations

### 12.1 Current Limitations

| Limitation | Detail | Mitigation |
|---|---|---|
| **No multi-speaker diarization among remote participants** | System audio captures all remote voices as one stream. Cannot distinguish "Speaker A" from "Speaker B" among remote participants. | 2-way split (you vs. others) is reliable. Full diarization could be added later via pyannote.audio or whisper-diarize. |
| **AI backend must be running separately** | The app does not bundle or auto-start Ollama / LM Studio / etc. User must install and run their preferred AI backend. | First-launch onboarding checks for AI backend and provides install instructions. "Start Ollama" button in the app for the default provider. |
| **Transcription quality depends on hardware** | Real-time transcription with `large-v3` model may be too slow on M1 MacBook Air with 8GB RAM. | Auto-recommend model size based on detected hardware. Allow fallback to post-meeting batch mode. |
| **No mobile app** | macOS only. No iOS/Android companion. | Out of scope — single-user, single-machine by design. |
| **No cloud backup** | All data is local-only. If the MacBook is lost, data is gone. | User is responsible for backing up `~/Library/Application Support/WhisprAI/` via Time Machine or other backup. Settings → Storage → Backup provides a one-click local backup. |
| **No external integrations** | No Slack, Notion, CRM, or cloud service integrations. Export to Markdown/PDF is the only way to get notes out. | By design — keeps the app fully local. User can copy/paste or export notes manually. |

### 12.2 Future Considerations (Out of Scope for v1)

| Feature | Description |
|---|---|
| **Semantic search** | Use local embedding models to enable "search by meaning" across all meetings |
| **Multi-speaker diarization** | Integrate a local diarization model to distinguish individual remote speakers |
| **Auto-record phone calls** | Capture audio from phone calls via iPhone Mirroring or Continuity |
| **Local backup/export** | Automated local backup to a user-specified directory or encrypted archive |
| **Keyboard shortcuts** | Global hotkeys for start/stop recording, open notepad, etc. |
| **Widgets** | macOS desktop widget showing upcoming meetings and recent notes |
| **Whisper fine-tuning** | Allow users to fine-tune Whisper on their own voice for improved accuracy |

---

## Appendix A: Glossary

| Term | Definition |
|---|---|
| **Whisper.cpp** | A C/C++ port of OpenAI's Whisper speech-to-text model, optimized for local/edge deployment. Default STT provider. |
| **Ollama** | A local LLM runtime for macOS/Linux that serves models via a localhost HTTP API. Default AI provider. |
| **LM Studio** | A desktop application for running local LLMs with an OpenAI-compatible API. Compatible AI provider. |
| **STT Provider** | Any speech-to-text engine conforming to the `STTProvider` protocol — either embedded or via localhost HTTP. |
| **AI Provider** | Any LLM backend conforming to the `AIProvider` protocol — typically via OpenAI-compatible localhost HTTP API. |
| **ScreenCaptureKit** | macOS framework (13+) that allows capturing screen content and system audio |
| **EventKit** | macOS/iOS framework for accessing calendar and reminder data (fully local, no network) |
| **FTS5** | SQLite's full-text search extension, enabling fast keyword search across text columns |
| **Diarization** | The process of identifying and separating individual speakers in an audio recording |
| **Recipe** | A reusable prompt workflow that performs a specific task on meeting content |
| **Template** | A structured format definition that controls how AI-enhanced notes are organized |
| **Custom Vocabulary** | User-defined list of domain-specific terms, acronyms, and names that improve transcription accuracy |

---

## Appendix B: User Stories

| ID | As a... | I want to... | So that... |
|---|---|---|---|
| US-01 | User | Click one button to start recording my current meeting | I can capture audio without any setup per meeting |
| US-02 | User | See a live transcript during the meeting | I can follow along and verify what's being captured |
| US-03 | User | Type quick notes during the meeting and have AI expand them | I get comprehensive notes without losing focus on the conversation |
| US-04 | User | Ask questions about what was discussed | I can quickly find specific information without reading the full transcript |
| US-05 | User | Search across all my past meetings | I can find that one thing someone said three weeks ago |
| US-06 | User | Get a notification when my calendar meeting starts | I never forget to start recording |
| US-07 | User | Run a coaching recipe on my meeting | I can improve my communication skills over time |
| US-08 | User | Know that none of my meeting data leaves my laptop | I can use this in confidential settings without worry |
| US-09 | User | Create my own note templates | I can match the format my team expects |
| US-10 | User | Export my meeting notes as Markdown | I can share them via email or paste into other tools |
| US-11 | User | Switch from Whisper.cpp to a faster STT engine | I can optimize for my specific hardware and accuracy needs |
| US-12 | User | Use LM Studio instead of Ollama for AI enhancement | I can use whichever local LLM runtime I prefer |
| US-13 | User | Add my company's jargon to a custom vocabulary list | The transcription correctly captures domain-specific terms |
| US-14 | User | Configure all settings without creating any account | I have full control with zero cloud dependency |
