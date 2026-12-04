# Technical Notes

This page is for whoever builds winny. For the plain-language version, read the [Specification](Specification).

## Goal and constraints

winny is a background macOS daemon written in Rust. When you press Option+A, it transcribes your speech on-device and sends the text to a large language model (LLM) along with a description of each available tool. It then runs whichever tools the model picks.

| Constraint | Target |
|---|---|
| Memory | Under 10 MB RAM (not yet measured) |
| Idle cost | 0% CPU and GPU while hidden |
| Focus | Showing the HUD (the floating overlay pill) never takes focus from the active app |
| Privacy | Speech recognition stays on-device |
| Safety | Only typed, scoped tools; no arbitrary shell execution |

If the LLM endpoint is remote, the transcript leaves the device. So does any clipboard or selection text that a tool returns.

## State machine

| State | HUD | Behavior | Next |
|---|---|---|---|
| Idle | Hidden | Accessory app; the event loop sleeps | Listening on Option+A |
| Listening | 72x72, waves follow microphone level | `AVAudioEngine` captures audio; `SFSpeechRecognizer` transcribes | Thinking after about 750 ms of silence |
| Thinking | Pulse or spinner | HTTP request to the LLM with transcript and tool schemas | Executing on a tool call; Done on a final answer |
| Executing | Pulse or spinner | The dispatcher runs the matched tools | Thinking with the tool results |
| Done | Checkmark and chime | Brief confirmation | Idle |

Esc cancels from any active state.

We also propose two behaviors that the original plan didn't cover. A failure shows an error state before returning to Idle, and Listening times out if nobody speaks.

## LLM and tools

The tool list below is a first version and will be updated later. Expect tools to be changed, replaced or added.

What should stay put is the contract. Every tool implements the `Tool` trait (`name`, `description`, `parameters_schema`, `execute`), takes typed input, has a narrow scope and never runs arbitrary shell input. You can add a tool without touching the dispatcher (the Open/Closed principle).

| Tool | Action | Guard |
|---|---|---|
| `get_clipboard`, `set_clipboard` | Read or write clipboard text (`arboard`) | Size cap |
| Selection copy and paste | Synthetic Cmd+C and Cmd+V (`enigo`) | Accessibility permission; frontmost-app check |
| `open_url` | Open a URL (`open`) | `http` and `https` only |
| `spotify_control` | Playback control (`osascript`) | Enumerated actions; fixed scripts |

There's no translation tool because the model can translate text itself.

Treat clipboard and selection text as untrusted, because it can carry instructions to the model (prompt injection). A hostile paragraph could ask the model to leak data through a URL passed to `open_url`, and limiting URLs to `http` and `https` won't stop that. We haven't chosen a mitigation.

We start with the OpenAI-compatible API format and add an Anthropic adapter later. One format is enough until the tool loop works (YAGNI, "you aren't gonna need it").

## Configuration

Settings live in `~/.config/voice-assistant/config.toml`: API endpoint, model name, API key and hotkey. We need a basic loader as soon as winny talks to the LLM, since a bundled app doesn't inherit your shell's environment variables.

Keeping the API key in that file is the simple option we propose. The macOS Keychain would be safer.

## Packaging and permissions

macOS only grants microphone and speech access to a `.app` bundle that includes a usage description for each.

| Permission | Needed for |
|---|---|
| Microphone (`NSMicrophoneUsageDescription`) | Audio capture |
| Speech Recognition (`NSSpeechRecognitionUsageDescription`) | `SFSpeechRecognizer` |
| Accessibility | Synthetic key events |
| Automation (`NSAppleEventsUsageDescription`) | Controlling Spotify |

If you sign builds ad hoc, the signature changes every time, and macOS may ask for the permissions again after a rebuild.

## Risks and open questions

| Item | Detail | Status |
|---|---|---|
| Focus stealing | winit 0.30.13 `set_visible(true)` calls `makeKeyAndOrderFront` | Confirmed in source; needs a prototype |
| Transparency | softbuffer 0.4.8 on macOS presents with `NoneSkipFirst` and discards alpha | Confirmed in source; needs a prototype |
| Memory budget | Apple frameworks, TLS and the async runtime may exceed 10 MB | Unmeasured |
| On-device locales | Not every locale supports on-device recognition | Handle at runtime |
| Prompt injection | See [LLM and tools](#llm-and-tools) | Open |
| API key storage | Config file or Keychain | Open |
| Missing section | The original plan jumps from section 2 to section 4 | Waiting for section 3, if there is one |

## Architecture and crate stack

The state machine and tool loop don't depend on macOS APIs directly (the ports and adapters pattern), so we can unit test them without a microphone or a window.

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
