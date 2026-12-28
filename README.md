# Endless MCP

Connect your AI agent to [Endless](https://endless.app), the AI workspace for marketing teams and agencies.

Endless combines content creation, social research, and assets in one workspace. Marketing teams and agencies can reuse brand guidelines and manage shared credits.

This repository holds the configuration for the remote Endless MCP server and a skill that teaches an agent how to use its tools. The server runs at:

```text
https://mcp.endless.app
```

Transport: Streamable HTTP. Sign-in: OAuth with your Endless account. There is nothing to run locally and no API key. The MCP server is included in every plan, including Free.

## Install

### Antigravity

```bash
agy plugin install https://github.com/makingendless/endless-mcp
```

To sign in, open `/plugin` in `agy`, expand `endless` under Installed and choose **Sign in**. To add only the server, run `agy mcp add endless https://mcp.endless.app`.

### Gemini CLI

```bash
gemini extensions install https://github.com/makingendless/endless-mcp
```

Start `gemini` and run `/mcp auth endless` to sign in.

### Hermes Agent

```bash
hermes plugins install https://github.com/makingendless/endless-mcp --enable
hermes mcp login endless
```

The second command opens your browser to sign in. Start a new session afterwards. `plugin.json` marks the server as `untrusted`, so Hermes asks before it runs an Endless tool.

### Skill only

For any agent supported by [skills.sh](https://skills.sh):

```bash
npx skills add makingendless/endless-mcp
```

The skill needs the MCP server, so add that to your agent too.

### Claude Code

```bash
claude mcp add --transport http endless https://mcp.endless.app
```

Run `/mcp`, choose `endless` and sign in.

### Codex

```bash
codex mcp add endless --url https://mcp.endless.app
codex mcp login endless
```

### Clients that read an `mcpServers` file

```json
{
  "mcpServers": {
    "endless": {
      "url": "https://mcp.endless.app"
    }
  }
}
```

Use the address without a trailing slash or path. Steps for Claude, ChatGPT, VS Code and other clients: [endless.app/mcp](https://endless.app/mcp).

## Check the connection

Ask your agent: "Which Endless workspace am I using?" It calls `endless_workspace`, which is free.

## What your agent can do

| Task | Cost |
| --- | --- |
| Search and read assets, projects, chats and skills | Free |
| Import a link or upload a file | Free |
| Rename, organize, trash and restore assets; create and edit projects | Free |
| Create and edit skills, and save a project's rules | Free |
| Read, create, draw on and comment on canvases | Free |
| Read public profiles, posts, comments, trends and ad libraries | Credits |
| Transcribe a link or analyze a video | Credits |
| Generate images, video, speech, music and sound effects | Credits, quoted first |

Current plans and credits: [endless.app/pricing](https://endless.app/pricing).

## Access and data

- Every tool call goes to the hosted server at `mcp.endless.app` and acts as your Endless account, with the same permissions as in the app.
- The server can change your workspace: it can add, rename, organize and trash assets, create and edit projects and skills, and draw on canvases. Canvas edits cannot be undone. A changed skill keeps its previous version, which you can restore in Endless. Trashed assets can be restored until someone empties the trash.
- Generation, social reads, transcription and video analysis spend your workspace's credits.
- This repository contains configuration and instructions only. It has no executable code and stores no credentials.

Privacy policy: [endless.app/legal/privacy-policy](https://endless.app/legal/privacy-policy)<br>
Terms of service: [endless.app/legal/terms-of-service](https://endless.app/legal/terms-of-service)

## Files

| File | Used by |
| --- | --- |
| [`.antigravity-plugin/plugin.json`](./.antigravity-plugin/plugin.json), [`mcp_config.json`](./mcp_config.json) | Antigravity |
| [`gemini-extension.json`](./gemini-extension.json) | Gemini CLI |
| [`plugin.json`](./plugin.json), [`mcp.json`](./mcp.json) | Clients that support [Agent Plugins](https://agent-plugins.org) |
| [`.cursor-plugin/plugin.json`](./.cursor-plugin/plugin.json) | Cursor and Grok Build |
| [`skills/endless/SKILL.md`](./skills/endless/SKILL.md) | Any agent that supports [Agent Skills](https://agentskills.io) |

## Support

Email [support@endless.app](mailto:support@endless.app) or [open an issue](https://github.com/makingendless/endless-mcp/issues).

- [Endless MCP documentation](https://endless.app/docs/connect)
- [More client configs and REST API examples](https://github.com/makingendless/examples)
- [endless.app](https://endless.app)

## License

[MIT](./LICENSE). Endless is made by Endless Machine Corp.
