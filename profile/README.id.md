<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/cometapi_icon.png">
  <img src="../assets/cometapi_logo.png" height="68" alt="CometAPI">
</picture>

**Satu API untuk lebih dari 500 model AI**

[English](./README.md) · **[Русский](./README.ru.md)** · [한국어](./README.ko.md) · [Français](./README.fr.md) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Deutsch](./README.de.md) · [日本語](./README.ja.md)<br>
[Italiano](./README.it.md) · [Português](./README.pt.md) · [Türkçe](./README.tr.md) · **Bahasa Indonesia** · [Tiếng Việt](./README.vi.md) · [Polski](./README.pl.md) · [العربية](./README.ar.md) · [ไทย](./README.th.md)

[Panduan singkat](https://apidoc.cometapi.com/id/overview/quick-start) · [Katalog model](https://www.cometapi.com/id/models/) · [Harga](https://www.cometapi.com/id/pricing/)

[![Website](https://img.shields.io/badge/Website-cometapi.com-blue)](https://www.cometapi.com/id/?utm_source=github&utm_medium=readme&utm_campaign=badge)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-7289da?logo=discord&logoColor=white)](https://discord.com/invite/HMpuV6FCrG)
[![Twitter](https://img.shields.io/badge/Twitter-Follow%20Us-1da1f2?logo=x&logoColor=white)](https://x.com/cometapi2025)
[![GitHub](https://img.shields.io/badge/GitHub-CometAPI-333?logo=github&logoColor=white)](https://github.com/cometapi-dev)
[![YouTube](https://img.shields.io/badge/YouTube-CometAPI-red?logo=youtube&logoColor=white)](https://www.youtube.com/@CometAPI-Official)

</div>

---

Dengan [CometAPI](https://www.cometapi.com/id/), Anda dapat menghasilkan teks, gambar, video, dan audio melalui satu API. Jika Anda sudah menggunakan SDK OpenAI, cukup ganti URL dasar dan kunci API untuk memanggil model yang kompatibel.

## Kirim permintaan API pertama Anda

1. [Masuk atau buat akun](https://www.cometapi.com/console/login), lalu [buat kunci API](https://www.cometapi.com/console/token).
2. Simpan kunci di variabel lingkungan `COMETAPI_KEY`. Jangan sertakan kunci dalam repositori.
3. Jalankan perintah berikut untuk melihat tanggapan `gpt-5-mini` terhadap sapaan Anda. [Lihat contoh Python dan Node.js](https://apidoc.cometapi.com/id/overview/quick-start).

```bash
curl -X POST "https://api.cometapi.com/v1/chat/completions" \
  -H "Authorization: Bearer $COMETAPI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-5-mini", "messages": [{"role": "user", "content": "Halo!"}]}'
```

## Memilih model

Bandingkan model dari OpenAI, Anthropic, Google, dan penyedia lainnya di [katalog model](https://www.cometapi.com/id/models/). Gunakan model bahasa untuk membuat teks, Veo atau Kling untuk video, dan Suno untuk musik. Halaman setiap model mencantumkan ID model dan parameter permintaan.

Pengguna baru mendapatkan kredit uji coba sebesar 0,10 USD. Biaya bergantung pada model dan jumlah penggunaan. [Bandingkan harga](https://www.cometapi.com/id/pricing/).

## Integrasi

[Panduan integrasi](https://apidoc.cometapi.com/id/integrations) menjelaskan cara menghubungkan CometAPI dengan Dify, LiteLLM, LlamaIndex, dan alat lainnya.

[Dify](https://github.com/langgenius/dify) · [LiteLLM](https://github.com/BerriAI/litellm) · [Langflow](https://github.com/langflow-ai/langflow) · [LlamaIndex](https://github.com/run-llama/llama_index) · [Activepieces](https://github.com/activepieces/activepieces) · [Lobe Chat](https://github.com/lobehub/lobe-chat) · [Flowise](https://github.com/FlowiseAI/Flowise) · [RAGFlow](https://github.com/infiniflow/ragflow) · [CAMEL-AI](https://github.com/camel-ai/camel) · [Continue](https://github.com/continuedev/continue) · [Portkey Gateway](https://github.com/Portkey-AI/gateway)

## Komunitas dan dukungan

Ajukan pertanyaan di [Discord](https://discord.com/invite/HMpuV6FCrG) atau kirim email ke [support@cometapi.com](mailto:support@cometapi.com).

Laporkan masalah atau bagikan contoh di [GitHub Discussions](https://github.com/orgs/cometapi-dev/discussions). Sebelum mengajukan pull request, baca panduan kontribusi di repositori terkait.

**[Buat kunci API](https://www.cometapi.com/console/token) · [Baca panduan](https://apidoc.cometapi.com/id/overview/quick-start)**
