# WhimperFlow — Design Document

A faithful, fully local reproduction of **Wispr Flow** for macOS: hold a key, speak,
and polished text appears in whatever app you're using. No cloud calls, no bundled
AI models, and every line of app logic is **deterministic** — same input, same output,
always.

## 1. Research summary

Wispr Flow (wisprflow.ai) is a system-wide dictation utility whose defining traits are:

- **Works in every app** — text lands at the cursor of the frontmost application
  (Slack, Mail, VS Code, browsers…), not in its own window.
- **Push-to-talk UX** — hold a key (default `fn`), speak, release; a small floating
  HUD shows recording state. A toggle mode allows hands-free dictation.
- **"Polished" output** — filler words removed, punctuation and capitalization
  applied, numbers formatted, so rambled speech reads like written prose.
- **Personal dictionary** — user-taught words/names are both *recognized* better and
  *spelled* correctly on output.
- **Snippets** — spoken trigger phrases expand to canned text (signatures, addresses).
- **Per-app awareness** — different formatting styles per target app (casual for chat,
  code-friendly for editors).
- **Command phrases** — "scratch that", "new paragraph", etc.
- **History & stats** — past dictations, words dictated, estimated time saved.
- Marketed accuracy ≈97–99% on clean audio (i.e., modern on-device engines are in
  the same league).

## 2. The determinism constraint

Speech → text requires a recognition engine; there is no such thing as a high-accuracy
model-free recognizer. Per the agreed architecture decision:

- **Recognition** (since 2026-10-29, PARAKEET_PLAN.md): **Parakeet TDT 0.6B v2** on
  Will's own Jarvis server, reached only over Tailscale (`jarvis-dictate`, 5.4% processed
  WER vs Apple's 11.5% on the eval set). macOS's **on-device** Speech framework
  (`requiresOnDeviceRecognition = true`) is the per-chunk fallback, or the only engine
  when chosen in Settings. We ship no model and nothing goes to the cloud; both engines
  are treated as sensors, like the camera.
- **Everything WhimperFlow itself does is deterministic**: the entire
  transcript-processing pipeline is pure functions over strings driven by
  user-editable rule tables. No sampling, no randomness, no network. The unit-test
  suite pins the behavior.
- Recognition *biasing* is also deterministic configuration: dictionary terms are fed
  to Apple's engine via `SFSpeechRecognitionRequest.contextualStrings` (≤100 phrases).
  Parakeet gets none: its hotwords were measured useless-to-harmful (RESULTS.md,
  2026-10-29), so its mis-hears are dictionary entries instead.

### Engine (server path)

```
hotkey down → /health (warms TLS) · AudioCaptureEngine tap → ChunkedDictation
  MonoResampler (AudioSupport): average channels, then 16 kHz mono; every sample kept
  ChunkPlanner (Kit): cut once ≥ 4 s at the first 0.3 s pause, or at 8 s at the
    quietest moment of the last 3 s; chunks with < 0.1 s of speech are never sent
  each closed chunk → ServerBackend (WAV POST, 4 s + 0.15 s/s timeout)
                      └ on failure → AppleBackend (SFSpeechURLRecognitionRequest on the
                        chunk), and the rest of this dictation skips the server
hotkey up → last chunk only → ChunkJoiner → TranscriptProcessor (once, so voice
  functions can span chunks) → inject
both engines fail a chunk → whatever was recognised is typed, the whole recording is
  saved to Application Support/WhimperFlow/Unsent and transcribed into History when
  the server is back
```

`EngineMonitor` drives the menu-bar dot (green server, amber Apple only, red none) from
`/health` at launch, on wake, on network change, every 60 s and per dictation. The
Apple-only engine is the old streaming `SpeechService` with live partials; the custom
language model is compiled only for it (the file-based fallback ignores custom models).

## 3. Architecture

Two SwiftPM targets plus a test target. Kit is AppKit-free and 100% unit-testable.

```
┌────────────────────────────  WhimperFlow (executable, AppKit/SwiftUI)  ─────┐
│ AppDelegate / StatusBarController      MainWindow: Home · History · Words · │
│ HotkeyMonitor (CGEventTap)               Snippets · Style · Settings        │
│ AudioCaptureEngine (AVAudioEngine)     HUDPanel (floating NSPanel)         │
│ ChunkedDictation → Server/AppleBackend EngineMonitor (menu-bar dot)        │
│ SpeechService (Apple-only, streaming)  PermissionsManager                  │
│ TextInjector (pasteboard / CGEvent)    SoundCues                           │
│                 DictationController (orchestrator, state machine)          │
└──────────────────────────────────┬─────────────────────────────────────────┘
                                   │ depends on
┌──────────────────────────────────▼──────────  WhimperFlowKit (pure logic) ─┐
│ FlowSettings (Codable) + SettingsStore (JSON persistence, observable)     │
│ TranscriptProcessor pipeline:                                             │
│   Tokenizer → FunctionSegmenter (inline voice-function spans) → per       │
│   segment: FillerRemover → SpokenPunctuation → DictionaryReplacer →       │
│   SnippetExpander → NumberNormalizer → CaseFormatter (normal/casual/code) │
│   → Joiner (smart spacing)                                                │
│ AppProfiles (bundle-id → formatting mode)                                 │
│ HistoryStore (JSONL) + DictationStats                                     │
└───────────────────────────────────────────────────────────────────────────┘
```

### Dictation data flow

1. `HotkeyMonitor` sees the configured key go down → `DictationController.begin()`.
2. `AudioCaptureEngine` starts an `AVAudioEngine` input tap → PCM buffers flow to
   both `SpeechService` (recognition) and the HUD (RMS level → waveform).
3. `SpeechService` streams partial transcripts (shown live in the HUD). On-device
   only; `contextualStrings` seeded from the dictionary + snippet triggers.
   Sessions auto-restart at ~50 s of audio so hands-free mode can run indefinitely
   (results are stitched).
4. Key released → final transcript → `TranscriptProcessor.process(raw, context)`
   where context = frontmost app's formatting mode + tail of previously injected
   text (for spacing/capitalization continuity).
5. `TextInjector` places the text at the cursor: pasteboard + synthetic ⌘V with
   clipboard save/restore (long text), or `CGEventKeyboardSetUnicodeString` typing
   (short text / "type" mode). "Scratch that" deletes the last injected block with
   an exact count of backspace events.
6. `HistoryStore` records the utterance (app, duration, raw & processed text).

### Pipeline stages (all pure, all table-driven)

| Stage | Behavior |
|---|---|
| CommandInterpreter | Whole-utterance commands: "scratch that", "undo that", "new line", "new paragraph" as standalone phrases → edit ops, not text. |
| FunctionSegmenter | Inline **voice functions**: `flow spell/quote/literal/code/caps/symbols … flow stop` open a span that transcribes the enclosed speech differently (join letters, wrap in quotes, verbatim, force code/caps, operator soup). The trigger word (`flow`, configurable) is only special immediately before a function name, so it stays usable as ordinary text; doubling it escapes to the literal word; a span auto-closes at the end of the utterance. The close is `stop` (the recognizer mis-hears "end" as "and", which stays usable as content). Splits the token stream into per-segment sub-pipelines. |
| FillerRemover | Removes configurable fillers (`um`, `uh`, `erm`, `you know`…) with word-boundary matching; never inside quoted/literal mode. |
| SpokenPunctuation | "comma" → `,`, "period"/"full stop" → `.`, "new line", "open quote", "ellipsis", "at sign", 40+ mappings; only when enabled. |
| DictionaryReplacer | User pairs (`jira` → `Jira`, `k eight s` → `k8s`), longest-match-first, optional case-sensitivity. |
| SnippetExpander | Trigger phrase (e.g. "insert my signature") → stored expansion. |
| NumberNormalizer | `twenty five dollars` → `$25`, `fifty percent` → `50%`, ordinals, `x dollars and y cents`; the OS engine already digitizes most bare numbers. |
| CaseFormatter | Modes: **normal** (sentence caps, standalone `i` → `I`), **casual** (no auto-caps for chat apps), **code** ("camel case foo bar" → `fooBar`, snake/kebab/pascal/all-caps phrase operators), **literal** (verbatim). |
| Joiner | Smart spacing against preceding text: no space after `(`/newline/start, none before punctuation, collapses doubles, sentence-caps after terminal punctuation of previous injection. |

### Determinism guarantees

- No `Date()`/randomness inside the pipeline (timestamps only in history records).
- Rule tables are ordered; replacement passes are longest-match-first, left-to-right.
- Locale-stable lowercase/uppercase transforms.
- The entire pipeline is exercised by golden unit tests (`swift test`).

## 4. Permissions & app lifecycle

| Permission | Used for | API |
|---|---|---|
| Microphone | audio capture | TCC prompt on first `AVAudioEngine` start |
| Speech Recognition | `SFSpeechRecognizer` | `SFSpeechRecognizer.requestAuthorization` |
| Accessibility | global hotkey tap + synthetic keystrokes | `AXIsProcessTrustedWithOptions` |

The app is a menu-bar-only agent (`LSUIElement = YES`), with an onboarding pane
showing live permission status and deep links into System Settings. Built as a real
`.app` bundle (TCC requires one) via `make app`; ad-hoc codesigned with a stable
bundle id `com.whimperflow.app`.

## 5. Feature list (superset of the brief)

Beyond the Wispr Flow core: toggle (hands-free) mode with auto-stop on silence,
Esc-to-cancel, live partial transcript in the HUD, per-app enable/disable and
formatting profiles, code mode for editors/terminals, spoken-punctuation engine,
number/currency normalization, inline voice functions (spell/quote/literal/
code/caps/symbols spans), "scratch that", snippet library, dictionary
import/export, dictation history with search + copy + stats (words, WPM, estimated
time saved vs 45 WPM typing), sound cues, mic device picker, on-device locale picker
showing which languages support offline recognition, launch-at-login, and a
first-run onboarding checklist.

## 6. Testing

- `WhimperFlowKitTests` (Swift Testing): golden tests per pipeline stage plus
  end-to-end `process()` scenarios per mode, settings JSON roundtrip, history stats.
- App-layer services are kept thin and isolated behind protocols; the orchestrator's
  state machine logic lives in Kit where it is testable.

## 7. Build

- Swift 6.1, SwiftPM only (no Xcode project), macOS 14+ deployment.
- `make app` → release build → assembles `WhimperFlow.app` (Info.plist with usage
  descriptions, `LSUIElement`, build number + date for Settings → About) → signs with the
  stable `WhimperFlow Dev` identity (`make signing-identity` once).
- `make install` → the above, quits the running copy, replaces
  `/Applications/WhimperFlow.app`, relaunches. The app registers itself as a login item
  (on by default since 1.1.0).
- `make test` → unit tests. `make run` → build & launch.
- `WhimperFlow.app/Contents/MacOS/WhimperFlow --selftest <clip> [--server <url>]` plays
  a recording through the real server/fallback path and prints the result.

## UI (redesigned 2026-10-29)

Will's pain points were setup/permissions and teaching it words (PRODUCT.md). One window (menu-bar app only, never
in the Dock: Will, 2026-10-29) replaces the separate Settings and History windows:

- **Home**: status line (green Parakeet / amber Apple / red none, or "Almost ready"), a numbered setup
  checklist with one button per missing item (asked one at a time when clicked, never a burst at launch), a
  try-it box, the last six dictations with Copy and **Fix a word…**, and a 7-day words line.
- **Fix a word** (`TeachWordSheet`): click the misheard words in the dictation, type the spelling, see the
  sentence re-run through `TranscriptProcessor` before saving (`FlowSettings.teach`, which updates an entry
  with the same pattern instead of duplicating). Also from History rows and the menu bar ("Fix a Word in It…").
- **Words**: one-line add, search, inline edit, exact-case in the context menu, import/export in the toolbar.
- **Snippets**: list + editor. **Style**: default style, cleanup, per-app, voice functions.
  **Settings**: General / Engine / Permissions / About.
- The app now installs a main menu (Edit menu), without which ⌘C/⌘V/⌘A never worked in its text fields.
- `WhimperFlow --snapshot <dir> [--appearance dark|light]` renders every page to PNG for layout checks.

## Misheard-word fixer and spoken shortcuts (2026-10-29)

- **Fixer**: after each server chunk, `POST /correct {text, vocab}`. Qwen2.5 1.5B on the Jarvis server proposes a
  corrected sentence; the server keeps only swaps of ≤3 words into the vocabulary (`FlowSettings.correctionVocabulary`
  = Words → Terms you use + the dictionary's spellings), so it can't reword anything. Timeout 1.5 s + 0.06 s/word;
  slow or failing leaves the chunk as heard. The pop-up shows "reaper → repo" for 1.8 s; History keeps the heard text.
  Terms start from `TermMiner.starter` + jargon mined from History. Eval (34 clips, chunked, over Tailscale):
  5.4 → 5.3% processed WER, raw 6.7 → 5.3%, no wrong changes; p90 wait after release 0.47 → 0.96 s.
  Live with Will's 55 terms it swapped "margin" → README and "trunk" → repo, so the server also requires the two
  to sound alike (same first sound, similar consonant skeleton): re-run 5.4% processed, raw 6.7 → 5.7%, no wrong
  changes; model ~0.5–0.8 s per chunk, p90 wait after release 0.34 → 1.08 s live.
  `whimpereval --backend server --correct` measures it. Off switch: Settings → Engine.
- **Spoken shortcuts** (`SpokenShortcuts`): "quote unquote X" / "quote on quote X" quote X to the next punctuation;
  "quote X unquote|end quote" quote X; 3+ single letters join (Parakeet already joins them itself).
- **⌃⌥V** types the last dictation again (Carbon hotkey, waits for the modifiers to come up).
