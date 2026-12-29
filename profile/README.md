<p align="center"><img src="banner.png" alt="PostOnce social media MCP servers for Claude, ChatGPT, Cursor and Codex" width="100%"></p>

**MCP servers and skills that let AI agents write, publish and schedule social media posts.** Each repo connects Claude, ChatGPT, Cursor, Codex or any MCP client to one platform through its official API via [PostOnce](https://postonce.to?utm_source=github&utm_campaign=org-profile), and ships Agent Skills for writing content that works there. No scraping, no browser automation, no developer app.

**[Start free for 7 days, no card →](https://postonce.to?utm_source=github&utm_campaign=org-profile)** ![Used by thousands of creators](https://img.shields.io/endpoint?url=https%3A%2F%2Fpostonce.to%2Fapi%2Fpublic-stats%2Fbadge&style=flat-square)

[![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=org-profile) [![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=org-profile) [![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=org-profile) [![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=org-profile) [![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logoColor=white&logo=cursor)](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=org-profile) [![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-8E75B2?style=for-the-badge&logoColor=white&logo=googlegemini)](https://postonce.to/integrations/gemini?utm_source=github&utm_campaign=org-profile) [![Grok](https://img.shields.io/badge/Grok-000000?style=for-the-badge&logoColor=white&logo=x)](https://postonce.to/integrations/grok?utm_source=github&utm_campaign=org-profile) [![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logoColor=white&logo=n8n)](https://postonce.to/integrations/n8n?utm_source=github&utm_campaign=org-profile) [![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logoColor=white&logo=make)](https://postonce.to/integrations/make?utm_source=github&utm_campaign=org-profile) [![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logoColor=white&logo=zapier)](https://postonce.to/integrations/zapier?utm_source=github&utm_campaign=org-profile) [![Any MCP client](https://img.shields.io/badge/Any_MCP_client-1D4ED8?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/mcp?utm_source=github&utm_campaign=org-profile)

## What hosted PostOnce handles for you

| | |
| --- | --- |
| Approved platform apps | No developer app or platform review on your side. Connect your accounts and post. |
| Official APIs | Every post goes through each platform's official API. No scraping, no browser automation. |
| Retries | Temporary platform errors retry on their own, without posting twice. |
| Status per platform | Each post shows its status and live link on every platform. |

## Repos

| Platform | Repo | Skills for |
| --- | --- | --- |
| All 9 platforms | [postonce-skills](https://github.com/postoncehq/postonce-skills) | one post written natively for every platform, content calendars, hooks, viral formats |
| LinkedIn | [linkedin-mcp](https://github.com/postoncehq/linkedin-mcp) | posts, carousels, formatting, headlines, profile |
| Instagram | [instagram-mcp](https://github.com/postoncehq/instagram-mcp) | captions, carousels, Reel scripts, bios, hashtags |
| TikTok | [tiktok-mcp](https://github.com/postoncehq/tiktok-mcp) | scripts, hooks, captions, photo slideshows |
| YouTube | [youtube-mcp](https://github.com/postoncehq/youtube-mcp) | titles, descriptions, tags, scripts, Shorts, thumbnails |
| Facebook | [facebook-mcp](https://github.com/postoncehq/facebook-mcp) | Page posts, Reels, Page copy |
| X (Twitter) | [x-mcp](https://github.com/postoncehq/x-mcp) | tweets, threads, formatting, bios |
| Threads | [threads-mcp](https://github.com/postoncehq/threads-mcp) | posts, crossposts, bios |
| Bluesky | [bluesky-mcp](https://github.com/postoncehq/bluesky-mcp) | posts, bios, custom domain handles |
| Pinterest | [pinterest-mcp](https://github.com/postoncehq/pinterest-mcp) | pins, descriptions, keywords, boards, blog-to-pins |

Every repo also includes a content calendar skill that plans and schedules a few weeks of posts.

**Claude and ChatGPT:** add `https://postonce.to/mcp` as a custom connector and sign in with PostOnce.

**Claude Code:**

```bash
claude plugin marketplace add postoncehq/plugins
claude plugin install postonce@postoncehq
```

Setup for every client: [postonce.to/integrations](https://postonce.to/integrations?utm_source=github&utm_campaign=org-profile) · [Try PostOnce free for 7 days, no card](https://postonce.to?utm_source=github&utm_campaign=org-profile)
