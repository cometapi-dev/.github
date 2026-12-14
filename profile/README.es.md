<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**Una sola API para más de 500 modelos de IA**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · **Español** · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[Inicio rápido](https://apidoc.cometapi.com/es/overview/quick-start) · [Catálogo de modelos](https://www.cometapi.com/es/models/) · [Precios](https://www.cometapi.com/es/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/es/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

[CometAPI](https://www.cometapi.com/es/) te permite trabajar con texto, imágenes, vídeo y audio desde una sola API. Si ya usas el SDK de OpenAI, puedes hacer llamadas a los modelos compatibles cambiando la URL base y la clave de API.

## Envía tu primera solicitud

1. [Inicia sesión o regístrate](https://www.cometapi.com/console/login) y [crea una clave de API](https://www.cometapi.com/console/token).
2. Guarda la clave en la variable de entorno `COMETAPI_KEY`. No la incluyas en el repositorio.
3. Ejecuta el siguiente comando para ver cómo responde `gpt-5-mini` a tu saludo. [Ver ejemplos en Python y Node.js](https://apidoc.cometapi.com/es/overview/quick-start).

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "¡Hola!"}]}'
```

## Cómo elegir un modelo

En el [catálogo](https://www.cometapi.com/es/models/) puedes comparar modelos de OpenAI, Anthropic, Google y otros proveedores. Para generar texto, elige un modelo de lenguaje. Para crear vídeos, prueba Veo o Kling, y para componer música, Suno. En la ficha de cada modelo encontrarás su identificador y los parámetros de la solicitud.

Los nuevos usuarios reciben 0,10 USD de crédito de prueba. El coste depende del modelo y del uso. [Comparar precios](https://www.cometapi.com/es/pricing/).

## Integraciones

Las [guías de integración](https://apidoc.cometapi.com/es/integrations) explican cómo conectar CometAPI con Dify, LiteLLM, LlamaIndex y otras herramientas.

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## Comunidad y soporte

Pregunta en [Discord](https://discord.com/invite/HMpuV6FCrG) o escríbenos a [support@cometapi.com](mailto:support@cometapi.com).

Puedes informar de errores o compartir ejemplos en [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions). Antes de abrir una pull request, consulta la guía de contribución del repositorio.

**[Crear una clave de API](https://www.cometapi.com/console/token) · [Leer la guía](https://apidoc.cometapi.com/es/overview/quick-start)**
