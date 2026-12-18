# Homlet: a private AI for the family, running on a home computer

> **Status:** currently in beta testing via Apple TestFlight (internal testers). Not on the App Store yet.
> **Source code:** private. This repository is a showcase: screenshots, architecture, decisions and test results. It contains no application code.
> **Full case study:** [sai.boyreddy.com/projects/homlet.html](https://sai.boyreddy.com/projects/homlet.html) · **Product site:** [homlet.app](https://homlet.app)

Homlet is an iPhone and iPad app plus a Mac app, Homlet Home. Together they let a family use an AI assistant answered by an open model on their own computer instead of an AI company's servers. I defined the product, made the architecture, privacy and design decisions, directed AI coding agents (mainly Claude Code) to write the code, reviewed it, and tested it on real devices.

## Screenshots

Rendered from the app's own code by its screenshot test (14 Dec 2026), at iPhone size with made-up sample data. The answers shown are fixed test replies, not live model output.

| Chat | Web answer with sources | Voice chat | Incognito |
|---|---|---|---|
| <img src="screenshots/chat.webp" width="200" alt="Chat"> | <img src="screenshots/sources.webp" width="200" alt="Sources"> | <img src="screenshots/voice.webp" width="200" alt="Voice chat"> | <img src="screenshots/incognito.webp" width="200" alt="Incognito"> |

| Family thread | Pairing, no accounts | Your AI | Dark mode |
|---|---|---|---|
| <img src="screenshots/family-thread.webp" width="200" alt="Family thread"> | <img src="screenshots/pairing.webp" width="200" alt="Pairing"> | <img src="screenshots/your-ai.webp" width="200" alt="Your AI"> | <img src="screenshots/chat-dark.webp" width="200" alt="Dark mode"> |

Mac app screenshots will be added from the current build.

## Platforms

| Platform | Status |
|---|---|
| iPhone and iPad | Beta, via Apple TestFlight |
| Homlet Home for Mac | Beta, used by testers; not a public download yet |
| Windows and Linux PCs | Home side runs by following a setup guide; no installer app |
| Planned | App Store release, a per-phone "plain answers" setting chosen by the parent, image generation, email triage |

## Architecture

![Homlet architecture](docs/architecture.svg)

- **Phone app:** Flutter and Dart, in five languages. Chat history is kept on the phone and speech is turned into text on the device.
- **Connection:** Homlet Connect, a Rust crate built on [Iroh](https://www.iroh.computer/) (QUIC), called from Dart through FFI. It connects directly or through Iroh's free public relays, with Tailscale as a fallback. Every request is still signed with the phone's pairing key and checked by the gateway on the Mac.
- **Mac (Homlet Home):** installs and supervises Ollama (open models), SearXNG (web search), the gateway and the family-threads service as launchd agents. Downloads are pinned to versions and checked against published checksums.
- **Other AI servers:** optionally, a phone can use Open WebUI, LM Studio or a cloud key (OpenRouter, OpenAI) through an OpenAI-compatible API.

More detail: [docs/engineering-challenges.md](docs/engineering-challenges.md) · [docs/testing.md](docs/testing.md)

## How it was built

Claude Code wrote most of the code to my specifications. A second Claude model reviewed changes in fresh sessions, and ChatGPT handled visual design proposals and some delegated jobs. I set the requirements and the rules the app must never break, made the decisions, judged every review finding, and tested on real devices. The workflow, with sanitized examples, is in [ai-native-development](https://github.com/saiboyreddy/ai-native-development).

## Technology

Flutter · Dart · Rust · Iroh · Ollama · SearXNG · CloudKit · Python (lab tooling) · PowerShell (nightly runs) · Claude Code
