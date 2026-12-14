<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**ใช้โมเดล AI กว่า 500 โมเดลผ่าน API เดียว**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · **ไทย**

[คู่มือเริ่มต้น (ภาษาอังกฤษ)](https://apidoc.cometapi.com/overview/quick-start) · [รายการโมเดล](https://www.cometapi.com/th/models/) · [ราคา](https://www.cometapi.com/th/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/th/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

[CometAPI](https://www.cometapi.com/th/) ช่วยให้คุณสร้างข้อความ รูปภาพ วิดีโอ และเสียงผ่าน API เดียว หากใช้ OpenAI SDK อยู่แล้ว คุณสามารถเรียกใช้โมเดลที่รองรับได้โดยเปลี่ยน URL หลักและคีย์ API

## ส่งคำขอแรกผ่าน API

1. [เข้าสู่ระบบหรือสมัครบัญชี](https://www.cometapi.com/console/login) แล้ว[สร้างคีย์ API](https://www.cometapi.com/console/token)
2. เก็บคีย์ไว้ในตัวแปรสภาพแวดล้อม `COMETAPI_KEY` อย่าเพิ่มคีย์ลงในที่เก็บโค้ด
3. เรียกใช้คำสั่งด้านล่างเพื่อดูว่า `gpt-5-mini` ตอบคำทักทายของคุณอย่างไร [ดูตัวอย่าง Python และ Node.js (ภาษาอังกฤษ)](https://apidoc.cometapi.com/overview/quick-start)

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "สวัสดี!"}]}'
```

## เลือกโมเดล

เปรียบเทียบโมเดลจาก OpenAI, Anthropic, Google และผู้ให้บริการรายอื่นได้ใน[รายการโมเดล](https://www.cometapi.com/th/models/) เลือกโมเดลภาษาสำหรับสร้างข้อความ ลองใช้ Veo หรือ Kling สำหรับสร้างวิดีโอ และใช้ Suno สำหรับสร้างเพลง ดูรหัสโมเดลและพารามิเตอร์ที่ใช้ส่งคำขอได้ในหน้ารายละเอียดของแต่ละโมเดล

ผู้ใช้ใหม่จะได้รับเครดิตทดลองใช้มูลค่า 0.10 ดอลลาร์สหรัฐ ค่าใช้จ่ายขึ้นอยู่กับโมเดลและปริมาณการใช้งาน [เปรียบเทียบราคา](https://www.cometapi.com/th/pricing/)

## เชื่อมต่อกับเครื่องมืออื่น

[คู่มือการเชื่อมต่อ (ภาษาอังกฤษ)](https://apidoc.cometapi.com/integrations) อธิบายวิธีใช้ CometAPI ร่วมกับ Dify, LiteLLM, LlamaIndex และเครื่องมืออื่น ๆ

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## ชุมชนและการสนับสนุน

สอบถามได้ทาง [Discord](https://discord.com/invite/HMpuV6FCrG) หรือส่งอีเมลมาที่ [support@cometapi.com](mailto:support@cometapi.com)

แจ้งข้อผิดพลาดหรือแบ่งปันตัวอย่างได้ใน [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions) ก่อนส่ง Pull Request โปรดอ่านแนวทางการมีส่วนร่วมของแต่ละโครงการ

**[สร้างคีย์ API](https://www.cometapi.com/console/token) · [อ่านคู่มือ (ภาษาอังกฤษ)](https://apidoc.cometapi.com/overview/quick-start)**
