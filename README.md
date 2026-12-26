Hi. These are tools I made and maintain, mostly on my own. If one breaks or confuses you, please open an issue in its repository.

### [battle](https://github.com/midagedev/battle)

Runs several coding agents side by side, each in a real terminal, and shows which one is waiting for you. No telemetry and no account. It is new, and so far it has only been used on macOS 27.

`brew install --cask midagedev/tap/battle` · macOS 15 or later, Apple silicon

### [tongs](https://github.com/midagedev/tongs)

A small coding agent for the terminal. It works with a model server on your own machine or any OpenAI-compatible API. By default it asks before it changes a file or runs a command.

`brew install midagedev/tap/tongs` · macOS or Linux

### [bloomery](https://github.com/midagedev/bloomery)

Runs large language models on your own computer, including some that don't fit in the GPU's memory. It works with clients made for `llama-server`, the OpenAI API or the Anthropic API.

`brew install midagedev/tap/bloomery` · macOS 26.2 or later, Apple silicon; [Linux and Windows with an NVIDIA GPU](https://github.com/midagedev/bloomery#install) too

### [gadak](https://github.com/midagedev/gadak)

Keeps a copy of your Jira and Confluence in one SQLite file on your computer, so you can search it offline and query it with SQL. No telemetry and no gadak account. You can look around in the [browser demo](https://gadak.dev/demo/) before installing anything.

`brew install --cask midagedev/tap/gadak` · macOS; [Windows and Linux](https://github.com/midagedev/gadak#install) too

### [Mwoyeo](https://github.com/midagedev/mwoyeo/blob/main/README.en.md)

Translates part of your screen in place. You put a lens over a chat, subtitles or a page, and the text under it changes to your language. Translation runs on your Mac unless you add a cloud engine yourself.

`brew install midagedev/tap/mwoyeo` · macOS 26 or later, Apple silicon

### Smaller things

**Coding agents**

- [tarae](https://github.com/midagedev/tarae): start an agent in a real terminal, send it a prompt, and know when its turn is over
- [pumasi](https://github.com/midagedev/pumasi): run an agent's builds and tests on another machine you own
- [cc-trans](https://github.com/midagedev/cc-trans): use Claude Code in your own language while it works in English

**For developers**

- [yeoul](https://github.com/midagedev/yeoul): a terminal emulator to embed in web, Swift, Flutter, Android and Go apps ([try it](https://yeoul.midagedev.com))
- [jongodb](https://github.com/midagedev/jongodb): an in-memory, MongoDB-compatible backend for Spring integration tests
- [toktape](https://github.com/midagedev/toktape): records a run of your local LLM server and sums it up on one card

**For fun**

- [Seoul Miniature](https://github.com/midagedev/seoul-miniature): Gyeongbokgung and Yeouido as living pixel art, laid out from real map data ([open it](https://midagedev.github.io/seoul-miniature/))

I also contribute to other projects, with changes merged in [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp/pulls?q=is%3Apr+author%3Amidagedev+is%3Amerged), [llama.cpp](https://github.com/ggml-org/llama.cpp/pulls?q=is%3Apr+author%3Amidagedev+is%3Amerged), [cuda-rust](https://github.com/NVIDIA/cuda-rust/pulls?q=is%3Apr+author%3Amidagedev+is%3Amerged), [Strata](https://github.com/Niko1221/Strata/commits?author=midagedev), [ExLlamaV3](https://github.com/turboderp-org/exllamav3/pulls?q=is%3Apr+author%3Amidagedev+is%3Amerged), [tabbyAPI](https://github.com/theroyallab/tabbyAPI/pulls?q=is%3Apr+author%3Amidagedev+is%3Amerged) and [Wails](https://github.com/wailsapp/wails/pulls?q=is%3Apr+author%3Amidagedev+is%3Amerged). Measurements from my machines are in [rig-log](https://github.com/midagedev/rig-log) (in Korean).
