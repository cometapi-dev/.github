<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**Eine API für über 500 KI-Modelle**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · **Deutsch** · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[Schnellstart](https://apidoc.cometapi.com/de/overview/quick-start) · [Modellkatalog](https://www.cometapi.com/de/models/) · [Preise](https://www.cometapi.com/de/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/de/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

Mit [CometAPI](https://www.cometapi.com/de/) können Sie über eine einzige API Text, Bilder, Videos und Audio erzeugen. Wenn Sie bereits das OpenAI SDK verwenden, können Sie kompatible Modelle aufrufen, indem Sie die Basis-URL und den API-Schlüssel austauschen.

## Die erste API-Anfrage senden

1. [Melden Sie sich an oder registrieren Sie sich](https://www.cometapi.com/console/login) und [erstellen Sie einen API-Schlüssel](https://www.cometapi.com/console/token).
2. Speichern Sie den Schlüssel in der Umgebungsvariablen `COMETAPI_KEY`. Nehmen Sie ihn nicht ins Repository auf.
3. Führen Sie den folgenden Befehl aus, um zu sehen, wie `gpt-5-mini` auf Ihre Begrüßung antwortet. [Beispiele für Python und Node.js](https://apidoc.cometapi.com/de/overview/quick-start).

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "Hallo!"}]}'
```

## Ein Modell auswählen

Im [Modellkatalog](https://www.cometapi.com/de/models/) können Sie Modelle von OpenAI, Anthropic, Google und weiteren Anbietern vergleichen. Wählen Sie für Text ein Sprachmodell, für Videos zum Beispiel Veo oder Kling und für Musik Suno. Die jeweilige Modellseite enthält die Modell-ID und die Anfrageparameter.

Neue Nutzer erhalten ein Startguthaben von 0,10 USD. Die Kosten richten sich nach dem Modell und der Nutzung. [Preise vergleichen](https://www.cometapi.com/de/pricing/).

## Integrationen

Die [Anleitungen zur Integration](https://apidoc.cometapi.com/de/integrations) zeigen, wie Sie CometAPI mit Dify, LiteLLM, LlamaIndex und weiteren Tools verbinden.

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## Community und Support

Stellen Sie Ihre Fragen auf [Discord](https://discord.com/invite/HMpuV6FCrG) oder schreiben Sie an [support@cometapi.com](mailto:support@cometapi.com).

Über [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions) können Sie Fehler melden und Beispiele teilen. Lesen Sie vor Ihrem ersten Pull Request die Hinweise zum Mitwirken im jeweiligen Repository.

**[API-Schlüssel erstellen](https://www.cometapi.com/console/token) · [Anleitung lesen](https://apidoc.cometapi.com/de/overview/quick-start)**
