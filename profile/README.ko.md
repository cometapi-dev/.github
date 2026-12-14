<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**하나의 API로 500개 이상의 AI 모델 사용하기**

[English](./README.md) · **[Русский](./README.ru.md)** · **한국어** · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[빠른 시작](https://apidoc.cometapi.com/ko/overview/quick-start) · [모델 목록](https://www.cometapi.com/ko/models/) · [요금](https://www.cometapi.com/ko/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/ko/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

[CometAPI](https://www.cometapi.com/ko/) 하나로 텍스트, 이미지, 동영상, 오디오 모델을 사용할 수 있습니다. 이미 OpenAI SDK를 사용 중이라면 기본 URL과 API 키를 바꿔 호환되는 모델을 호출할 수 있습니다.

## 첫 API 요청 보내기

1. [로그인하거나 가입](https://www.cometapi.com/console/login)한 후 [API 키를 만드세요](https://www.cometapi.com/console/token).
2. 키를 `COMETAPI_KEY` 환경 변수에 저장하세요. 키를 저장소에 커밋하지 마세요.
3. 아래 명령을 실행하면 `gpt-5-mini`가 인사에 답합니다. [Python 및 Node.js 예제 보기](https://apidoc.cometapi.com/ko/overview/quick-start)

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "안녕하세요!"}]}'
```

## 모델 선택하기

[모델 목록](https://www.cometapi.com/ko/models/)에서 OpenAI, Anthropic, Google 등 다양한 제공업체의 모델을 비교해 보세요. 텍스트에는 언어 모델을, 동영상 생성에는 Veo나 Kling을, 음악 생성에는 Suno를 사용할 수 있습니다. 각 모델 페이지에서 모델 ID와 요청 매개변수를 확인하세요.

신규 사용자에게는 미화 0.10달러의 체험 크레딧이 제공됩니다. 요금은 모델과 사용량에 따라 달라집니다. [요금 비교하기](https://www.cometapi.com/ko/pricing/)

## 도구 연동

[연동 가이드](https://apidoc.cometapi.com/ko/integrations)에서 Dify, LiteLLM, LlamaIndex 등과 CometAPI를 연결하는 방법을 확인하세요.

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## 커뮤니티 및 지원

[Discord](https://discord.com/invite/HMpuV6FCrG)에서 질문하거나 [support@cometapi.com](mailto:support@cometapi.com)으로 문의해 주세요.

[GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions)에서 버그를 신고하거나 예제를 공유할 수 있습니다. 풀 리퀘스트를 보내기 전에 해당 저장소의 기여 가이드를 확인해 주세요.

**[API 키 만들기](https://www.cometapi.com/console/token) · [시작 가이드 보기](https://apidoc.cometapi.com/ko/overview/quick-start)**
