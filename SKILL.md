---
name: casttranscript
description: Resolve public podcast episodes (Apple Podcasts, Spotify, Castbox, iHeart, Acast, RSS), inspect transcription specs/pricing, and generate pre-parsed CastTranscript deep links using the public Streamable HTTP MCP server at https://casttranscript.com/mcp.
---

# CastTranscript Agent Skill

Use this skill when a user wants to:
- Transcribe a public podcast episode from Apple Podcasts, Spotify, Castbox, iHeart, Acast, or an RSS feed
- Convert MP3, M4A, WAV, FLAC, MP4, MOV, or WebM files into speaker-labeled transcripts, show notes, chapters, or verified `.srt`/`.vtt` subtitles
- Automate podcast RSS episode discovery inside Claude Code, Cursor, n8n, Make.com, or Zapier

## Remote MCP Endpoint (Zero API Key)
- **URL**: `https://casttranscript.com/mcp`
- **Transport**: Streamable HTTP (JSON-RPC 2.0)
- **Supported protocol versions**: `2025-06-18`, `2025-03-26`, `2024-11-05`

### Claude Code CLI
```bash
claude mcp add --transport http casttranscript https://casttranscript.com/mcp
```

### Cursor / Windsurf / Cline (`mcp.json`)
```json
{
  "mcpServers": {
    "casttranscript": {
      "url": "https://casttranscript.com/mcp"
    }
  }
}
```

## Available Tools
1. `find_podcast_episode({ url })` — Resolves an Apple Podcasts, Spotify, Castbox, or RSS link and returns show metadata, episode durations, and a ready-to-open pre-parsed transcription URL.
2. `get_transcription_guide()` — Returns live formats, 5 GB / 5h upload caps, free daily 10-min preview + 15 signup mins, exports (`TXT`, `MD` on Free; `SRT`, `VTT`, `PDF` on Paid), retention policy, and pricing (`$9` 6h, `$25` 20h, `$79` 80h non-expiring packs; Creator `$15/mo` 30h; Studio `$29/mo` 60h).
3. `get_sample_transcript()` — Fetches a complete public sample interview transcript with downloadable TXT/MD/SRT/VTT links.
4. `prepare_file_upload()` — Returns direct browser upload instructions for local audio/video files.

## Pre-Parsed Deep Links (For n8n / Make / Zapier / User Handoff)
Link directly to:
```text
https://casttranscript.com/?url=<URL_ENCODED_EPISODE_OR_FEED>
```
Opening this link selects the **Podcast link** tab automatically and resolves the episode immediately.

## Boundaries
- Public podcast RSS enclosures only (Spotify-exclusive DRM episodes require authorized local file upload).
- Audio sources are deleted after 72 hours; video sources after 24 hours.
- Support: `support@casttranscript.com` | Docs: `https://casttranscript.com/mcp` | Automation guide: `https://casttranscript.com/n8n-podcast-transcript-automation`
