# TikTok & TikTok Ad Library Scraper API

> Powered by **[Social Media Scraper](https://socialmediascraper.org/)** — 197 typed REST endpoints across 25 social platforms with uniform `x-api-key` auth, Hosted OAuth MCP (`https://socialmediascraper.org/mcp`), and official n8n / Dify / Postman integrations.

- **Interactive Endpoint Docs & Live Schema**: [https://socialmediascraper.org/apis/tiktok/](https://socialmediascraper.org/apis/tiktok/)
- **All 25 Platforms (197 Endpoints)**: [https://socialmediascraper.org/apis/](https://socialmediascraper.org/apis/)
- **Hosted OAuth MCP for Claude / ChatGPT / Cursor**: [https://socialmediascraper.org/mcp/](https://socialmediascraper.org/mcp/)
- **Runnable n8n Creator Workflows**: [creator-n8n-social-workflows](https://github.com/socialmediascraper-org/creator-n8n-social-workflows)

## Quickstart (`curl`)

```bash
curl -sS "https://api.socialmediascraper.org/v1/tiktok/profile?handle=duolingo" \
  -H "x-api-key: $SOCIALMEDIASCRAPER_API_KEY"
```

## Quickstart (Node.js / TypeScript)

```bash
npm install socialmediascraper-sdk
```

```js
import { SocialMediaScraper } from "socialmediascraper-sdk";

const sms = new SocialMediaScraper({
  apiKey: process.env.SOCIALMEDIASCRAPER_API_KEY,
});

const result = await sms.request("/v1/tiktok/profile", {
  query: Object.fromEntries(new URLSearchParams("handle=duolingo")),
});
console.log(result);
```

## No-Code & AI Agent Integrations

- **n8n Community Node**: [`n8n-nodes-socialmediascraper`](https://www.npmjs.com/package/n8n-nodes-socialmediascraper)
- **Dify Marketplace Plugin**: [marketplace.dify.ai/plugin/aistudio12/socialmediascraper](https://marketplace.dify.ai/plugin/aistudio12/socialmediascraper)
- **MCP Server**: `npx -y socialmediascraper-mcp` or Hosted OAuth at `https://socialmediascraper.org/mcp`
- **Postman All-198-Endpoint Collection**: [Run in Postman](https://www.postman.com/ningmeng8517-7869712/workspace/social-media-scraper-197-social-media-data-apis/overview)
