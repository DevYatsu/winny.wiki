# Technical Notes

This page is for whoever builds winny. For the plain-language version, read the [Specification](Specification).

## Goal and constraints

winny is a background daemon written in Rust, targeting macOS first. When you press Option+A, it transcribes your speech on-device and sends the text to a large language model (LLM) along with a description of each available tool. It then answers in a text bubble or runs the tools the model picks.

| Constraint | Target |
|---|---|
| Memory | Under 10 MB RAM (not yet measured) |
| Idle cost | 0% CPU and GPU while hidden |
| Focus | Showing the HUD (the floating overlay) never takes keyboard focus from the active app |
| Privacy | Speech recognition stays on-device |
| Safety | Typed, scoped tools; shell commands run only after per-step approval |
| Portability | UI and core logic in Rust, so other operating systems can follow |

If the LLM endpoint is remote, the transcript leaves the device. So does any clipboard text, selection text or command output that a tool returns.

winny requires macOS 26.0 or later. Non-goals for the first version are a wake word, memory between sessions, and operating systems other than macOS.

## State machine

A session is one trip from Idle back to Idle. The session controller owns the state machine. Adapters send it events, and it tells them what to do. No other module changes the state.

| State | HUD | Behavior |
|---|---|---|
| Idle | Hidden | Accessory app; the event loop sleeps |
| Listening | 72x72 icon, waves follow microphone level | Transcribes audio; sends after about 750 ms of silence |
| Thinking | Pulse or spinner | Waits for the LLM |
| Awaiting approval | Approval card | Shows the proposed step; waits for Accept or Reject |
| Executing | Spinner and step name | Runs one tool call |
| Answer | Text bubble | Shows the reply, with copy and close controls |
| Done | Checkmark and chime | Brief confirmation, then Idle |
| Error | Message in the bubble | Says what failed and what to do |

### Events

Each cell gives the next state or the reaction. A dash means the event can't occur or is ignored. The controller always ignores events from a cancelled session.

| Event | Idle | Listening | Thinking | Awaiting approval | Executing | Answer, Done or Error |
|---|---|---|---|---|---|---|
| Option+A | Listening | Send now | Ignored | Ignored | Ignored | Close, then Listening |
| Esc | Goes to your app | Idle | Cancel, Idle | Reject all, Idle | Cancel, Idle | Close, Idle |
| Silence after speech | - | Thinking | - | - | - | - |
| No speech before timeout | - | Idle | - | - | - | - |
| Model sends a text answer | - | - | Answer | - | - | - |
| Model finishes with no text | - | - | Done | - | - | - |
| Model requests a tool, no approval needed | - | - | Executing | - | - | - |
| Model requests a tool that needs approval | - | - | Awaiting approval | - | - | - |
| Accept click | - | - | - | Executing | - | - |
| Reject click | - | - | - | Answer (what ran, what was skipped) | - | - |
| Tool finishes | - | - | - | - | Thinking | - |
| Failure or timeout | - | Error | Error | - | Error | - |
| Close click or display timer | - | - | - | - | - | Idle |

## LLM and tools

The tool list is a first version and will be updated later. Expect tools to be changed, replaced or added.

### What stays fixed

| Part | Rule |
|---|---|
| Definition | `Tool` trait: `name`, `description`, `parameters_schema`, `execute` |
| Input | Typed and validated against the JSON Schema before execution |
| Result | `status` (`ok`, `error`, `rejected`, `cancelled`), `content` (text), and on error a `code` and `message` |
| Risk label | `read`, `write` or `external` (reaches outside the device) |
| Declarations | Required OS permissions, timeout, output size cap, and whether it always needs approval |
| Display | Title, exact input, risk label and result; every tool uses the same bubble and approval card |

You can add a tool without touching the dispatcher (the Open/Closed principle). Tools are compiled in for now (YAGNI, "you aren't gonna need it").

### First tools

| Tool | Risk label | Guard |
|---|---|---|
| `get_clipboard` | read | Size cap |
| `set_clipboard` | write | Size cap |
| Selection copy and paste (`enigo`) | read and write | Accessibility permission; frontmost-app check |
| `open_url` | external | `http` and `https` only |
| `spotify_control` | write | Enumerated actions; fixed scripts |
| `run_command` | external | Always needs approval |

There's no translation tool because the model can translate text itself.

### Approval

The model may propose a plan of several shell commands. These rules apply:

1. Show the exact command, never only a summary. Make hidden and control characters visible.
2. Approve each step separately. There is no "accept all".
3. Show a step's output before asking for the next one. A changed step needs a new approval.
4. Reject or Esc drops all remaining steps.
5. Each command has a timeout and an output size cap. Proposed: run it with `/bin/zsh` from the home directory.

A command runs with your full user rights. Approval is the only barrier against a wrong or malicious command, and winny can't undo its effects.

Once a session has read clipboard text, selection text or command output, every `external` tool call needs approval.

Accepting needs a click on the card. There is no Return shortcut, because a key typed for another app could approve a command.

### Prompt injection

Clipboard text, selection text and command output can carry instructions to the model (prompt injection). The approval rules reduce this risk but don't remove it.

### LLM endpoint

winny speaks the OpenAI-compatible API format, and the user chooses the endpoint and model. We recommend DeepSeek through OpenRouter: base URL `https://openrouter.ai/api/v1`, for example model `deepseek/deepseek-v4.1-flash`, which listed tool support on 2026-12-04. A local server with the same format and tool support also works. An Anthropic adapter follows later.

## Configuration

Settings live in `~/.config/voice-assistant/config.toml`: API endpoint, model name, API key, language and hotkey. We need a basic loader as soon as winny talks to the LLM, since a bundled app doesn't inherit your shell's environment variables.

Keeping the API key in that file is the simple option we propose. The macOS Keychain would be safer.

The language defaults to the system language. It must support on-device recognition on that Mac, and the chosen model must handle it.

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
| Focus and clicks | The panel must accept clicks without taking focus from the active app; selection paste depends on it | Needs a prototype |
| Focus stealing in winit | winit 0.30.13 `set_visible(true)` calls `makeKeyAndOrderFront` | Confirmed in source |
| Liquid Glass | `NSGlassEffectView` needs macOS 26.0; bindings exist in `objc2-app-kit` 0.3.2 | Confirmed in the SDK header; sets the minimum version |
| Transparency in softbuffer | softbuffer 0.4.8 on macOS discards alpha | Confirmed in source; not used for the macOS UI |
| Shell commands | A user can approve a destructive command | Accepted, with the approval rules |
| Memory budget | Apple frameworks, TLS and the async runtime may exceed 10 MB | Unmeasured |
| Response targets | Delay to action, maximum recording length, network timeout, and whether 750 ms cuts people off | Not set |
| Errors and control | How to quit, read logs and start at login; a menu bar item is one option | Open |
| On-device locales | Not every locale supports on-device recognition | Handle at runtime |
| API key storage | Config file or Keychain | Open |
| Missing section | The original plan jumps from section 2 to section 4 | Waiting for section 3, if there is one |

## Architecture and crate stack

The core (session controller, view model, tool registry) doesn't depend on any OS API (the ports and adapters pattern). We can unit test it without a microphone or a window.

The UI is written in Rust in two layers. The shared layer describes states, layout, content and behaviour. A renderer per operating system draws it.

| Port | macOS adapter | Other systems, later |
|---|---|---|
| UI renderer | Non-activating `NSPanel` with `NSGlassEffectView`, through `objc2-app-kit`; solid background when Reduce Transparency is on | Translucent or solid style |
| Speech and audio | `objc2-speech`, `objc2-avf-audio` | To be chosen |
| Media control | `osascript` | To be chosen |
| Shell | `/bin/zsh` | Platform shell |

### UI requirements

1. Follow light and dark mode.
2. Use at least the system body text size, and keep text readable over any background.
3. Respect Reduce Motion and Reduce Transparency.
4. Give every state a distinct look that doesn't rely on color alone.
5. Label buttons with words, and label controls for VoiceOver (the macOS screen reader).
6. Scroll long answers and commands instead of cutting them off.

### Crates

Versions were checked against crates.io on 2026-12-04. The project has no dependencies yet.

| Role | Crate | Version | Note |
|---|---|---|---|
| macOS UI | `objc2-app-kit` | 0.3.2 | |
| Hotkey | `global-hotkey` | 0.11.0 | The original plan said 0.10.0 |
| Speech | `objc2-speech` | 0.3.2 | |
| Audio | `objc2-avf-audio` | 0.3.2 | |
| Async | `tokio` | 1.54.1 | Minimal features |
| HTTP | `reqwest` | 0.13.5 | Use the `rustls` feature (`rustls-tls` no longer exists); needs Rust 1.85 |
| JSON | `serde`, `serde_json` | | |
| Clipboard | `arboard` | 3.7.0 | |
| Open URL | `open` | 5.4.5 | |
| Key events | `enigo` | 0.6.1 | |
| Windowing, other systems | `winit` | 0.30.13 | Whether macOS also needs it depends on the focus prototype |
| Drawing, other systems | `softbuffer`, `tiny-skia` | 0.4.8, 0.12.0 | |
