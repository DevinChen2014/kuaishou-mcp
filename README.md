# 快手 MCP | Kuaishou MCP | Kwai MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-devinchen2014-kuaishou-mcp-8b420571/badge.svg)](https://www.tensorblock.co/mcp/servers/github-devinchen2014-kuaishou-mcp-8b420571)

LobeHub 用户请使用 [LobeHub setup / 接入说明](LOBEHUB.md)，包含专属官网入口、认证和来源配置。

This public repository provides public connection docs and MCP metadata for a hosted 快手 MCP / Kuaishou MCP / Kwai MCP service by SocialDataX.

If you are looking for a 快手 MCP, Kuaishou MCP, or Kwai MCP for social media research workflows, this repository includes:

- public MCP metadata and client configuration examples
- the hosted `streamable-http` endpoint for clients that support remote MCP
- an `mcp-remote` fallback example for command/stdio-only MCP clients

The business implementation is privately hosted. This repository exposes only the public connection surface for social media content intelligence workflows.

<!-- release-status:start -->
## Recorded release status

- Local metadata: `0.1.3` with 17 tracked tools. Local metadata alone does not establish publication.
- Hosted production: `0.1.3` with 17 tools; recorded verification on `2026-10-11 19:32` (Asia/Shanghai).
- Official MCP Registry: `0.1.3` (`active`); recorded verification on `2026-10-11 19:32` (Asia/Shanghai).
- Registry evidence: [version-specific Registry record](https://registry.modelcontextprotocol.io/v0.1/servers/com.52choujiang%2Fkuaishou-insights/versions/0.1.3).
- These are recorded observations, not a fresh live check. Public GitHub, npm, and other distribution channels require their own verification.
<!-- release-status:end -->

## Search Aliases

Common search phrases for this MCP service:

- `快手 MCP`
- `快手 热榜 MCP`
- `快手 搜索建议 MCP`
- `快手 数据 MCP`
- `快手 作品 MCP`
- `快手 评论 MCP`
- `快手 达人 MCP`
- `Kuaishou MCP`
- `Kuaishou hot search MCP`
- `Kuaishou data MCP`
- `Kuaishou work research MCP`
- `Kuaishou comments MCP`
- `Kuaishou creator MCP`
- `Kwai MCP`
- `Kwai data MCP`

## Service

- Hosted MCP endpoint: `https://mcp.socialdatax.com/kuaishou/mcp`
- Hosted transport: `streamable-http`
- Authentication: `Authorization: Bearer <SOCIALDATAX_API_KEY>`
- Product: `SocialDataX` / `社媒数据助手`
- Website and API Key access: <https://socialdatax.com/ai?from=github>
- Registry name: `com.52choujiang/kuaishou-insights`
- Future registry name: `com.socialdatax/kuaishou-insights`

## Platform MCP

Use the hosted `streamable-http` endpoint directly from clients that support authenticated remote MCP. For clients that only support command/stdio MCP servers, use `mcp-remote` as a local compatibility proxy.

## Workflow Scope

This MCP service is designed for social media content intelligence workflows. It does not provide account login, posting, editing, liking, commenting, or other account actions.

Supported workflows include:

- Query the current API Key account's SocialDataX points balance / 积分余额、剩余积分或点数.
- Read the current Kuaishou / 快手 short-video hot search list.
- Get Kuaishou / 快手 search suggestions for a keyword from the normal search box; this is not a video/work or user search.
- Search Kuaishou works by keyword or phrase; when a work link, `photo_id`, or search result `share_url` is already available, use the corresponding detail or comment tool; supports `page_token` continuation; do not pass `page`.
- Search Kuaishou users by keyword or phrase; when a profile link or `user_id` is already available, use the corresponding profile or creator work-list tool; supports `page_token` continuation; do not pass `page`.
- Resolve a Kuaishou work page link, short link, or share text into structured work details.
- Read work details when the caller already has a `photo_id`.
- Fetch paginated first-level comments for comment analysis.
- Fetch paginated replies under a first-level comment.
- Read creator profile data from a non-empty `user_id`, profile link, short link, or share text. Live/fw-user profile shares are supported for profile data; successful results return a reusable non-empty `user_id`.
- Fetch creator work lists from a non-empty `user_id`, or from a profile link, short link, or share text that resolves directly to a non-empty `user_id`. For live/fw-user profile shares, call creator profile first and use the returned non-empty `user_id`.
- Submit a work video speech-to-text transcript task; the submit call may wait up to 240 seconds, and unfinished jobs should continue polling the same `job_id` until terminal.

## Tools

| Tool | Public purpose |
| --- | --- |
| `socialdatax_get_points_balance` | Query the current API Key account's SocialDataX points balance / 积分余额、剩余积分或点数. |
| `kuaishou_get_hot_search_list` | Fetch the current Kuaishou / 快手 short-video hot search list. |
| `kuaishou_search_suggestions` | Get Kuaishou / 快手 search suggestions for a keyword from the normal search box; not for video/work or user search. |
| `kuaishou_search_videos` | Search Kuaishou works by keyword or phrase. Use this tool when the user needs works found by a search term; when a work link, `photo_id`, or search result `share_url` is already available, use the corresponding detail or comment tool. Supports `page_token` continuation; do not pass `page`. |
| `kuaishou_search_users` | Search Kuaishou users by keyword or phrase. Use this tool when the user needs users found by a search term; when a profile link or `user_id` is already available, use the corresponding profile or creator work-list tool. Supports `page_token` continuation; do not pass `page`. |
| `kuaishou_get_video_detail_by_photo_id` | Fetch structured video or image/gallery work details when the caller already has a `photo_id`. |
| `kuaishou_get_video_detail_by_url` | Resolve a Kuaishou work page link, short link, or share text into structured video or image/gallery work details. |
| `kuaishou_get_video_comments_by_photo_id` | Fetch paginated first-level comments when the caller already has a `photo_id`. |
| `kuaishou_get_video_comments_by_url` | Fetch paginated first-level comments directly from a Kuaishou work page link, short link, or share text. |
| `kuaishou_get_video_comment_replies_by_comment_id` | Fetch paginated replies under a first-level comment by `photo_id` and `comment_id`. |
| `kuaishou_get_user_info_by_user_id` | Fetch creator profile data when the caller already has a non-empty `user_id`. |
| `kuaishou_get_user_info_by_profile_url` | Resolve a Kuaishou profile link, including live/fw-user profile shares, short link, or share text into creator profile data; successful results return a reusable non-empty `user_id`. |
| `kuaishou_get_user_posted_videos_by_user_id` | Fetch a paginated list of works published by a creator when the caller already has a non-empty `user_id`. |
| `kuaishou_get_user_posted_videos_by_profile_url` | Fetch a paginated list of works published by a creator from a profile link, short link, or share text that resolves directly to a non-empty `user_id`; for live/fw-user profile shares, call creator profile first and use the returned non-empty `user_id`. |
| `kuaishou_submit_video_speech_text_by_video_url` | Submit a work video speech-to-text transcript task from a work page link, short link, or share text. The submit call may wait up to 240 seconds; if unfinished, continue polling the same `job_id` until terminal. |
| `kuaishou_submit_video_speech_text_by_photo_id` | Submit a work video speech-to-text transcript task from a `photo_id`. The submit call may wait up to 240 seconds; if unfinished, continue polling the same `job_id` until terminal. |
| `kuaishou_get_video_speech_text_job` | Check a work video speech-to-text transcript job using a valid `job_id` supplied by the user, or a `job_id` returned by a submit tool; this tool does not accept `photo_id` or work links and does not create a new task. Each call waits up to 240 seconds. If unfinished, continue querying the same `job_id` until terminal. This v1 surface returns transcript plus content context, not summary. |

## Quick Start

For clients that support authenticated `streamable-http`, use the hosted endpoint directly:

```json
{
  "mcpServers": {
    "socialdatax-kuaishou": {
      "type": "streamable_http",
      "url": "https://mcp.socialdatax.com/kuaishou/mcp",
      "headers": {
        "Authorization": "Bearer <SOCIALDATAX_API_KEY>"
      }
    }
  }
}
```

A ready-to-copy example is available in [`examples/streamable_http_config.json`](examples/streamable_http_config.json).

For command/stdio-only MCP clients, use `mcp-remote`:

```json
{
  "mcpServers": {
    "socialdatax-kuaishou": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.socialdatax.com/kuaishou/mcp",
        "--header",
        "Authorization: Bearer <SOCIALDATAX_API_KEY>"
      ]
    }
  }
}
```

Claude Code can use remote HTTP directly:

```bash
claude mcp add --transport http socialdatax-kuaishou https://mcp.socialdatax.com/kuaishou/mcp --header 'Authorization: Bearer ${SOCIALDATAX_API_KEY}'
```

Persist `SOCIALDATAX_API_KEY` in the runtime environment or client Secret before restarting Claude Code.

Claude Desktop should use its remote MCP / Connectors UI when available. If a local configuration file in your version only supports command/stdio servers, use the `mcp-remote` fallback.

## Client Examples

Configuration examples are available in [examples](examples/):

- [Command/stdio fallback config](mcp.json)
- [Claude Desktop fallback config](examples/claude_desktop_config.json)
- [Cursor remote HTTP config](examples/cursor_mcp.json)
- [Codex remote HTTP config](examples/codex_config.toml)
- [Direct streamable HTTP config](examples/streamable_http_config.json)

## API Key

Request or manage API access from the product website:

<https://socialdatax.com/ai?from=github>

Use the key as a Bearer token in the `Authorization` request header. Do not commit real API Key values to code, docs, issues, or screenshots.

## Directory Metadata

Public metadata files in this repository:

- [server-card.json](server-card.json): directory-oriented metadata for the hosted service. Official MCP Registry publishing uses the private source repo's `registry/kuaishou/server.json` for the current `com.52choujiang/kuaishou-insights` entry.
- [mcp.json](mcp.json): generic command/stdio fallback config using `mcp-remote`.
- [glama.json](glama.json): Glama repository ownership metadata.
- [SUBMISSION_CHECKLIST.md](SUBMISSION_CHECKLIST.md): checklist for MCP directory submissions.

## License

The files in this public repository are released under the MIT License. The license covers the public documentation and configuration examples in this repository only. It does not cover the managed service implementation, hosted infrastructure, or any private backend code outside this repository.

## Gemini CLI extension

Install this service from its public GitHub repository:

```sh
gemini extensions install https://github.com/DevinChen2014/kuaishou-mcp
```

When prompted, enter your own `SOCIALDATAX_API_KEY`. Get a key from [SocialDataX](https://socialdatax.com/ai?from=github); business tool calls consume SocialDataX credits. The extension connects directly to the existing hosted MCP endpoint and does not include the private service implementation.

Verify the connection with `gemini mcp list`. To change the saved key, run:

```sh
gemini extensions config socialdatax-kuaishou
```
