# Waimaozu CRM MCP

Connect your AI agent to [Waimaozu CRM](https://waimaozu.com), a foreign-trade (export) B2B lead CRM with social prospecting. Search, create and update customer leads, log follow-ups, and push patrol reports — all scoped to your own account via your API key.

把 AI 智能体接进外贸族 CRM：外贸 B2B 客户线索管理 + 社媒获客。查询/新建/更新线索、记录跟进、推送巡查汇报，全部限定在你自己账号的数据范围内。

## Endpoint

- Remote MCP server (Streamable HTTP): `https://waimaozu.com/crm/mcp`
- Auth: `Authorization: Bearer <your API key>` — generate one in Waimaozu CRM Settings → API Keys. Guide: https://waimaozu.com/docs/api-key
- Official MCP Registry name: `com.waimaozu/waimaozu-crm`

## Tools

| Tool | Description |
|---|---|
| `get_context` | Pull workspace rules, pending boss instructions and approved outreach tasks |
| `search_leads` | Find leads by keyword, country or pipeline stage |
| `create_lead` | Add a prospect with automatic de-duplication by company and email |
| `update_lead` | Move stage, fill verified contact details, append notes |
| `log_followup` | Record outreach and replies on the lead timeline |
| `push_report` | Push patrol / post-preview reports, with pending-approval flag |

## Client config example

See `mcp-config.example.json`. Works with Cursor, Windsurf, VS Code and other MCP clients that support remote Streamable HTTP servers with custom headers.

## Security

Every operation is strictly scoped to the account that owns the API key. No data is shared across accounts. Privacy: https://waimaozu.com/privacy · Terms: https://waimaozu.com/terms

## License

MIT
