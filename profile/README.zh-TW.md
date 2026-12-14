<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**透過單一 API 使用超過 500 個 AI 模型**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · **繁體中文** · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[快速入門](https://apidoc.cometapi.com/zh-Hant/overview/quick-start) · [模型目錄](https://www.cometapi.com/zh-TW/models/) · [費用](https://www.cometapi.com/zh-TW/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/zh-TW/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

透過 [CometAPI](https://www.cometapi.com/zh-TW/)，你可以用同一個 API 處理文字、圖片、影片和音訊。如果你已經在使用 OpenAI SDK，只要變更 API 基底網址與金鑰，就能呼叫相容的模型。

## 送出第一個 API 請求

1. [登入或註冊帳號](https://www.cometapi.com/console/login)，再[建立 API 金鑰](https://www.cometapi.com/console/token)。
2. 將金鑰存放在環境變數 `COMETAPI_KEY` 中。請勿將金鑰提交至程式碼儲存庫。
3. 執行下方指令，看看 `gpt-5-mini` 如何回應你的問候。也可以參考 [Python 和 Node.js 範例](https://apidoc.cometapi.com/zh-Hant/overview/quick-start)。

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "你好！"}]}'
```

## 選擇模型

你可以在[模型目錄](https://www.cometapi.com/zh-TW/models/)比較 OpenAI、Anthropic、Google 等供應商的模型。處理文字可以選用語言模型，生成影片可以試試 Veo 或 Kling，創作音樂則可以使用 Suno。各模型的詳細頁面都列出了模型 ID 和請求參數。

新使用者可獲得 0.10 美元的試用額度。實際費用依模型和用量而定。[比較費用](https://www.cometapi.com/zh-TW/pricing/)

## 工具整合

[整合指南](https://apidoc.cometapi.com/zh-Hant/integrations)說明如何將 CometAPI 串接到 Dify、LiteLLM、LlamaIndex 等工具。

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## 社群與支援

歡迎在 [Discord](https://discord.com/invite/HMpuV6FCrG) 提問，或來信 [support@cometapi.com](mailto:support@cometapi.com)。

你可以在 [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions) 回報問題或分享範例。送出 Pull Request 前，請先閱讀該儲存庫的貢獻指南。

**[建立 API 金鑰](https://www.cometapi.com/console/token) · [閱讀入門指南](https://apidoc.cometapi.com/zh-Hant/overview/quick-start)**
