# Homlet: a private AI for the family, running on a home computer

> **Full case study:** [sai.boyreddy.com/projects/homlet.html](https://sai.boyreddy.com/projects/homlet.html) · **Product site:** [homlet.app](https://homlet.app)
> This repository is a showcase: screenshots, architecture, decisions and test results. The application's source code is private.

Homlet is an iPhone and iPad app plus a Mac app, Homlet Home. Together they let a family use an AI assistant answered by an open model on their own computer instead of an AI company's servers. I defined the product, made the architecture, privacy and design decisions, built it with AI coding agents as part of my workflow, and tested it on real devices.

## Screenshots

Rendered from the app's own code. The answers are real answers Homlet's home AI gave in its test runs, shown word for word.

| Chat | Answer from the web | Its sources | Hinglish question |
|---|---|---|---|
| <img src="screenshots/recipe.webp" width="200" alt="Chat"> | <img src="screenshots/web-answer.webp" width="200" alt="Web answer"> | <img src="screenshots/sources.webp" width="200" alt="Sources"> | <img src="screenshots/chai.webp" width="200" alt="Chai"> |

| Incognito | Voice chat | Family thread | Dark mode |
|---|---|---|---|
| <img src="screenshots/incognito.webp" width="200" alt="Incognito"> | <img src="screenshots/voice.webp" width="200" alt="Voice chat"> | <img src="screenshots/family-thread.webp" width="200" alt="Family thread"> | <img src="screenshots/chat-dark.webp" width="200" alt="Dark mode"> |

### Homlet Home for Mac

| Setup | Home |
|---|---|
| <img src="screenshots/mac/setup.webp" width="420" alt="Setup"> | <img src="screenshots/mac/home.webp" width="420" alt="Home"> |

## Platforms

- **iPhone and iPad:** the Homlet app, distributed through Apple TestFlight.
- **Mac:** Homlet Home, which sets up the family's AI, pairs phones and manages AI models.
- **Windows and Linux PCs:** can run the home side too.

## Architecture (high level)

![Homlet at a high level](docs/architecture.svg)

- **Apps:** Flutter and Dart for iPhone, iPad and macOS, in five languages. The networking layer is written in Rust.
- **AI:** open models running locally on the family's computer. It also works with AI servers the person already runs, through OpenAI-compatible APIs.
- **Principles:** no accounts, no publicly exposed ports needed for the standard setup, no server of mine handling family conversations, every request checked by the family's Mac, and voice that fails closed.

Implementation details are deliberately left out of this public repository. More: [docs/engineering-challenges.md](docs/engineering-challenges.md) · [docs/testing.md](docs/testing.md)

## How it was built

I set the requirements and the rules the app must never break, made the product and architecture decisions, judged every review finding, and tested on real devices. Claude Code implemented code and tests to my specifications, a second AI model provided separate code reviews, and ChatGPT contributed visual design proposals. The workflow, with sanitized examples, is in [ai-native-development](https://github.com/saiboyreddy/ai-native-development).

## Technology

Flutter · Dart · Rust · local open models · Python (lab tooling) · Claude Code
