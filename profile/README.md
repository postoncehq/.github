<p align="center"><img src="banner.png" alt="PostOnce social media MCP servers for Claude, ChatGPT, Cursor and Codex" width="100%"></p>

**MCP servers and skills that let AI agents write, publish and schedule social media posts.** Each repo connects Claude, ChatGPT, Cursor, Codex or any MCP client to one platform through its official API via [PostOnce](https://postonce.to?utm_source=github&utm_campaign=org-profile), and ships Agent Skills for writing content that works there. No scraping, no browser automation, no developer app.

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

Setup for every client: [postonce.to/integrations](https://postonce.to/integrations?utm_source=github&utm_campaign=org-profile) · Try PostOnce free for 7 days, no card.
