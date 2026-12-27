# GRAF — Gemini CLI Extension

Official read-only MCP extension for **GRAF** ([rec.2brain.pro](https://rec.2brain.pro)) — a meeting capture and transcription workspace for macOS and Windows (plus browser uploads) that turns calls in Zoom, Google Meet, Microsoft Teams, and Telegram into structured summaries and speaker-attributed transcripts.

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/yshishenya/graf-gemini-extension
```

Then inside Gemini CLI, authorize your GRAF account over OAuth 2.1 (no API keys required):

```text
/mcp auth graf
```

## По-русски (ГРАФ)

Официальное расширение GRAF для Gemini CLI с доступом только на чтение по OAuth 2.1. Ищите решения, задачи и точные цитаты с таймкодами по всем вашим расшифровкам и итогам встреч прямо из терминала.

Установить приложение GRAF (7 дней бесплатно, без карты): [rec.2brain.pro](https://rec.2brain.pro).

## Included Tools (Strictly Read-Only)

- `graf_status` — check connected workspace and available materials.
- `graf_list_meetings` — browse and filter meetings by title or date range.
- `graf_get_meeting` — inspect meeting details, speakers, and material readiness.
- `graf_get_summary` — read published meeting summaries with direct links back to GRAF.
- `graf_get_transcript` — read paginated speaker-attributed transcripts with timestamps.
- `graf_search` — full-text search across summaries and transcripts in English and Russian.

## Privacy & Participant Notice

- Meeting recording is performed separately in the GRAF desktop app with an explicit in-app recording notice, participant consent requirement (Terms of Service, Section 5), and a persistent visible recording indicator.
- All MCP tools in this extension are strictly read-only. Raw audio files are never exposed over MCP.
- Revoke access at any time in GRAF Settings → AI Agents.

## Links

- [GRAF Website](https://rec.2brain.pro)
- [MCP Documentation](https://rec.2brain.pro/help/mcp)
- [Privacy Policy](https://rec.2brain.pro/privacy#privacy-ai-agents)
- [Terms of Service](https://rec.2brain.pro/terms)
- Support: support@2brain.pro
