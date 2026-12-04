# Technical Notes

Details for developers. For a plain-language overview, read the [Specification](Specification).

## Goal and constraints

winny is a background macOS daemon written in Rust. Option+A activates it. It transcribes speech on-device, sends the text to a large language model (LLM) endpoint with tool schemas, and runs the selected local actions.

| Constraint | Target |
|---|---|
| Memory | Under 10 MB RAM (not yet measured) |
| Idle cost | 0% CPU and GPU while hidden |
| Focus | Showing the HUD (the floating overlay pill) never takes focus from the active app |
| Privacy | Speech recognition stays on-device |
| Safety | Only typed, scoped tools; no arbitrary shell execution |

The transcript, and any clipboard or selection text a tool returns, leaves the device when the LLM endpoint is remote.

## State machine

| State | HUD | Behavior | Next |
|---|---|---|---|
| Idle | Hidden | Accessory app; the event loop sleeps | Listening on Option+A |
| Listening | 72x72, waves follow microphone level | `AVAudioEngine` captures audio; `SFSpeechRecognizer` transcribes | Thinking after about 750 ms of silence |
| Thinking | Pulse or spinner | HTTP request to the LLM with transcript and tool schemas | Executing on a tool call; Done on a final answer |
| Executing | Pulse or spinner | The dispatcher runs the matched tools | Thinking with the tool results |
| Done | Checkmark and chime | Brief confirmation | Idle |

Esc cancels from any active state. The following behaviors are proposed additions to the original plan:

- A failure shows an error state, then returns to Idle.
- Listening without speech times out.

## LLM and tools

**The tool list is not final.** The tools below are a first version and will be updated later. They can be changed, replaced or extended, so do not treat this list as the complete or permanent set. The stable part is the `Tool` trait and its rules: each tool is typed, narrowly scoped and runs no arbitrary shell input.

Each tool implements one `Tool` trait: `name`, `description`, `parameters_schema`, `execute`. Adding a tool does not change the dispatcher (Open/Closed principle).

| Tool | Action | Guard |
|---|---|---|
| `get_clipboard`, `set_clipboard` | Read or write clipboard text (`arboard`) | Size cap |
| Selection copy and paste | Synthetic Cmd+C and Cmd+V (`enigo`) | Accessibility permission; frontmost-app check |
| `open_url` | Open a URL (`open`) | `http` and `https` only |
| `spotify_control` | Playback control (`osascript`) | Enumerated actions; fixed scripts |

The model performs text transformations such as translation itself.

**Prompt injection:** clipboard and selection text is untrusted. It can instruct the model to call tools, for example to leak data through a URL passed to `open_url`. The scheme allowlist does not stop that leak. The mitigation is an open question.

The first release targets the OpenAI-compatible format. The Anthropic adapter follows later (YAGNI: one wire format until the loop works).

## Configuration

The file holds API endpoint, model name, API key and hotkey. A minimal loader is needed as soon as the LLM request exists, because a bundled app does not inherit shell environment variables. Storing the key in the file is the proposed simple option; the macOS Keychain is the safer alternative.

## Packaging and permissions

macOS requires a `.app` bundle with usage descriptions for microphone and speech access.

| Permission | Needed for |
|---|---|
| Microphone (`NSMicrophoneUsageDescription`) | Audio capture |
| Speech Recognition (`NSSpeechRecognitionUsageDescription`) | `SFSpeechRecognizer` |
| Accessibility | Synthetic key events |
| Automation (`NSAppleEventsUsageDescription`) | Controlling Spotify |

Ad-hoc signatures change between builds, so macOS may ask for permissions again after a rebuild.

## Risks and open questions

| Item | Detail | Status |
|---|---|---|
| Focus stealing | winit 0.30.13 `set_visible(true)` calls `makeKeyAndOrderFront` | Confirmed in source; needs a prototype |
| Transparency | softbuffer 0.4.8 on macOS presents with `NoneSkipFirst` and discards alpha | Confirmed in source; needs a prototype |
| Memory budget | Apple frameworks, TLS and the async runtime may exceed 10 MB | Unmeasured |
| On-device locales | Not every locale supports on-device recognition | Handle at runtime |
| Prompt injection | See LLM and tools | Open |
| API key storage | Config file or Keychain | Open |
| Missing section | The source plan jumps from section 2 to section 4 | Owner to supply section 3 if it exists |

## Architecture and crate stack

The state machine and tool loop stay independent of the macOS APIs (ports and adapters). This allows unit tests without a microphone or a window.

Versions were checked against crates.io on 2026-12-04. The project has no dependencies yet.

| Role | Crate | Planned | Latest | Note |
|---|---|---|---|---|
| Window | `winit` | 0.30 | 0.30.13 stable, 0.31.0-beta.4 | Stay on stable |
| Pixel presentation | `softbuffer` | 0.4.8 | 0.4.8 | See transparency risk |
| 2D drawing | `tiny-skia` | 0.11 | 0.12.0 | Evaluate 0.12 |
| Hotkey | `global-hotkey` | 0.10.0 | 0.11.0 | Evaluate 0.11 |
| Speech | `objc2-speech` | 0.3.2 | 0.3.2 | |
| Audio | `objc2-avf-audio` | 0.3.2 | 0.3.2 | |
| Async | `tokio` | minimal features | 1.54.1 | |
| HTTP | `reqwest` | `rustls-tls` | 0.13.5 | The feature is now `rustls`; it pulls in `aws-lc-rs`; needs Rust 1.85 |
| JSON | `serde`, `serde_json` | | | |
| Clipboard | `arboard` | | 3.7.0 | |
| Open URL | `open` | | 5.4.5 | |
| Key events | `enigo` | | 0.6.1 | |
