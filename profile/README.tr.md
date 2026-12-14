<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**Tek bir API ile 500’den fazla yapay zekâ modeline erişin**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · **Türkçe** · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[Hızlı başlangıç](https://apidoc.cometapi.com/tr/overview/quick-start) · [Model kataloğu](https://www.cometapi.com/tr/models/) · [Fiyatlar](https://www.cometapi.com/tr/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/tr/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

[CometAPI](https://www.cometapi.com/tr/) ile metin, görsel, video ve ses üretmek için tek bir API kullanabilirsiniz. OpenAI SDK’sını zaten kullanıyorsanız uyumlu modelleri çağırmak için temel URL’yi ve API anahtarını değiştirmeniz yeterlidir.

## İlk API isteğinizi gönderin

1. [Oturum açın veya kaydolun](https://www.cometapi.com/console/login) ve [bir API anahtarı oluşturun](https://www.cometapi.com/console/token).
2. Anahtarı `COMETAPI_KEY` ortam değişkeninde saklayın. Anahtarı kod deponuza eklemeyin.
3. `gpt-5-mini` modelinin selamınıza nasıl yanıt verdiğini görmek için aşağıdaki komutu çalıştırın. [Python ve Node.js örneklerini inceleyin](https://apidoc.cometapi.com/tr/overview/quick-start).

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "Merhaba!"}]}'
```

## Model seçimi

[Model kataloğunda](https://www.cometapi.com/tr/models/) OpenAI, Anthropic, Google ve diğer sağlayıcıların modellerini karşılaştırabilirsiniz. Metin üretmek için bir dil modeli, video için Veo veya Kling, müzik içinse Suno kullanabilirsiniz. Her modelin sayfasında model kimliğini ve istek parametrelerini bulabilirsiniz.

Yeni kullanıcılara deneme için 0,10 ABD doları tutarında kredi verilir. Ücretler modele ve kullanım miktarına göre değişir. [Fiyatları karşılaştırın](https://www.cometapi.com/tr/pricing/).

## Entegrasyonlar

[Entegrasyon kılavuzlarında](https://apidoc.cometapi.com/tr/integrations) CometAPI’yi Dify, LiteLLM, LlamaIndex ve diğer araçlara nasıl bağlayacağınızı öğrenebilirsiniz.

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## Topluluk ve destek

Sorularınızı [Discord](https://discord.com/invite/HMpuV6FCrG) üzerinden sorabilir veya [support@cometapi.com](mailto:support@cometapi.com) adresine yazabilirsiniz.

Hataları bildirmek veya örnek paylaşmak için [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions) sayfasını kullanın. Pull request göndermeden önce ilgili deponun katkı kılavuzunu okuyun.

**[API anahtarı oluşturun](https://www.cometapi.com/console/token) · [Kılavuzu okuyun](https://apidoc.cometapi.com/tr/overview/quick-start)**
