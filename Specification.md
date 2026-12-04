# winny: Specification

winny is a voice assistant for your Mac. You press a shortcut, say what you want, and winny does it or answers you.

None of it is built yet. This page describes how it should work, and the [Technical Notes](Technical-Notes) explain how we plan to build it.

## How you use it

Say you're writing an email and want a paragraph cleaned up.

1. Highlight the paragraph and press Option + A. A small floating speaker icon appears, and your cursor stays in the email.
2. Say "fix the grammar of what I highlighted". The sound waves around the icon move with your voice.
3. Stop talking. After a short pause, winny gets to work.
4. When it's done, you see a check mark, hear a soft chime, and the icon goes away.

If you ask a question instead, such as "what does this word mean?", the answer appears in a text bubble. You can read it, copy it and close it.

Changed your mind? Press Esc at any point to cancel. Pressing Option + A again while winny is listening sends your request straight away. While it's working or waiting for your approval, a second press does nothing, and from an answer it starts a new request.

## Tasks with several steps

For a bigger job, winny proposes a plan and waits for you. Say you ask it to set up a new project folder. It might suggest a few terminal commands, to be run one after another.

You see each command exactly as it would run, and you accept or reject them one at a time. Nothing runs until you click Accept, so pressing Return in another app can't approve anything by accident. After each step you see the result before moving on. If you reject a step, the steps after it are dropped.

Read a command before you accept it. The AI that wrote it can be wrong, and winny can't undo what a command does.

## What winny does

winny only uses the microphone after you press the shortcut. Your Mac turns your speech into text itself, so the recording of your voice isn't sent anywhere.

To work out what you meant, winny sends that text to an AI service of your choice. We recommend DeepSeek, reached through OpenRouter (a service that gives access to many AI models with one key). You can pick another service, including one running on your own computer, as long as it works the same way and can use tools.

The rest of the time it should stay out of your way. It has no Dock icon, and the goal is for it to use next to nothing while it waits. A settings file lets you pick the AI service, the language and the shortcut.

## How it looks

On the Mac, winny uses Apple's Liquid Glass style for the floating icon, the text bubble and the approval cards. The design should be clear and neat:

- text stays easy to read on any background, in light and dark mode;
- you can tell at a glance whether winny is listening, working, waiting for you or finished;
- a command waiting for approval is shown in full, with obvious Accept and Reject buttons;
- your Mac's settings for reducing transparency and motion are respected.

We may bring winny to other systems later. They won't have Liquid Glass, so they'll get a simpler see-through or solid style with the same layout and behaviour.

## What you need, and what winny won't do

winny needs macOS 26 or later.

The first version has no wake word, so you always start it with the shortcut. It also doesn't remember earlier conversations.

## Languages

You can use any language that both your Mac can recognize on its own and your chosen AI model understands. winny starts with your system language, and you can change it in the settings file.

## Actions

This is a first list, and it will be updated later. Actions may change, and new ones may be added.

| You want to | You could say |
|---|---|
| Ask a question | "What does this word mean?" |
| Work with text you copied | "Translate my clipboard to French" |
| Fix or rewrite text you highlighted | "Fix the grammar of what I highlighted" |
| Open a website | "Open github.com" |
| Control Spotify | "Next song" |
| Run a task in the terminal, with your approval | "Create a folder for a new project and set up git in it" |

Whatever actions get added, they'll report results, ask for permission and appear on screen in the same way.

## Your privacy and safety

Your voice stays on your Mac, but your words don't necessarily. The text of your request goes to the AI service you chose. With the recommended setup, it goes to OpenRouter and then to the company running the model. Copied text, highlighted text and the results of commands go too when a request involves them. A model running on your own computer keeps all of this local.

winny can only do the actions it has been given. One of them runs terminal commands, and it always asks you first.

Text you copy or highlight could hide instructions meant to mislead the AI, such as telling it to send information to a website. So once winny has read such text, it asks before doing anything that reaches outside your computer. This lowers the risk without removing it, because you can still accept something harmful by mistake.

To use most online AI services you need a key, which works like a password. The current plan is to keep it in the settings file. We're still considering a safer place for it.

## Permissions your Mac will ask for

| Permission | Why winny needs it |
|---|---|
| Microphone | To hear you |
| Speech Recognition | To turn your voice into text |
| Accessibility | To copy and paste highlighted text for you |
| Automation | To control Spotify |

## What we don't know yet

Your Mac can't recognize speech on its own in every language, so winny won't work with all of them.

The floating windows still need testing, mainly whether you can click Accept or Reject without being pulled out of the app you're using.

We'd like winny to use less than 10 MB of memory. Nobody has measured that yet. We also haven't set how fast it should respond or how long you can speak.
