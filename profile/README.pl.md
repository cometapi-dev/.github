<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**Jedno API dla ponad 500 modeli AI**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · **Polski** · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[Szybki start](https://apidoc.cometapi.com/pl/overview/quick-start) · [Katalog modeli](https://www.cometapi.com/pl/models/) · [Cennik](https://www.cometapi.com/pl/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/pl/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

[CometAPI](https://www.cometapi.com/pl/) umożliwia generowanie tekstu, obrazów, filmów i dźwięku za pomocą jednego API. Jeśli korzystasz już z pakietu OpenAI SDK, wystarczy zmienić bazowy adres URL i klucz API, aby wywoływać zgodne modele.

## Wyślij pierwsze żądanie do API

1. [Zaloguj się lub załóż konto](https://www.cometapi.com/console/login), a następnie [utwórz klucz API](https://www.cometapi.com/console/token).
2. Zapisz klucz w zmiennej środowiskowej `COMETAPI_KEY`. Nie dodawaj klucza do repozytorium.
3. Uruchom poniższe polecenie, aby zobaczyć, jak `gpt-5-mini` odpowie na powitanie. [Zobacz przykłady w Pythonie i Node.js](https://apidoc.cometapi.com/pl/overview/quick-start).

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "Cześć!"}]}'
```

## Jak wybrać model

W [katalogu](https://www.cometapi.com/pl/models/) porównasz modele OpenAI, Anthropic, Google i innych dostawców. Do tworzenia tekstu wybierz model językowy, do generowania filmów wypróbuj Veo lub Kling, a do komponowania muzyki skorzystaj z Suno. Na stronie każdego modelu znajdziesz jego identyfikator i parametry żądania.

Nowi użytkownicy otrzymują 0,10 USD na testy. Koszt zależy od modelu i zakresu użycia. [Porównaj ceny](https://www.cometapi.com/pl/pricing/).

## Integracje

[Instrukcje integracji](https://apidoc.cometapi.com/pl/integrations) pokazują, jak połączyć CometAPI z narzędziami takimi jak Dify, LiteLLM i LlamaIndex.

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## Społeczność i pomoc

Zadaj pytanie na [Discordzie](https://discord.com/invite/HMpuV6FCrG) lub napisz na adres [support@cometapi.com](mailto:support@cometapi.com).

Zgłaszaj błędy i udostępniaj przykłady w [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions). Przed wysłaniem pull requesta zapoznaj się z zasadami współpracy w danym repozytorium.

**[Utwórz klucz API](https://www.cometapi.com/console/token) · [Przeczytaj instrukcję](https://apidoc.cometapi.com/pl/overview/quick-start)**
