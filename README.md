# AppInstitute (AppBuild.diy) MCP

Build and run no-code iOS, Android and web apps from your AI assistant.

The AppBuild.diy MCP server, presented on AppInstitute, connects ChatGPT, Claude or Cursor to your AppBuild.diy account. Describe a business and the assistant researches it, picks the right features, builds the app, brands it, sends push notifications and prepares the store listing. It can also wrap a deployed Lovable, Bolt or Replit project as a native app.

This repository is a listing and connection guide for the hosted AppInstitute (AppBuild.diy) MCP server. It contains no application source code.

## Connect

- **Remote MCP URL:** `https://wywxzbpuciavotvckkno.supabase.co/functions/v1/mcp-server`
- **Transport:** Streamable HTTP
- **Auth:** Account API key (no OAuth). Create a key in AppBuild.diy under API Keys (AI assistant tab) and send it as `Authorization: Bearer <key>` (an `X-API-Key: <key>` header also works). In ChatGPT custom connectors the dashboard shows the endpoint with `?key=<key>` appended.
- **Account:** Included on every AppBuild.diy plan, including the free plan. Sign up free at https://appbuild.diy/get-started.
- **Website / docs:** https://appinstitute.com/mcp/
- **Privacy:** https://appinstitute.com/privacy-policy/
- **Terms:** https://appinstitute.com/legals/

### Cursor

Add to `~/.cursor/mcp.json` (or the project's `.cursor/mcp.json`), or install the plugin from this repository:

```json
{
  "mcpServers": {
    "appinstitute": {
      "url": "https://wywxzbpuciavotvckkno.supabase.co/functions/v1/mcp-server",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

Replace `YOUR_API_KEY` with your own account key.

### Grok / Grok Bot

Add a custom MCP connector / plugin with the server URL `https://wywxzbpuciavotvckkno.supabase.co/functions/v1/mcp-server` and your API key.

### ChatGPT

In ChatGPT, add a custom connector (Plugins) with the server URL `https://wywxzbpuciavotvckkno.supabase.co/functions/v1/mcp-server` and your API key.

## Example prompts

- List my apps and show the build status of each.
- Build an app for Fade Room Barbers in Leeds with booking, a stamp card and push.
- Research this business and recommend an app plan: https://example.com
- Preview a push notification for my app before sending it.

## Demo video

https://appbuild.diy/__l5e/assets-v1/5595749f-8d3f-41aa-b67e-858f81cfc5f4/chatgpt-demo-web.mp4

## License

MIT. The files in this repository (manifests, configuration and documentation) are MIT licensed. The hosted AppInstitute (AppBuild.diy) service itself is a commercial product of AppInst Ltd and is governed by its own terms.
