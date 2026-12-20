# CastTranscript MCP Server & Agent Skill
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-acs-del-casttranscript-mcp-7fca6338/badge.svg)](https://www.tensorblock.co/mcp/servers/github-acs-del-casttranscript-mcp-7fca6338)


[![npm version](https://img.shields.io/npm/v/@casttranscript/mcp)](https://www.npmjs.com/package/@casttranscript/mcp)
[![CastTranscript MCP server](https://glama.ai/mcp/servers/ACs-del/casttranscript-mcp/badge)](https://glama.ai/mcp/servers/ACs-del/casttranscript-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Public Streamable HTTP **Model Context Protocol (MCP)** server (`@casttranscript/mcp` on [npm](https://www.npmjs.com/package/@casttranscript/mcp)), downloadable **Agent Skill (`SKILL.md`)**, and **n8n RSS automation blueprint** for [CastTranscript](https://casttranscript.com/) — resolve public Apple Podcasts, Spotify, Castbox, iHeart, Acast, and RSS podcast episodes, inspect transcription specs/pricing, and hand off pre-parsed transcription links to AI assistants and automation pipelines.

- **Website**: https://casttranscript.com/
- **npm Package**: `npm install @casttranscript/mcp` ([npmjs.com/package/@casttranscript/mcp](https://www.npmjs.com/package/@casttranscript/mcp))
- **Remote MCP Endpoint**: `https://casttranscript.com/mcp` (Streamable HTTP JSON-RPC 2.0, **zero API key required**)
- **Agent Playbook (`SKILL.md`)**: https://casttranscript.com/SKILL.md
- **n8n Podcast Automation Guide**: https://casttranscript.com/n8n-podcast-transcript-automation
- **Comparisons**: [TurboScribe Alternative](https://casttranscript.com/turboscribe-alternative) · [Otter.ai Alternative for Podcasts](https://casttranscript.com/otter-ai-alternative-for-podcasts) · [Podsqueeze Alternative](https://casttranscript.com/podsqueeze-alternative)

## Quick Connect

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

## Exposed MCP Tools
1. `find_podcast_episode({ url })` — Resolves a public Apple Podcasts, Spotify, Castbox, iHeart, Acast, or RSS link into show metadata, episode durations, and a ready-to-transcribe deep link.
2. `get_transcription_guide()` — Returns supported formats (MP3/M4A/WAV/FLAC/MP4/MOV/WebM up to 5 GB & 5 hours), free allowance (daily 10-min preview + 15 signup mins), exports (TXT, MD, SRT, VTT), and non-expiring hour pack ($2.99–$79) & subscription ($15–$29/mo) pricing.
3. `get_sample_transcript()` — Inspects a complete public interview transcript with downloadable TXT/MD/SRT/VTT links.
4. `prepare_file_upload()` — Returns direct browser upload instructions for local recordings.

## n8n Podcast RSS Workflow
Import [`workflows/podcast-rss-to-transcript-workflow.json`](workflows/podcast-rss-to-transcript-workflow.json) into n8n to watch any podcast RSS feed, call `find_podcast_episode` over `POST https://casttranscript.com/mcp`, and post ready-to-transcribe `https://casttranscript.com/?url=<encoded>` deep links into Slack or Notion.

## License
MIT
