# Nova Island

**A voice-enabled, screen-aware AI desktop assistant with a compact floating orb and optional full HUD.**

Nova Island brings AI assistance, voice interaction, screen context, and desktop tools into one Electron application. Keep the assistant in a small orb while you work or play, and expand the HUD when you need chat, task controls, notifications, or settings.

> **Current version:** 3.4.2  
> **Primary platform:** Windows 10/11 (x64)  
> **Runtime:** Electron 45.8.2

## Features

- **Compact assistant orb:** coaching tips use the small orb instead of opening the full HUD. The orb provides status feedback, notifications, Settings, and an Expand HUD control.
- **Voice interaction:** configurable microphone, push-to-talk/toggle hotkey, speech recognition, spoken responses, and optional wake phrase.
- **Multiple AI providers:** Gemini, Groq, Cerebras, OpenRouter, NVIDIA NIM, OpenAI-compatible services, Ollama, and custom endpoints. Provider availability, models, pricing, and rate limits are controlled by the provider.
- **Screen-aware assistance:** ask Nova about the screen or enable the available screen-watch/coaching options.
- **Desktop tools:** quick commands and approved tool actions for supported system tasks, applications, media, timers, and more.
- **Mouse and keyboard automation:** supported Windows actions can click, type, and interact with the desktop after the required approval. User input can interrupt control.
- **Game-oriented features:** configurable overlay behavior, game profiles, performance options, and routines.
- **Voice options:** Microsoft Edge neural voices (online) and Piper (offline); speech recognition can use a supported online provider or local whisper.cpp.
- **Safety controls:** per-tool Auto / Ask / Off settings, confirmations for sensitive actions, an emergency stop shortcut, protected-path checks, and redacted activity logs.

## Screenshots

Add screenshots or a short GIF of the orb and expanded HUD here. For example:

```md
![Nova Island compact orb](docs/images/orb.png)
![Nova Island expanded HUD](docs/images/hud.png)
```

## Installation

### Windows release package

1. Download the Nova Island Windows release package from the project's **Releases** page.
2. Extract the complete archive.
3. Follow the included installation instructions or run the included installer, depending on the release package.
4. Launch **Nova Island** from the Start menu or desktop shortcut.

The application is currently unsigned, so Windows SmartScreen may show an unknown-publisher warning. Only install builds obtained from a source you trust.

### Run from source

**Requirements:** Windows 10/11 x64, Node.js 20 or later, and npm. Some optional system-control and voice features have additional platform or hardware requirements.

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start Nova Island:

   ```bash
   npm start
   ```

### Build a Windows installer

From the project folder, run:

```bash
npm install
npm run dist
```

Or on Windows, run `Build-Installer.bat`. The installer output is written to `dist/`.

The project also defines `dist:mac` and `dist:linux` build scripts. These targets are not a guarantee that every feature is supported on those operating systems; Windows-specific automation, input hooks, and one-click voice setup may not be available elsewhere.

## First-time setup

1. Open **Settings** and follow the **Start here** section.
2. Choose an AI provider and add its API key, or configure a local Ollama model.
3. Select a speech-recognition engine and configure your microphone.
4. Choose a response voice. Edge voices require an internet connection; Piper can provide offline speech after its program and voice are installed.
5. Review **Safety and tools** before enabling desktop automation.

API providers may impose usage limits or charge for usage. Check the provider's current terms and pricing before adding a key. Nova's local Ollama option requires Ollama and a model installed on the same computer.

## Using the orb and HUD

- **Orb:** shows Nova's current state, including listening and thinking activity.
- **Notifications:** use the bell icon to view recent notifications. A badge indicates unread items.
- **Settings:** use the gear icon to open settings.
- **Expand HUD:** use the expand icon to open the full interface.
- **Coaching tips:** coaching responses are presented in compact orb mode rather than forcing the full HUD open.

The expanded HUD includes the conversation area, task composer, quick actions, system meters (when enabled), and additional controls.

## Default keyboard shortcuts

| Shortcut | Action |
|---|---|
| `` ` `` | Start/stop listening (default toggle mode; configurable) |
| `Ctrl` + `Alt` + `N` | Minimize the HUD |
| `Ctrl` + `Alt` + `T` | Open the task composer |
| `Ctrl` + `Alt` + `E` | Select text and ask Nova about it |
| `Ctrl` + `Alt` + `K` | Emergency stop / cancel active work |
| `Ctrl` + `Alt` + `Y` | Approve a pending confirmation |
| `Ctrl` + `Alt` + `X` | Deny a pending confirmation |

Shortcuts can be changed in Settings. The backtick key may be captured system-wide while toggle listening is enabled; use hold-to-talk or choose another key if that conflicts with your workflow.

## Safety and privacy

Nova can interact with the local desktop, so review permissions before use:

- Set each tool to **Ask**, **Auto**, or **Off** according to your comfort level.
- Sensitive operations, including installation, command execution, file changes, and administrator requests, require confirmation.
- Approve only actions you understand and expect. Windows may show an additional User Account Control prompt for administrator actions.
- Stop active automation with `Ctrl` + `Alt` + `K`. Moving the mouse can also interrupt supported mouse/keyboard control.
- Screen captures, selected text, web content, and file contents can contain untrusted or private information. Do not expose sensitive material unnecessarily.
- New API keys require OS-backed secure storage. Existing plaintext keys are migrated when secure storage is available; secure storage availability depends on the operating system and account environment.
- Activity logs redact sensitive data, but users should still avoid entering passwords, private keys, or other secrets into assistant prompts.

Nova's safeguards reduce risk but cannot make arbitrary computer automation risk-free. Keep important files backed up and supervise actions that can change your system or data.

## Known limitations

- Overlay behavior is designed primarily for borderless/windowed applications. Ordinary desktop overlays generally cannot appear over true exclusive-fullscreen games.
- Some games or anti-cheat systems may restrict overlays, capture, hooks, or automation. Do not attempt to bypass game protections.
- Mouse/keyboard automation and some voice installation flows are Windows-specific.
- Edge neural voices use an online Microsoft service. Piper is the offline speech-output alternative.
- Local whisper.cpp recognition and Piper require their program/model/voice assets to be installed before use.
- Provider models, free tiers, API limits, and service availability can change independently of Nova Island.

## Tests

Run the automated test suite with:

```bash
npm test
```

## Updating

Use only update packages published for the matching Nova Island release. Read the update's included `UPDATE-README.txt` before installing. The 3.4.1/3.4.2 patch format is intended for compatible Electron runtime 45.8.2 installations; use a full update package when the patch's compatibility check rejects your installation. Back up important data before updating.

## Contributing

Bug reports, feature ideas, and code contributions are welcome. Before submitting a pull request:

1. Describe the problem or improvement clearly.
2. Keep changes focused and include tests when practical.
3. Run `npm test` and report the result.
4. Include reproduction steps and relevant logs or screenshots for UI bugs, with private information removed.

## License

No `LICENSE` file was included with the supplied project source. Until the project owner adds a license, the source code should not be assumed to be available under an open-source license or freely reusable. Add a license file before inviting reuse or redistribution under specific terms.

---

**Nova Island — keep the assistant close, and the full HUD one click away.**
