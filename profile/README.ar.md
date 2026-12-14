<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**أكثر من 500 نموذج ذكاء اصطناعي عبر واجهة برمجة واحدة**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · **العربية** · [ไทย](./README.th.md)

[البدء السريع](https://apidoc.cometapi.com/ar/overview/quick-start) · [دليل النماذج](https://www.cometapi.com/ar/models/) · [الأسعار](https://www.cometapi.com/ar/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/ar/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

<div dir="rtl">

تتيح لك [CometAPI](https://www.cometapi.com/ar/) إنشاء النصوص والصور ومقاطع الفيديو والصوت عبر واجهة برمجة واحدة. إذا كنت تستخدم حزمة OpenAI SDK، يمكنك استدعاء النماذج المتوافقة بتغيير عنوان URL الأساسي ومفتاح API.

## إرسال طلبك الأول

1. [سجّل الدخول أو أنشئ حسابًا](https://www.cometapi.com/console/login)، ثم [أنشئ مفتاح API](https://www.cometapi.com/console/token).
2. احفظ المفتاح في متغير البيئة `COMETAPI_KEY` وتجنّب إضافته إلى مستودع الشيفرة.
3. نفّذ الأمر التالي لترى كيف يردّ `gpt-5-mini` على تحيتك. [اطّلع على أمثلة باستخدام Python وNode.js](https://apidoc.cometapi.com/ar/overview/quick-start).

</div>

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "مرحبًا!"}]}'
```

<div dir="rtl">

## اختيار النموذج

يمكنك مقارنة نماذج OpenAI وAnthropic وGoogle وغيرها في [دليل النماذج](https://www.cometapi.com/ar/models/). اختر نموذجًا لغويًا لكتابة النصوص، وجرّب Veo أو Kling لإنشاء مقاطع الفيديو، أو Suno لتأليف الموسيقى. ستجد معرّف كل نموذج ومعلمات الطلب في صفحته.

يحصل المستخدمون الجدد على رصيد تجريبي قدره 0.10 دولار أمريكي. تعتمد التكلفة على النموذج وحجم الاستخدام. [قارن الأسعار](https://www.cometapi.com/ar/pricing/).

## التكامل مع الأدوات

تشرح [أدلة التكامل](https://apidoc.cometapi.com/ar/integrations) كيفية ربط CometAPI بأدوات مثل Dify وLiteLLM وLlamaIndex.

<div dir="ltr">

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

</div>

## المجتمع والدعم

اطرح سؤالك على [Discord](https://discord.com/invite/HMpuV6FCrG) أو راسلنا على [support@cometapi.com](mailto:support@cometapi.com).

يمكنك الإبلاغ عن الأخطاء أو مشاركة الأمثلة على [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions). اطّلع على إرشادات المساهمة في المستودع المعني قبل إرسال طلب سحب.

**[إنشاء مفتاح API](https://www.cometapi.com/console/token) · [قراءة الدليل](https://apidoc.cometapi.com/ar/overview/quick-start)**

</div>
