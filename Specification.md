# winny: Specification

winny is a voice assistant for your Mac. You press a shortcut, say what you want, and winny does it.

None of it is built yet. This page describes how it should work, and the [Technical Notes](Technical-Notes) explain how we plan to build it.

## How you use it

Say you're writing an email and want a paragraph cleaned up.

1. Highlight the paragraph and press Option + A. A small floating speaker icon appears, and your cursor stays in the email.
2. Say "fix the grammar of what I highlighted". The sound waves around the icon move with your voice.
3. Stop talking. After a short pause, winny gets to work.
4. When it's done, you see a check mark, hear a soft chime, and the icon goes away.

Changed your mind? Press Esc at any point to cancel.

## What winny does

winny only uses the microphone after you press the shortcut. Your Mac turns your speech into text itself, so the recording of your voice isn't sent anywhere.

To work out what you meant, winny sends that text to an AI service of your choice.

The rest of the time it should stay out of your way. It has no Dock icon, and the goal is for it to use next to nothing while it waits. A settings file lets you pick the AI service and change the shortcut.

## Actions

This is a first list, and it will be updated later. Actions may change, and new ones may be added.

| You want to | You could say |
|---|---|
| Work with text you copied | "Translate my clipboard to French" |
| Fix or rewrite text you highlighted | "Fix the grammar of what I highlighted" |
| Open a website | "Open github.com" |
| Control Spotify | "Next song" |

## Your privacy and safety

Your voice stays on your Mac, but your words don't necessarily. The text of your request goes to the AI service you chose. If a request involves copied or highlighted text, that text goes too. With an online service, all of it leaves your computer.

winny can only do the actions it has been given. It can't run whatever command it likes.

There is one risk we haven't solved. Text you copy or highlight could hide instructions meant to mislead the AI, such as telling it to send information to a website. We don't have a decided defence against this yet.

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

Two things about the floating icon still need testing: whether it can have a see-through background, and whether it can appear without pulling you out of the app you're using.

We'd like winny to use less than 10 MB of memory. Nobody has measured that yet.
