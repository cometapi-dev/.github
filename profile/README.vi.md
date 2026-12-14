<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**Một API cho hơn 500 mô hình AI**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · [Bahasa Indonesia](./README.id.md) · **Tiếng Việt** · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[Bắt đầu nhanh](https://apidoc.cometapi.com/vi/overview/quick-start) · [Danh mục mô hình](https://www.cometapi.com/vi/models/) · [Bảng giá](https://www.cometapi.com/vi/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/vi/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

Với [CometAPI](https://www.cometapi.com/vi/), bạn có thể tạo văn bản, hình ảnh, video và âm thanh qua một API duy nhất. Nếu đã dùng SDK của OpenAI, bạn chỉ cần thay URL cơ sở và khóa API để gọi các mô hình tương thích.

## Gửi yêu cầu API đầu tiên

1. [Đăng nhập hoặc đăng ký](https://www.cometapi.com/console/login), sau đó [tạo khóa API](https://www.cometapi.com/console/token).
2. Lưu khóa vào biến môi trường `COMETAPI_KEY`. Không đưa khóa vào kho mã nguồn.
3. Chạy lệnh dưới đây để xem `gpt-5-mini` đáp lại lời chào của bạn. [Xem ví dụ với Python và Node.js](https://apidoc.cometapi.com/vi/overview/quick-start).

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "Xin chào!"}]}'
```

## Chọn mô hình

Trong [danh mục mô hình](https://www.cometapi.com/vi/models/), bạn có thể so sánh các mô hình của OpenAI, Anthropic, Google và những nhà cung cấp khác. Hãy chọn mô hình ngôn ngữ để tạo văn bản, Veo hoặc Kling để tạo video và Suno để tạo nhạc. Trang chi tiết của từng mô hình có ID mô hình và các tham số cần dùng khi gửi yêu cầu.

Người dùng mới được cấp 0,10 USD để dùng thử. Chi phí phụ thuộc vào mô hình và mức sử dụng. [So sánh giá](https://www.cometapi.com/vi/pricing/).

## Tích hợp

[Hướng dẫn tích hợp](https://apidoc.cometapi.com/vi/integrations) giải thích cách kết nối CometAPI với Dify, LiteLLM, LlamaIndex và các công cụ khác.

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## Cộng đồng và hỗ trợ

Đặt câu hỏi trên [Discord](https://discord.com/invite/HMpuV6FCrG) hoặc gửi email đến [support@cometapi.com](mailto:support@cometapi.com).

Bạn có thể báo lỗi hoặc chia sẻ ví dụ trên [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions). Trước khi gửi pull request, hãy đọc hướng dẫn đóng góp trong kho mã nguồn tương ứng.

**[Tạo khóa API](https://www.cometapi.com/console/token) · [Đọc hướng dẫn](https://apidoc.cometapi.com/vi/overview/quick-start)**
