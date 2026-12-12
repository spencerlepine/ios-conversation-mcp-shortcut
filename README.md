# MCP Voice Assistant (iOS Shortcut Boilerplate)

iCloud link: https://www.icloud.com/shortcuts/7974c501d3434b40a33f281836da9fab

![MCP Voice Assistant Demo](demo.gif)

A standalone, fork-able Apple Shortcut boilerplate that connects **ChatGPT** (via Apple's native **Use Model** action) to **any remote MCP (Streamable HTTP) server**—with **optional** authentication (no auth, Bearer / GitHub PAT, native OAuth Device Flow, or an optional OAuth 2.1 browser bridge).

All MCP JSON-RPC, SSE `data:` parsing, RFC 9728 / RFC 8414 `.well-known` discovery, RFC 8628 OAuth Device Flow, RFC 7591 dynamic client registration, and silent `refresh_token` renewal run **inside the Shortcut itself**.

## Files

- [`MCP Voice Assistant.shortcut`](./MCP%20Voice%20Assistant.shortcut) — Signed, import-ready Apple Shortcut for iOS/iPadOS/macOS.
- [`MCP Voice Assistant.xml`](./MCP%20Voice%20Assistant.xml) — Unsigned plist XML source for inspection, diffing, or remixing.

---

## Quick Start

1. **Requirements:** iOS / iPadOS / macOS 26+ with **Apple Intelligence & ChatGPT** enabled in **Settings > Apple Intelligence & Siri > ChatGPT**.
2. **Import:** Open [`MCP Voice Assistant.shortcut`](./MCP%20Voice%20Assistant.shortcut) on iOS (AirDrop / Files) or macOS (double-click).
3. **Run:** By default, `MCP_ENDPOINT` points to `https://mcp.deepwiki.com/mcp` (a public, unauthenticated remote MCP server), so you can start talking right away with zero setup.
4. **Talk:** Speak naturally (e.g., *"What tools do you have?"* or *"Ask DeepWiki about facebook/react"*). Say **"stop"**, **"cancel"**, **"exit"**, **"quit"**, **"goodbye"**, or **"never mind"** (or dismiss dictation) to end the session.

---

## Configuration

All server-specific settings live in **six `Text` variables at the top of the shortcut**:

| Variable | Default | Purpose |
| --- | --- | --- |
| `SHORTCUT_NAME` | `MCP Voice Assistant` | Exact name of the shortcut in Apple Shortcuts (used for notifications and optional `shortcuts://` callbacks). |
| `MCP_ENDPOINT` | `https://mcp.deepwiki.com/mcp` | Any remote Streamable HTTP MCP endpoint URL (supports both `application/json` and `text/event-stream`). |
| `OAUTH_CLIENT_ID` | `OPTIONAL` | Optional OAuth App / GitHub App `client_id` for native **OAuth Device Flow** (RFC 8628). |
| `OAUTH_SCOPE` | `repo read:user` | Optional space-separated OAuth scopes used during Device Flow. |
| `OAUTH_LOGIN_URL` | `OPTIONAL` | Optional browser PKCE bridge URL if your server uses an external OAuth 2.1 callback bridge. |
| `AUTH_STORAGE_KEY` | `mcp.auth.v1` | Global Stored Content key where the Bearer/OAuth JSON token bundle is persisted. |

---

## Using with GitHub MCP (`https://api.githubcopilot.com/mcp/`)

GitHub's official remote MCP server works with this boilerplate in two ways:

### Option A: GitHub Personal Access Token (Fastest — Zero App Setup)
1. Change `MCP_ENDPOINT` at the top of the shortcut to:
   ```text
   https://api.githubcopilot.com/mcp/
   ```
2. Run the shortcut. Because GitHub MCP returns `401 Unauthorized`, the shortcut automatically opens the **Authentication Menu**.
3. Choose **Paste Token / GitHub PAT** and paste your GitHub PAT (`ghp_...` or `github_pat_...`).
4. Run the shortcut again and start asking about your repos, issues, or PRs.

### Option B: Native OAuth Device Flow (RFC 8628 — No Bridge Server Needed)
GitHub's `.well-known/oauth-authorization-server/login/oauth` metadata advertises `device_authorization_endpoint` (`https://github.com/login/device/code`) and `token_endpoint` (`https://github.com/login/oauth/access_token`).
1. Create a **GitHub OAuth App** (or **GitHub App**) with **Device Flow** enabled and copy its `Client ID`.
2. Set `MCP_ENDPOINT` to `https://api.githubcopilot.com/mcp/` and `OAUTH_CLIENT_ID` to your Client ID (or enter it when prompted).
3. Run the shortcut and choose **Sign in via OAuth Device Flow**:
   - The shortcut discovers GitHub's endpoints via `.well-known`, requests a `user_code`, copies it to your clipboard, and opens `github.com/login/device` in Safari.
   - Paste the code, authorize, return to Shortcuts, and tap **OK** to exchange the `device_code` for your `access_token`.

---

## Architecture

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Shortcut as MCP Voice Assistant (Shortcuts)
    participant MCP as Remote MCP Server
    participant IdP as OAuth 2.1 / GitHub OAuth
    participant LLM as ChatGPT (Use Model)

    User->>Shortcut: Run Shortcut
    Shortcut->>Shortcut: Check Input / Clipboard / Stored Content (AUTH_STORAGE_KEY)
    Shortcut->>MCP: POST MCP_ENDPOINT tools/list (optional Bearer token)
    MCP-->>Shortcut: JSON or SSE (data:) response

    alt result.tools missing & refresh_token stored
        Shortcut->>MCP: GET /.well-known/oauth-protected-resource
        Shortcut->>IdP: GET /.well-known/oauth-authorization-server (+ optional /register)
        Shortcut->>IdP: POST token_endpoint (grant_type=refresh_token)
        IdP-->>Shortcut: New access_token
        Shortcut->>MCP: Retry POST tools/list
    end

    alt result.tools still missing
        Shortcut->>User: Auth Menu (Paste Token/PAT, OAuth Device Flow, Optional Bridge, Clear Auth, Cancel)
    end

    loop Up to 20 Voice Turns
        User->>Shortcut: Dictate Text
        loop Up to 5 Tool Hops per Turn
            Shortcut->>LLM: Prompt + ToolsJson + History
            LLM-->>Shortcut: tool_call or final reply
            alt tool_call
                Shortcut->>MCP: POST MCP_ENDPOINT tools/call
                MCP-->>Shortcut: JSON or SSE tool result
            else final reply
                Shortcut->>User: Speak Text
            end
        end
    end
```

---

## Platform Notes (Apple Shortcuts Limits)

1. **Stateless Streamable HTTP (`Mcp-Session-Id`):** Apple Shortcuts' **Get Contents of URL** action returns the HTTP response body only and does not expose `POST` response headers. Stateless remote MCP servers (such as GitHub MCP and DeepWiki MCP) work out of the box; stateful servers that require capturing an `Mcp-Session-Id` header from `initialize` cannot be used without a stateless proxy.
2. **OAuth 2.1 Browser PKCE (`S256` & Loopback Redirects):** Apple Shortcuts' **Hash** action outputs lowercase hex rather than raw binary bytes, and Shortcuts cannot bind a local `127.0.0.1` HTTP callback server. For servers that do not support **Bearer/PAT** or **OAuth Device Flow** (RFC 8628), you can optionally point `OAUTH_LOGIN_URL` at an external PKCE callback bridge that hands a `{ "access_token": "..." }` JSON bundle back via clipboard or `shortcuts://run-shortcut?name=...&input=clipboard`.

---

## Troubleshooting

- **ChatGPT Not Available:** Ensure ChatGPT is enabled in **Settings > Apple Intelligence & Siri > ChatGPT**, or reset permissions under the shortcut's **(i) Info > Privacy > Reset Privacy**.
- **Switching MCP Servers:** If you previously saved a token for another server, run the shortcut and choose **Clear Saved Auth** (or change `AUTH_STORAGE_KEY`).

## Resources

- https://www.reddit.com/r/mcp/comments/1xlx9qo/i_made_an_iosmacos_shortcut_that_discovers_mcp/

- https://www.icloud.com/shortcuts/a38cb4a66ec74df7bc272b809ad60c6f

- https://www.icloud.com/shortcuts/001b10d5ff594f11b89c4f74464a0c02

- https://www.icloud.com/shortcuts/e5e7483841e444d1ac05a0659e63e58c

- https://www.icloud.com/shortcuts/0a89670ebc1c4da8a717bed79c0201b8