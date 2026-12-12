---
title: Agent Weasely
description: "A self-hosted AI workspace. Chat, build artifacts, publish them. Free models by default, bring your key if you want."
date: 2026-11-21
tags: ['ai', 'agents', 'cloudflare']
live_link: https://agent-weasely.dev-meetgor.workers.dev
hash: a988b79de42cf027785f445a75d3fb1dc709caf088605c5e38b76df23a17cdc3
slug: agent-weasely
type: projects
---
I wanted one place to chat with models, make small apps out of the answers, and ship them without copy pasting into five tabs. So I built Weasely.

It runs on a Cloudflare Worker. The free model list is fetched live from each provider, and if one is rate limited it falls back to the next one, so you mostly don't notice. Bring your own key for OpenRouter, Groq, Cerebras, DeepSeek and a few more if you want.

What it does:

- Streams chat over SSE, keeps the reasoning out of the actual answer
- Renders generated files in a sandboxed preview, copy or download them
- Agent mode with shell, file and MCP tools
- Publishes an artifact to GitHub Pages, a Worker or Cloudflare Pages in one click
- Remembers chats, notes and preferences per private session