# Glasna MCP Server

[![Glasna MCP MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/ru.glasna/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/ru.glasna/mcp)

Remote **Streamable HTTP** [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[Glasna Business API](https://business.glasna.ru/mcp)**.

Connect AI agents and IDEs (Claude Code, Cursor, Windsurf, Cline, Roo Code, n8n) directly to **31 tools** for image generation & editing, video generation & dubbing, Suno / Lyria music, TTS/STT, 3D modeling & pipelines, OCR PDF parsing, balance checks, and free upfront RUB cost estimation — **no local Node.js/Python install required**, billed in Russian rubles without VPN.

## Endpoint & Authentication

- **Transport:** `streamable-http`
- **Endpoint:** `https://business.glasna.ru/v1/mcp`
- **Protocol versions:** `2025-06-18`, `2025-03-26`, `2024-11-05`
- **Authentication:** `Authorization: Bearer gl-...` (API key created in [Glasna Business Cabinet](https://business.glasna.ru/cabinet); supports scoped keys, per-key RUB balance, and daily/monthly limits)
- **Discovery card:** [`https://business.glasna.ru/.well-known/mcp.json`](https://business.glasna.ru/.well-known/mcp.json)
- **OpenAPI 3.1:** [`https://business.glasna.ru/openapi.json`](https://business.glasna.ru/openapi.json)
- **Agent Skill (`SKILL.md`):** [`https://business.glasna.ru/SKILL.md`](https://business.glasna.ru/SKILL.md)

## Quick Connect

### Claude Code

```bash
claude mcp add --transport http glasna https://business.glasna.ru/v1/mcp \
  --header "Authorization: Bearer gl-..."
```

### Cursor / Windsurf / Cline (`mcp.json`)

```json
{
  "mcpServers": {
    "glasna": {
      "url": "https://business.glasna.ru/v1/mcp",
      "headers": {
        "Authorization": "Bearer gl-..."
      }
    }
  }
}
```

### n8n

Use the **MCP Client** node with:
- **Endpoint:** `https://business.glasna.ru/v1/mcp`
- **Authentication:** Header Auth (`Authorization: Bearer gl-...`)

## Available Tools (31)

All generative tools support `estimate_only: true` for a free RUB cost estimate before charging. The `get_balance`, `list_models`, `estimate_cost`, `list_image_presets`, and `list_voices` tools are always free.

| Tool | Description |
| --- | --- |
| `get_balance` | Показать баланс аккаунта/ключа API в рублях, текущее удержание и расход за сегодня, месяц и 30 дней. |
| `list_models` | Список доступных ключу моделей и цен в рублях (LLM, картинки, видео, музыка, голос, 3D, OCR, эмбеддинги, реранк). |
| `estimate_cost` | Бесплатный предрасчёт стоимости любой операции (chat, image, video, video_swap, video_avatar, video_dub, music, tts, stt, 3d, ocr, embeddings, rerank) в рублях без списания и без запуска. |
| `list_image_presets` | Список 14 готовых пресетов/фильтров обработки фото (для параметра preset в edit_image) с ценами в рублях. |
| `generate_image` | Сгенерировать картинку по текстовому описанию (Nano Banana 3, GPT Image 2.6 / 2, Seedream 5.5, FLUX 3 Klein, Recraft V4.1, Ideogram V4.6, Grok Imagine и др.). |
| `edit_image` | Отредактировать фото по промпту или готовому пресету (preset из list_image_presets). |
| `remove_background` | Удалить фон с изображения и вернуть PNG с прозрачным альфа-каналом (Nano Banana 3). |
| `upscale_image` | Повысить разрешение и детализацию фото (KIE Image Upscale 1x–8x, Recraft Crisp, Nano Banana 3 Upscale). |
| `get_image_task` | Проверить статус асинхронной задачи генерации/правки/апскейла картинки (id вида img-…). |
| `generate_video` | Запустить генерацию видео (Kling 4.5 / 4.0 (720p, 1080p, 4K, HDR) / 3.0 Turbo, Seedance 2.6 / 1080p / 4K / Flash / 2.5, MAGI-2 1080p, Veo 3.1 / Fast / Lite, Hailuo H3 Max, Runway Gen-4.5, Vidu Q4, Grok Imagine Video 1.5, Wan 3.0 и др.). Возвращает task_id (vid_…), статус проверять через get_video_task. |
| `upscale_video` | Апскейл видео до 1080P, 2K или 4K (kie-video-upscale, до 60 с и 50 МБ). Возвращает task_id (vup_…). |
| `swap_video_character` | Замена героя и перенос движений в видео (Wan 2.2 Animate 720p до 15 с, Flash Swap 480p/720p до 120 с, HappyWan Motion Control 480p/720p/1080p до 45 с с 0–6 фото и/или prompt и generate_audio). Возвращает task_id (vsw_…). |
| `create_talking_avatar` | Говорящий аватар по фото и аудио (InfiniteTalk 480p/720p до 120 с, HappyWan Talking Avatar 480p–1080p до 45 с). Возвращает task_id (vav_…). |
| `dub_video` | Перевод и многоголосый дубляж видео с клонированием голоса каждого спикера и опциональным липсинком (glasna-dub, до 300 с). Возвращает task_id (vdub_…). |
| `get_video_task` | Проверить статус любой видео-задачи (vid_…, vup_…, vsw_…, vav_…, vdub_…) и получить ссылку на готовый MP4. |
| `generate_music` | Генерация музыки Suno V6.1 / V6 / Wild / Mini (идея, свои стихи, инструментал, продление extend, кавер cover), Google Lyria 4 (lyria-4), MiniMax Music 3.0 (minimax-music-3.0) и ElevenLabs Music (elevenlabs-music, 5–300 с). Возвращает task_id (mus_…). |
| `separate_music_stems` | Разделить трек Suno или аудиофайл на 2 дорожки (вокал + минус) или мультистем до 12 дорожек. Возвращает task_id (mus_…). |
| `convert_music_wav` | Конвертировать трек или стем Suno в WAV без потерь. Возвращает task_id (mus_…). |
| `replace_music_section` | Заменить фрагмент песни Suno (не меньше 10 с) по audio_id готового трека или своему аудио. Возвращает task_id (mus_…). |
| `add_music_vocals` | Наложить вокал Suno на инструментальную дорожку (минус). Возвращает task_id (mus_…). |
| `add_music_instrumental` | Наложить инструментальную аранжировку Suno на вокальную дорожку. Возвращает task_id (mus_…). |
| `create_music_persona` | Создать постоянную персону артиста (persona_id) из готового трека Suno для повторного использования стиля голоса (бесплатно). |
| `get_music_task` | Проверить статус задачи генерации музыки, стемов или WAV (Suno / Google Lyria 4) по task_id (mus_…) и получить ссылки на аудио. |
| `list_voices` | Показать сохранённые голоса-клоны аккаунта (voice_…) и встроенные русские голоса Fish Audio. |
| `text_to_speech` | Озвучить текст (Fish Audio S3 Pro и S2.1 Pro, ElevenLabs Eleven v4 / Turbo, MAI-Voice 2.1, Grok Voice). Поддерживает сохранённые голоса voice_…. Возвращает метаданные и audio-блок base64. |
| `transcribe_audio` | Расшифровать аудио/видеозапись в текст или субтитры (Scribe v3 / v2, MAI-Transcribe 2.5, Nemotron, Whisper) через file_id, audio_url или audio_base64. |
| `generate_3d` | Создать или обработать 3D-модель (генерация по тексту/1–8 фото, покраска, ретопология, UV, риггинг, анимация, конвертация, анализ/ремонт/цветная 3MF 3D-печать). Возвращает task_id (3d_…). |
| `get_3d_task` | Проверить статус генерации 3D-модели (3d_…) и получить ссылки на скачивание файлов. Для meshy-print-analyze распарсенный JSON-отчёт о пригодности к 3D-печати возвращается сразу в поле report. |
| `create_3d_pipeline` | Запустить пайплайн 3D в один запрос (0 ₽ сверху к сумме шагов): пресеты print-stl, print-3mf, game-fbx, character-animated, ecommerce-ar или кастомный steps. |
| `get_3d_pipeline` | Проверить статус 3D-пайплайна (3dp_…), состояние шагов и ссылки на готовые файлы/превью. |
| `parse_document` | Распознать PDF, скан (PNG/JPEG/WebP) или извлечь текст из DOCX/TXT/MD/CSV в Markdown или JSON. |

## Links

- **MCP Guide:** https://business.glasna.ru/mcp
- **For AI Agents:** https://business.glasna.ru/for-ai
- **API Docs (Markdown):** https://business.glasna.ru/docs.md
- **Catalog (`llms.txt`):** https://business.glasna.ru/llms.txt
- **Agent Skills Repo:** https://github.com/temalev/glasna-agent-skills
- **Support:** help@glasna.ru

## License

MIT
