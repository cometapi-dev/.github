<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**1 つの API で 500 以上の AI モデルを利用**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · **日本語**<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[クイックスタート](https://apidoc.cometapi.com/ja/overview/quick-start) · [モデル一覧](https://www.cometapi.com/ja/models/) · [料金](https://www.cometapi.com/ja/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/ja/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

[CometAPI](https://www.cometapi.com/ja/) では、テキスト、画像、動画、音声を扱うモデルを 1 つの API から利用できます。すでに OpenAI SDK をお使いの場合は、ベース URL と API キーを変更すると、互換性のあるモデルを呼び出せます。

## 最初のリクエストを送信する

1. [ログインまたは新規登録](https://www.cometapi.com/console/login)を済ませ、[API キーを作成します](https://www.cometapi.com/console/token)。
2. キーを環境変数 `COMETAPI_KEY` に保存します。キーはリポジトリにコミットしないでください。
3. 以下のコマンドを実行して、挨拶に対する `gpt-5-mini` の応答を確認します。[Python と Node.js のサンプルを見る](https://apidoc.cometapi.com/ja/overview/quick-start)

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "こんにちは！"}]}'
```

## モデルを選ぶ

[モデル一覧](https://www.cometapi.com/ja/models/)では、OpenAI、Anthropic、Google などのモデルを比較できます。文章の生成には言語モデルを、動画の生成には Veo や Kling を、音楽の生成には Suno をお試しください。モデル ID とリクエストのパラメーターは、各モデルの詳細ページで確認できます。

新規ユーザーには 0.10 米ドル分のお試しクレジットが付与されます。料金はモデルと利用量によって異なります。[料金を比較する](https://www.cometapi.com/ja/pricing/)

## ツールとの連携

[連携ガイド](https://apidoc.cometapi.com/ja/integrations)では、Dify、LiteLLM、LlamaIndex などのツールから CometAPI を利用する方法を紹介しています。

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## コミュニティとサポート

ご質問は [Discord](https://discord.com/invite/HMpuV6FCrG) または [support@cometapi.com](mailto:support@cometapi.com) までお寄せください。

不具合の報告やサンプルの共有には [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions) をご利用ください。プルリクエストを送る前に、各リポジトリの貢献ガイドをご確認ください。

**[API キーを作成する](https://www.cometapi.com/console/token) · [入門ガイドを読む](https://apidoc.cometapi.com/ja/overview/quick-start)**
