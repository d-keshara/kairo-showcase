<p align="center"><img src="assets/kairo-emblem.png" alt="KAIRO, your AI assistant, by D Kezara" width="520"></p>

<p align="center"><b>A private, fully offline voice assistant for Windows.</b><br>
Say <b>"Hey Kairo"</b>, give a command, and it runs on your PC, with no cloud and no account.</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-0.1-blue">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white">
  <img alt="Platform" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white">
  <img alt="Offline" src="https://img.shields.io/badge/runs-100%25%20offline-success">
  <img alt="Tests" src="https://img.shields.io/badge/tests-90%20passing-success">
</p>

> **This is a showcase repository.** The KAIRO source code is private. This page explains what it
> does and how it is built. Reviewers can ask for read access: [dkezara.com](https://dkezara.com).

---

> "Hey Kairo, play some music" · "Kairo, set volume to 30" · "Hey Kairo, open Chrome" · "Hey Kairo, what time is it?"

## What it does

- **Wakes by voice.** Configurable wake phrases (`hey kairo`, `kairo`) with fuzzy matching, so "hey cairo" still works.
- **Runs fully on the PC.** Speech-to-text, the language model and the voice all run locally. Nothing is sent to the internet.
- **Takes real actions.** It controls music, sets the volume, opens apps and websites, searches the web, tells the time and shuts down the PC.
- **Talks over music.** It lowers ("ducks") the music while it listens for a command, then puts it back.
- **Is safe by design.** The AI can only call approved skills. Apps come from an allowlist, and shutdown needs a spoken "yes".

## How it works

```
Microphone ─► Recorder (voice detection) ─► Whisper speech-to-text ─► Wake phrase matcher
                                                                            │
Spoken reply ◄─ Windows voice ◄─ Skills ◄─ Executor (validation + allowlist) ◄─ Qwen3 (tool calling)
```

| Stage | Technology | Notes |
|---|---|---|
| Listening | `sounddevice`, energy-based voice detection | Records one utterance, up to 8 seconds |
| Speech-to-text | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) (local) | Model cached locally, loads in about 2 seconds |
| Wake phrase | Fuzzy text matching | Works on the transcript, so any phrase works with no training |
| Understanding | [Qwen3 4B](https://ollama.com/library/qwen3) via [Ollama](https://ollama.com), tool calling | About 1 second per command on a 4 GB laptop GPU |
| Actions | Python "skills" registered with a decorator | The only things the AI is allowed to do |
| Voice | Windows speech (pyttsx3 / SAPI) | Runs on one dedicated thread |

Every state change (`IDLE → LISTENING → THINKING → ACTING → SPEAKING`) goes through a small event bus, so a visual interface can be added later without changing the core.

## Skills

| Skill | What it does |
|---|---|
| Music | Play a song from the music folder, pause, next and previous track |
| Volume | Set an exact level from 0 to 100, mute and unmute |
| Apps | Open an app, only from the allowlist in the settings |
| Web | Open a website or a web search in the default browser |
| Time | Tell the local date and time |
| Shutdown | Shut down after 30 seconds, **only after a spoken "yes"**, and cancel it |

## Privacy and safety

- **Nothing leaves the computer.** No cloud APIs, no telemetry, no account.
- **Audio is never saved.** Only text transcripts and actions are logged, for troubleshooting.
- **The model can't run commands or code.** It can only call registered skills, and every argument is checked.
- Websites must be `http`/`https`, apps must be on the allowlist, and destructive actions need voice confirmation.

## Testing

**90 automated tests** cover the wake matcher, the executor's validation and confirmations, the recorder and the assistant loop. They use a fake language model and simulated audio, so they need no microphone, speakers or Ollama.

## Engineering notes

A few real problems solved along the way:

- **Random crash at startup (about half of all starts).** Windows audio (COM) objects were cleaned up by Python's garbage collector while the speech model was loading. Releasing them immediately and changing the load order fixed it: 12 out of 12 clean starts after the fix.
- **Commands misheard while music played.** The song's vocals were being recorded as speech. KAIRO now lowers the music while it listens and caps recordings at 8 seconds.
- **Slow first response.** The general `qwen3:4b` build "thinks" for 5 to 85 seconds per command; the instruct build answers in about 1 second.
- **Slow startup.** Whisper was checking the internet on every start; it now loads the cached model offline (from about 2 minutes to 2 seconds).

## Requirements

Windows 10 or 11 · Python 3.11+ · Ollama · a microphone · about 4 GB of free RAM or GPU memory

## Planned

Tray icon and start with Windows · an animated orb interface · Sinhala and Singlish commands · a settings screen · an installer.

---

Built by **Dhananjana Keshara** ([@d-keshara](https://github.com/d-keshara)), [D. Kezara](https://dkezara.com).
