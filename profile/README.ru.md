<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**Более 500 моделей ИИ через единый API**

[English](./README.md) · **Русский** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[Быстрый старт](https://apidoc.cometapi.com/ru/overview/quick-start) · [Каталог моделей](https://www.cometapi.com/ru/models/) · [Цены](https://www.cometapi.com/ru/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/ru/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

С помощью [CometAPI](https://www.cometapi.com/ru/) можно генерировать тексты, изображения, видео и аудио. Если вы уже используете OpenAI SDK, укажите `https://api.cometapi.com/v1` в качестве базового URL и передайте ключ CometAPI. Так вы сможете вызывать совместимые модели из своего приложения.

## Первый запрос к API

1. [Войдите в аккаунт или зарегистрируйтесь](https://www.cometapi.com/console/login) и [создайте ключ API](https://www.cometapi.com/console/token).
2. Сохраните ключ в переменной окружения `COMETAPI_KEY`. Не добавляйте его в репозиторий.
3. Выполните команду ниже, чтобы получить ответ от `gpt-5-mini`. [Примеры на Python и Node.js](https://apidoc.cometapi.com/ru/overview/quick-start).

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "Привет!"}]}'
```

## Как выбрать модель

В [каталоге](https://www.cometapi.com/ru/models/) можно сравнить модели OpenAI, Anthropic, Google и других разработчиков. Для работы с текстом подойдёт языковая модель. Для создания видео попробуйте Veo или Kling, а для генерации музыки — Suno. На странице модели указаны её идентификатор и параметры запроса.

При регистрации на счёт начисляется 0,10 USD для тестирования. Стоимость зависит от модели и объёма использования. [Сравнить цены](https://www.cometapi.com/ru/pricing/).

## Интеграции

В [руководствах по интеграции](https://apidoc.cometapi.com/ru/integrations) показано, как подключить CometAPI к Dify, LiteLLM, LlamaIndex и другим инструментам.

| Инструмент | Для чего он нужен |
|:--:|:--|
| <img src="../assets/integrations/dify.png" width="24" height="24" /><br/>**[Dify](https://github.com/langgenius/dify)** | Создание приложений и рабочих процессов с ИИ |
| <img src="../assets/integrations/litellm.png" width="24" height="24" /><br/>**[LiteLLM](https://github.com/BerriAI/litellm)** | Вызов языковых моделей через Python SDK или прокси с балансировкой нагрузки |
| <img src="../assets/integrations/langflow.png" width="24" height="24" /><br/>**[Langflow](https://github.com/langflow-ai/langflow)** | Визуальная разработка приложений с поиском по документам и несколькими агентами |
| <img src="../assets/integrations/llamaindex.png" width="24" height="24" /><br/>**[LlamaIndex](https://github.com/run-llama/llama_index)** | Подключение языковых моделей к собственным данным |
| <img src="../assets/integrations/activepieces.png" width="24" height="24" /><br/>**[Activepieces](https://github.com/activepieces/activepieces)** | Автоматизация рабочих процессов и интеграция сервисов |
| <img src="../assets/integrations/lobechat.png" width="24" height="24" /><br/>**[Lobe Chat](https://github.com/lobehub/lobe-chat)** | Чат с языковыми моделями и поддержкой мультимодальных запросов |
| <img src="../assets/integrations/flowise.png" width="24" height="24" /><br/>**[Flowise](https://github.com/FlowiseAI/Flowise)** | Визуальная сборка приложений и агентов на базе LangChain |
| <img src="../assets/integrations/ragflow.png" width="24" height="24" /><br/>**[RAGFlow](https://github.com/infiniflow/ragflow)** | Поиск по документам и генерация ответов на основе найденных данных |
| <img src="../assets/integrations/camel.png" width="24" height="24" /><br/>**[CAMEL-AI](https://github.com/camel-ai/camel)** | Разработка и исследование систем с несколькими агентами |
| <img src="../assets/integrations/continue.png" width="24" height="24" /><br/>**[Continue](https://github.com/continuedev/continue)** | Помощь в написании кода в VS Code и средах разработки JetBrains |
| <img src="../assets/integrations/portkey.png" width="24" height="24" /><br/>**[Portkey Gateway](https://github.com/Portkey-AI/gateway)** | Маршрутизация запросов к моделям и отслеживание их выполнения |

## Сообщество и поддержка

Задайте вопрос в [Discord](https://discord.com/invite/HMpuV6FCrG) или напишите нам на [support@cometapi.com](mailto:support@cometapi.com).

В [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions) можно сообщить об ошибке или поделиться примером. Перед отправкой pull request ознакомьтесь с правилами выбранного репозитория.

**[Создать ключ API](https://www.cometapi.com/console/token) · [Открыть руководство](https://apidoc.cometapi.com/ru/overview/quick-start)**
