# Houlens connector for Muse

Houlens (法レンズ) is a search service for Japanese case law and statutes, operated by Normantics Inc. (株式会社Normantics). This page documents the Houlens MCP server for the Muse Connector Platform.

## Connection

- MCP endpoint: `https://houlens.jp/api/mcp`
- Authentication: OAuth 2.1 authorization code flow with PKCE (`S256`). The server metadata is at `https://houlens.jp/.well-known/oauth-protected-resource` and `https://houlens.jp/.well-known/oauth-authorization-server`.
- Client identification: a Client ID Metadata Document, dynamic client registration, or a public client with an `https` redirect URI. Houlens does not issue client secrets (`token_endpoint_auth_method` is `none`).
- Scope: `mcp`
- Grant types: `authorization_code` and `refresh_token`

## Requirements

- A Houlens account with a paid subscription. Users sign in to Houlens with Google or with an email link.
- The service is for users in Japan and is provided in Japanese.
- Users must be 18 or older.

## Tools

All 14 tools are **Read** tools in the Muse classification. They search and return case law and statute data. No tool creates, changes, or deletes data, account state, or permissions, and no tool sends, shares, publishes, or pays for anything. Every tool declares `readOnlyHint: true` and `destructiveHint: false`.

| Tool | What it returns | Classification |
|---|---|---|
| `search_cases` | Cases that match a question or keywords, with the court, decision date, case number, and an excerpt | Read |
| `get_case` | The bibliographic data of one case | Read |
| `read_case_text` | A range of the decision text of one case | Read |
| `find_in_case` | The positions of a string in the decision text of one case | Read |
| `read_original_page` | An image of one page of the original PDF of a decision | Read |
| `get_similar_cases` | Cases similar to a given case | Read |
| `lookup_case_citation` | The case that matches a case number, or a court name and decision date | Read |
| `resolve_law_name` | Candidate statutes for a statute name or abbreviation | Read |
| `get_statute` | The text of a statute article as of a given date | Read |
| `list_statute_articles` | The article headings of a statute | Read |
| `compare_statute_revisions` | The text of a statute article before and after an amendment | Read |
| `search_statutes` | Statute articles that match a question | Read |
| `search_cases_and_statutes` | Cases and statute articles that match a question, in one call | Read |
| `get_coverage` | The range of cases and statutes that Houlens holds | Read |

`resolve_law_name`, `get_statute`, and `compare_statute_revisions` declare `openWorldHint: true`. The other tools declare `openWorldHint: false`.

The server returns search results and source texts only. It does not give legal advice or apply the law to a user's facts.

## Data sent to Houlens

Muse sends the tool arguments: search text, case IDs, case numbers, court names, dates, statute names, and article numbers. Search text can include words from the conversation. See the [privacy policy](https://houlens.jp/privacy) and the [terms of service](https://houlens.jp/terms).

## Support

https://houlens.jp/company/contact
