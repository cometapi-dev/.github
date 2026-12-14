<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**Une seule API pour plus de 500 modèles d’IA**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · **Français** · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[Démarrage rapide](https://apidoc.cometapi.com/fr/overview/quick-start) · [Catalogue des modèles](https://www.cometapi.com/fr/models/) · [Tarifs](https://www.cometapi.com/fr/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/fr/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

[CometAPI](https://www.cometapi.com/fr/) donne accès à des modèles de génération de texte, d’images, de vidéos et de sons via une seule API. Si vous utilisez déjà le SDK OpenAI, vous pouvez appeler les modèles compatibles en remplaçant l’URL de base et la clé API.

## Envoyer votre première requête

1. [Connectez-vous ou inscrivez-vous](https://www.cometapi.com/console/login), puis [créez une clé API](https://www.cometapi.com/console/token).
2. Enregistrez la clé dans la variable d’environnement `COMETAPI_KEY`. Ne l’ajoutez pas au dépôt.
3. Exécutez la commande ci-dessous pour obtenir une réponse de `gpt-5-mini` à votre message. [Voir les exemples en Python et Node.js](https://apidoc.cometapi.com/fr/overview/quick-start).

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "Bonjour !"}]}'
```

## Choisir un modèle

Le [catalogue](https://www.cometapi.com/fr/models/) permet de comparer les modèles d’OpenAI, d’Anthropic, de Google et d’autres fournisseurs. Pour générer du texte, choisissez un modèle de langage. Pour la vidéo, essayez Veo ou Kling, et pour la musique, Suno. Chaque fiche indique l’identifiant du modèle et les paramètres de la requête.

Les nouveaux utilisateurs bénéficient d’un crédit d’essai de 0,10 USD. Le coût dépend du modèle et de l’utilisation. [Comparer les tarifs](https://www.cometapi.com/fr/pricing/).

## Intégrations

Les [guides d’intégration](https://apidoc.cometapi.com/fr/integrations) expliquent comment connecter CometAPI à Dify, LiteLLM, LlamaIndex et à d’autres outils.

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## Communauté et assistance

Posez vos questions sur [Discord](https://discord.com/invite/HMpuV6FCrG) ou écrivez-nous à [support@cometapi.com](mailto:support@cometapi.com).

Signalez un bug ou partagez un exemple dans [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions). Avant d’ouvrir une pull request, consultez le guide de contribution du dépôt concerné.

**[Créer une clé API](https://www.cometapi.com/console/token) · [Consulter le guide](https://apidoc.cometapi.com/fr/overview/quick-start)**
