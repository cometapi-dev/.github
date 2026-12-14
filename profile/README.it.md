<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**Una sola API per oltre 500 modelli di IA**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
**Italiano** · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[Guida rapida](https://apidoc.cometapi.com/it/overview/quick-start) · [Catalogo dei modelli](https://www.cometapi.com/it/models/) · [Prezzi](https://www.cometapi.com/it/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/it/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

Con [CometAPI](https://www.cometapi.com/it/) puoi generare testi, immagini, video e audio tramite un’unica API. Se usi già l’SDK di OpenAI, puoi chiamare i modelli compatibili cambiando l’URL di base e la chiave API.

## Invia la tua prima richiesta

1. [Accedi o registrati](https://www.cometapi.com/console/login), poi [crea una chiave API](https://www.cometapi.com/console/token).
2. Salva la chiave nella variabile d’ambiente `COMETAPI_KEY`. Non inserirla nel repository.
3. Esegui il comando seguente per vedere come `gpt-5-mini` risponde al tuo saluto. [Esempi in Python e Node.js](https://apidoc.cometapi.com/it/overview/quick-start).

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "Ciao!"}]}'
```

## Come scegliere un modello

Nel [catalogo](https://www.cometapi.com/it/models/) puoi confrontare i modelli di OpenAI, Anthropic, Google e altri fornitori. Per i testi scegli un modello linguistico. Per i video prova Veo o Kling e per la musica Suno. Nella scheda di ogni modello trovi il suo ID e i parametri della richiesta.

I nuovi utenti ricevono un credito di prova di 0,10 USD. Il costo dipende dal modello e dall’utilizzo. [Confronta i prezzi](https://www.cometapi.com/it/pricing/).

## Integrazioni

Le [guide all’integrazione](https://apidoc.cometapi.com/it/integrations) spiegano come collegare CometAPI a Dify, LiteLLM, LlamaIndex e altri strumenti.

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## Community e assistenza

Fai una domanda su [Discord](https://discord.com/invite/HMpuV6FCrG) o scrivici a [support@cometapi.com](mailto:support@cometapi.com).

Puoi segnalare un problema o condividere un esempio su [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions). Prima di aprire una pull request, consulta le linee guida per i contributi del repository.

**[Crea una chiave API](https://www.cometapi.com/console/token) · [Leggi la guida](https://apidoc.cometapi.com/it/overview/quick-start)**
