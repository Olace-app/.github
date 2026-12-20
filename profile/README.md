# Olace

Run AI on your computer and use it from your phone, laptop, browser or terminal, even when you’re away. [Pair your devices](https://www.olace.app/docs/pair-a-device) for free with a tap or QR code. The connection is end-to-end encrypted.

Olace works with your existing models in Ollama, LM Studio and llama.cpp, as well as GGUF files from Hugging Face. You can also [run Olace headless](https://www.olace.app/docs/headless) on a home server or rented GPU instance.

[Download Olace](https://www.olace.app/download) · [Quickstart](https://www.olace.app/docs/quickstart)

## Olace Bridge

[Olace Bridge](https://www.olace.app/docs/bridge) gives your editor and other apps one endpoint for local and paired models. It’s free on every plan and supports OpenAI Chat Completions, OpenAI Responses and Anthropic Messages.

Run these commands to turn on Bridge and list models across your devices.

```sh
olace bridge on
curl http://127.0.0.1:5578/v1/models
```

[API examples](https://www.olace.app/docs/bridge#examples) · [Connect Claude Code or Codex CLI](https://www.olace.app/docs/bridge#claude-code-and-codex-cli)

## Public repositories

These Olace repositories are open source, including the encryption libraries the apps ship with.

| Repository | What you’ll find |
|---|---|
| [olace](https://github.com/Olace-app/olace) | Downloads, bug reports and discussions |
| [olace-e2ee-go](https://github.com/Olace-app/olace-e2ee-go) | End-to-end encryption for device connections in the Olace daemon |
| [olace-crypto-dart](https://github.com/Olace-app/olace-crypto-dart) | Encrypted sync, the PIN vault and recovery keys in the Olace app |
| [transparency](https://github.com/Olace-app/transparency) | Our security white paper, what our servers store, the metrics catalog and test vectors |
| [skills](https://github.com/Olace-app/skills) | Skills that let coding agents set up and use Olace |

## Reporting a security issue

Email [security@olace.app](mailto:security@olace.app). See our [security policy](https://github.com/Olace-app/transparency/blob/main/SECURITY.md) for disclosure guidelines.
