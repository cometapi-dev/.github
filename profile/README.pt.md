<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**Uma única API para mais de 500 modelos de IA**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · **Português** · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[Início rápido](https://apidoc.cometapi.com/pt/overview/quick-start) · [Catálogo de modelos](https://www.cometapi.com/pt/models/) · [Preços](https://www.cometapi.com/pt/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/pt/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

Com a [CometAPI](https://www.cometapi.com/pt/), você pode gerar texto, imagens, vídeos e áudio por meio de uma única API. Se já usa o SDK da OpenAI, basta trocar a URL base e a chave de API para fazer chamadas aos modelos compatíveis.

## Envie sua primeira solicitação

1. [Entre na sua conta ou cadastre-se](https://www.cometapi.com/console/login) e [crie uma chave de API](https://www.cometapi.com/console/token).
2. Salve a chave na variável de ambiente `COMETAPI_KEY`. Não inclua a chave no repositório.
3. Execute o comando abaixo para ver como o `gpt-5-mini` responde à sua saudação. [Veja exemplos em Python e Node.js](https://apidoc.cometapi.com/pt/overview/quick-start).

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "Olá!"}]}'
```

## Como escolher um modelo

No [catálogo](https://www.cometapi.com/pt/models/), você pode comparar modelos da OpenAI, da Anthropic, do Google e de outros provedores. Para gerar texto, escolha um modelo de linguagem. Para criar vídeos, experimente o Veo ou o Kling. Para música, experimente o Suno. A página de cada modelo mostra o ID e os parâmetros da solicitação.

Novos usuários recebem US$ 0,10 em créditos para testes. O custo varia de acordo com o modelo e o uso. [Comparar preços](https://www.cometapi.com/pt/pricing/).

## Integrações

Os [guias de integração](https://apidoc.cometapi.com/pt/integrations) mostram como conectar a CometAPI ao Dify, ao LiteLLM, ao LlamaIndex e a outras ferramentas.

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## Comunidade e suporte

Tire suas dúvidas no [Discord](https://discord.com/invite/HMpuV6FCrG) ou envie um e-mail para [support@cometapi.com](mailto:support@cometapi.com).

Use o [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions) para relatar problemas ou compartilhar exemplos. Antes de abrir um pull request, consulte as orientações de contribuição do repositório.

**[Criar uma chave de API](https://www.cometapi.com/console/token) · [Ler o guia](https://apidoc.cometapi.com/pt/overview/quick-start)**
