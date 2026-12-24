# EZpresence MCP server

Schedule and publish Instagram, TikTok and YouTube posts from Claude, ChatGPT and other AI apps.

EZpresence is a social media calendar and scheduler for small businesses, freelancers and agencies. This is its hosted MCP server: connect it to your AI assistant and run your social media from the chat.

- **Server URL:** `https://mcp.ezpresence.com` (Streamable HTTP)
- **Auth:** OAuth sign-in with your EZpresence account. No API key.
- **Platforms:** Instagram, TikTok and YouTube. Facebook is coming soon.
- **Pricing:** works on the Free plan. [See plans](https://www.ezpresence.com/pricing)
  - **Free:** 1 brand, 20 posts and stories a month
  - **Plus:** $10 a month, up to 5 brands, unlimited posts
  - **Max:** $30 a month, up to 20 brands, with 10,000 Studio Credits a month for making videos and images
- **Help:** https://www.ezpresence.com/mcp/help
- **Website:** https://www.ezpresence.com/mcp

This repository holds only this README and the registry entry (`server.json`). EZpresence is a hosted service; its code is not open source.

## Connect

**Claude:** open [EZpresence in Claude's directory](https://claude.ai/plugins/id/plugin_017C1fxqVRy2Q3tBec11nRV6), choose Add, then Connect, and sign in.

**ChatGPT:** open [EZpresence in ChatGPT's directory](https://chatgpt.com/plugins/plugin_asdk_app_6b12d49eead08191aa9972dfcf5afa10), choose Connect, and sign in.

**Claude Code:**

```
claude mcp add --transport http ezpresence https://mcp.ezpresence.com
```

**Gemini, Grok, Cursor, n8n and others:** add `https://mcp.ezpresence.com` as a custom MCP server and sign in. Step-by-step: https://www.ezpresence.com/mcp#connect

## What you can ask

- "What's going out this week for my brand?"
- "Schedule my latest video to Instagram and TikTok on Thursday at 6pm."
- "Which post got the most views this month?"

By default, every post is shown to you as a preview first: the platforms, the brand's local time and the exact text. Nothing goes out until you say yes.

## Tools

### Brands and account

- `ezpresence_get_me` - your profile, plan and settings
- `ezpresence_update_me` - change your profile settings, such as timezone
- `ezpresence_list_brands` - your brands, their timezones and connected accounts
- `ezpresence_get_brand` - one brand's details
- `ezpresence_create_brand` - add a brand
- `ezpresence_update_brand` - change a brand's details
- `ezpresence_connect_platform` - get a sign-in link to connect Instagram, TikTok or YouTube
- `ezpresence_disconnect_platform` - remove a connected account, after you approve

### Posts

- `ezpresence_list_posts` - what is planned, published or failed
- `ezpresence_get_post` - one post's details and its status on each platform
- `ezpresence_preview_post` - prepare a new post or an edit, for you to approve
- `ezpresence_preview_posts` - prepare 2 to 50 posts in one go, for you to approve
- `ezpresence_preview_delete_post` - prepare a deletion, for you to approve
- `ezpresence_confirm` - carry out what was previewed

### Media library

- `ezpresence_list_media` - find a video or photo in the library
- `ezpresence_get_media` - one item's details
- `ezpresence_upload_media` - add files, or import them from public links
- `ezpresence_complete_upload` - finish an upload
- `ezpresence_list_media_usage` - see what takes up space and what is still in use
- `ezpresence_delete_media` - prepare deleting items, for you to approve

### Performance

- `ezpresence_get_performance` - how a brand is doing
- `ezpresence_get_performance_timeline` - results over time
- `ezpresence_list_post_performance` - compare posts
- `ezpresence_get_post_performance` - one post's results
- `ezpresence_refresh_performance` - ask the platforms for fresh numbers

### Weekly streak

- `ezpresence_get_streak` - see your weekly posting streak
- `ezpresence_start_streak` - start one

## Support

contact@ezpresence.com · [Help](https://www.ezpresence.com/mcp/help#get-help) · [Privacy](https://www.ezpresence.com/privacy-policy) · [Terms](https://www.ezpresence.com/terms-of-service)
