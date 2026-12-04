# winny: Specification

## 1. Goal and constraints

winny is a background macOS daemon written in Rust. Option+A activates it. It transcribes speech on-device, sends the text to a large language model (LLM) endpoint with tool schemas, and runs the selected local actions.

| Constraint | Target |
|---|---|
| Memory | Under 10 MB RAM (not yet measured) |
| Idle cost | 0% CPU and GPU while hidden |
| Focus | Showing the HUD (the floating overlay pill) never takes focus from the active app |
| Privacy | Speech recognition stays on-device |
| Safety | Only typed, scoped tools; no arbitrary shell execution |

The transcript, and any clipboard or selection text a tool returns, leaves the device when the LLM endpoint is remote.

## 2. State machine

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

## 3. Features

- **Global hotkey:** Option+A by default, configurable. While registered, it replaces the character that Option+A normally types.
- **HUD:** borderless, transparent, always-on-top pill with a vector speaker icon and reactive waves.
- **On-device speech-to-text:** `SFSpeechAudioBufferRecognitionRequest` with `requiresOnDeviceRecognition = true`.
- **LLM tool loop:** multi-turn tool calling against an OpenAI-compatible or Anthropic endpoint.
- **Local actions:** clipboard, selection editing, URL opening, Spotify control.
- **Cancellation:** Esc.
- **Audio feedback:** synthesized wake and completion chimes.
- **Configuration:** `~/.config/voice-assistant/config.toml`.

## 4. LLM and tools

Each tool implements one `Tool` trait: `name`, `description`, `parameters_schema`, `execute`. Adding a tool does not change the dispatcher (Open/Closed principle).

| Tool | Action | Guard |
|---|---|---|
| `get_clipboard`, `set_clipboard` | Read or write clipboard text (`arboard`) | Size cap |
| Selection copy and paste | Synthetic Cmd+C and Cmd+V (`enigo`) | Accessibility permission; frontmost-app check |
| `open_url` | Open a URL (`open`) | `http` and `https` only |
| `spotify_control` | Playback control (`osascript`) | Enumerated actions; fixed scripts |

The model performs text transformations such as translation itself.

**Prompt injection:** clipboard and selection text is untrusted. It can instruct the model to call tools, for example to leak data through a URL passed to `open_url`. The scheme allowlist does not stop that leak. The mitigation is an open question.

The first release targets the OpenAI-compatible format. The Anthropic adapter follows in M4 (YAGNI: one wire format until the loop works).

## 5. Configuration

The file holds API endpoint, model name, API key and hotkey. A minimal loader arrives in M3, earlier than the original plan, because a bundled app does not inherit shell environment variables. M4 completes it. Storing the key in the file is the proposed simple option; the macOS Keychain is the safer alternative.

## 6. Packaging and permissions

macOS requires a `.app` bundle with usage descriptions for microphone and speech access.

| Permission | Needed for |
|---|---|
| Microphone (`NSMicrophoneUsageDescription`) | Audio capture |
| Speech Recognition (`NSSpeechRecognitionUsageDescription`) | `SFSpeechRecognizer` |
| Accessibility | Synthetic key events |
| Automation (`NSAppleEventsUsageDescription`) | Controlling Spotify |

Ad-hoc signatures change between builds, so macOS may ask for permissions again after a rebuild.

## 7. Risks and open questions

| Item | Detail | Status |
|---|---|---|
| Focus stealing | winit 0.30.13 `set_visible(true)` calls `makeKeyAndOrderFront` | Confirmed in source; spike in M1 |
| Transparency | softbuffer 0.4.8 on macOS presents with `NoneSkipFirst` and discards alpha | Confirmed in source; spike in M1 |
| Memory budget | Apple frameworks, TLS and the async runtime may exceed 10 MB | Unmeasured |
| On-device locales | Not every locale supports on-device recognition | Handle at runtime |
| Prompt injection | See section 4 | Open |
| API key storage | Config file or Keychain | Open |
| Missing section | The source plan jumps from section 2 to section 4 | Owner to supply section 3 if it exists |

## 8. Architecture and crate stack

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

## 9. Milestones and issues

| Issue | Milestone | Type | Title | Blocked by |
|---|---|---|---|---|
| [#1](https://github.com/DevYatsu/winny/issues/1) | M1 | AFK | Run winny as a signed .app accessory daemon | - |
| [#2](https://github.com/DevYatsu/winny/issues/2) | M1 | HITL | Spike: show the HUD without taking keyboard focus | #1 |
| [#3](https://github.com/DevYatsu/winny/issues/3) | M1 | HITL | Spike: render a transparent pill on macOS | #1 |
| [#4](https://github.com/DevYatsu/winny/issues/4) | M1 | AFK | Toggle the 72x72 HUD with Option+A | #2, #3 |
| [#5](https://github.com/DevYatsu/winny/issues/5) | M2 | HITL | Pulse the speaker waves with live microphone level | #4 |
| [#6](https://github.com/DevYatsu/winny/issues/6) | M2 | HITL | Transcribe speech on-device and commit after silence | #5 |
| [#7](https://github.com/DevYatsu/winny/issues/7) | M3 | AFK | Send the transcript to an OpenAI-compatible LLM endpoint | #6 |
| [#8](https://github.com/DevYatsu/winny/issues/8) | M3 | AFK | Add the Tool trait, tool-call loop and open_url | #7 |
| [#9](https://github.com/DevYatsu/winny/issues/9) | M3 | AFK | Add clipboard read and write tools | #8 |
| [#10](https://github.com/DevYatsu/winny/issues/10) | M3 | HITL | Edit the highlighted text in place | #9 |
| [#11](https://github.com/DevYatsu/winny/issues/11) | M3 | HITL | Add the spotify_control tool | #8 |
| [#12](https://github.com/DevYatsu/winny/issues/12) | M4 | AFK | Cancel any active session with Esc | #8 |
| [#13](https://github.com/DevYatsu/winny/issues/13) | M4 | AFK | Add the Done checkmark and synthesized chimes | #8 |
| [#14](https://github.com/DevYatsu/winny/issues/14) | M4 | AFK | Complete the config file with hotkey customization | #7 |
| [#15](https://github.com/DevYatsu/winny/issues/15) | M4 | AFK | Support the Anthropic Messages API | #8, #14 |
| [#16](https://github.com/DevYatsu/winny/issues/16) | M4 | HITL | Verify the memory and idle CPU budgets | #10, #11, #13, #12 |

HITL (human in the loop) issues need a human decision or a check on a real Mac. AFK (away from keyboard) issues do not.
