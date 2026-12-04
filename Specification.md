# winny: Specification

winny is a voice assistant for your Mac. You press a shortcut, say what you want, and winny does it.

This page describes what winny is meant to do. It is not built yet. Developer details are in the [Technical Notes](Technical-Notes).

## How you use it

1. Press **Option + A**. A small floating icon of a speaker appears. You stay in the app you were using.
2. Say your request. The sound waves on the icon move with your voice.
3. Stop talking. After a short pause, winny starts working.
4. winny shows a check mark, plays a soft sound and disappears.

Press **Esc** at any time to cancel.

## What winny does

- **Listens only when you ask.** The microphone is on only after you press the shortcut.
- **Turns speech into text on your Mac.** Your voice recording is not sent anywhere.
- **Uses an AI service to understand you.** You choose which service.
- **Stays out of the way.** It has no Dock icon and aims to use almost no resources while waiting.
- **Lets you adjust it.** You can set the AI service and change the shortcut in a settings file.

## Actions

**This list will be updated later.** It shows the first planned actions. They may change, and others may be added.

| You want to | Example request |
|---|---|
| Work with copied text | "Translate my clipboard to French" |
| Fix or rewrite highlighted text | "Fix the grammar of what I highlighted" |
| Open a website | "Open github.com" |
| Control Spotify | "Next song" |

## Your privacy and safety

- Your request, as text, goes to the AI service you chose. So does any copied or highlighted text that winny reads to carry it out. If the service is online, this text leaves your Mac.
- winny can only perform the actions it has been given. It cannot run any command it likes.
- Text you copy or highlight could contain hidden instructions that mislead the AI, for example to send information to a website. How to prevent this is not yet decided.
- Your AI service key (a kind of password) is planned to be kept in the settings file. A safer storage option is still being considered.

## Permissions your Mac will ask for

| Permission | Why |
|---|---|
| Microphone | To hear you |
| Speech Recognition | To turn your voice into text |
| Accessibility | To copy and paste highlighted text for you |
| Automation | To control Spotify |

## Limits

- Speech recognition on your Mac is not available for every language.
- It is not yet confirmed that the icon can appear transparent without taking you out of your current app. This will be tested first.
- The goal of using less than 10 MB of memory has not been measured.

## Delivery plan

| Step | What you get |
|---|---|
| 1 | The floating icon appears with the shortcut |
| 2 | winny hears you and writes down what you said |
| 3 | winny understands requests and performs actions |
| 4 | Cancel key, sounds and settings |

Progress is tracked in the [project issues](https://github.com/DevYatsu/winny/issues).
