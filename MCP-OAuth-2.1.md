# MCP OAuth 2.1

LobeHub supports OAuth 2.1 Authorization Code flow with PKCE for MCP plugins. Users only need the MCP server URL -- all OAuth metadata is auto-discovered.

---

## Quick Setup

1. Open Settings → MCP library → Add MCP Plugin
2. Paste the MCP server URL (e.g. `https://mcp.notion.com/mcp`)
3. If the server supports OAuth auto-discovery, click **Authorize**
4. Complete the OAuth flow in the popup window
5. The plugin is installed with server-side token storage

---

## Architecture

```
Frontend (OAuthConfig.tsx)
  → discoverOAuth (tRPC) → oauthDiscovery.ts (RFC 9728 + RFC 8414)
  → initiateOAuth (tRPC) → oauth.ts (PKCE + state storage)
  → Browser redirect to OAuth provider
  → /oauth/mcp-callback page → oauthCallback (tRPC) → exchangeCodeForTokens
```

## Key Files

| Layer | File |
|---|---|
| Discovery service | `src/server/services/mcp/oauthDiscovery.ts` |
| OAuth service | `src/server/services/mcp/oauth.ts` |
| OAuth tRPC router | `src/server/routers/tools/mcpOAuth.ts` |
| MCP tools tRPC router | `src/server/routers/tools/mcp.ts` (**oauthContext wiring**) |
| Client token injection | `src/libs/mcp/client.ts` (`tokenGetter`) |
| Server MCP wiring | `src/server/services/mcp/index.ts` (`MCPOAuthContext`, `getClient`) |
| UI (auto-discovery) | `src/features/PluginDevModal/MCPManifestForm/OAuthConfig.tsx` |
| Callback page | `src/app/[variants]/oauth/mcp-callback/page.tsx` |
| PKCE utils | `src/libs/mcp/pkce.ts` |
| DB schema | `packages/database/src/schemas/mcpOAuth.ts` (table `mcp_oauth_tokens`) |
| Transient state | `packages/database/src/schemas/oidc.ts` (table `oauth_handoffs`, reused) |
| Types | `src/libs/mcp/types.ts`, `packages/types/src/plugins/mcp.ts` |

---

## Redirect URI

The OAuth `redirect_uri` **MUST** be the LobeHub app's own callback URL, derived from `window.location.origin` at runtime:

```
${window.location.origin}/oauth/mcp-callback
```

The same `redirect_uri` is sent in both the **authorization request** (browser redirect) and the **token exchange** (server-side POST to token endpoint). The OAuth provider validates they match.

Do NOT use a hardcoded or external URL.

---

## Auto-Discovery Flow

1. `GET /.well-known/oauth-protected-resource` (RFC 9728) → authorization server URL + scopes
2. `GET /.well-known/oauth-authorization-server` (RFC 8414, OIDC fallback) → endpoints
3. `POST {registration_endpoint}` (RFC 7591) → dynamic client registration (optional)

Uses `@modelcontextprotocol/sdk` built-in functions (`discoverOAuthProtectedResourceMetadata`, `discoverAuthorizationServerMetadata`, `registerClient`).

If dynamic registration fails (no `registration_endpoint`), the UI prompts for manual Client ID entry.

---

## Client Authentication Modes

The `exchangeCodeForTokens` and `refreshOAuthToken` methods support three modes, selected by `token_endpoint_auth_methods_supported` from the authorization server metadata:

| Mode | Trigger | Auth header | Body |
|---|---|---|---|
| `client_secret_basic` | `clientSecret` + `client_secret_basic` in supported methods (or no methods advertised -- RFC 6749 default) | `Authorization: Basic base64(clientId:clientSecret)` | `client_id` + `grant_type` + other params |
| `client_secret_post` | `clientSecret` + `client_secret_basic` NOT in supported methods | (none) | `client_id` + `client_secret` + `grant_type` + other params |
| Public client | No `clientSecret` | (none) | `client_id` + `grant_type` + other params |

Content-Type for token endpoints is always `application/x-www-form-urlencoded`.

### How the method is selected

1. **Auto-discovery** (`oauthDiscovery.ts`) reads `token_endpoint_auth_methods_supported` from the authorization server's well-known metadata.
2. **UI** (`OAuthConfig.tsx`) forwards it to the `initiateOAuth` tRPC call.
3. **Server** stores it in the `oauthHandoffs` payload during `initiateOAuth`, then persists it to `mcp_oauth_tokens.serverMetadata`.
4. `exchangeCodeForTokens` and `refreshOAuthToken` read the supported methods and select the client auth mode.

---

## Provider Compatibility

| Provider | Auth method | Notes |
|---|---|---|
| Notion MCP | `client_secret_basic` | Working. Does NOT return `expires_in`; defaults to 1-hour expiry. |
| Context7 | `client_secret_post` | Working. Does not advertise `client_secret_basic`. |
| Tavily | `client_secret_basic` (advertised, broken) | Known fastmcp#214 bug: `Authorization: Basic` header is advertised but not parsed. Automatic fallback to `client_secret_post`. |
| Unadvertised | `client_secret_basic` (default) | RFC 6749 §2.3.1 default when no methods are advertised. |

### Automatic Fallback

When `client_secret_basic` is the primary method and the token endpoint returns 400 or 401, the code automatically retries with `client_secret_post`. This handles server-side parsing bugs (Tavily/fastmcp#214) without provider-specific detection.

---

## Token Expiry and Refresh

### Notion does not return `expires_in`

Some providers (Notion MCP) omit `expires_in` from their token response. The `computeExpiresAt` helper defaults to **1 hour** when `expires_in` is absent. Both `handleOAuthCallback` and `refreshOAuthToken` use this helper so tokens always have a non-null `expiresAt` in the database.

### Proactive Refresh

The `tokenGetter` in `MCPService.getClient()` triggers a refresh when **either**:
1. `token.expiresAt < Date.now()` -- known-expired token
2. `!token.expiresAt && !!token.refreshToken` -- unknown expiry with a refresh token available

If the refresh fails and the token is known-expired, the `tokenGetter` returns `undefined` (giving up). If expiry is unknown, it reuses the existing token as-is.

---

## 401 Retry Flow

When an MCP provider returns HTTP 401:
1. `MCPClient` calls `tokenGetter()` to obtain a fresh access token
2. Disconnects and reconnects the transport with the new token
3. Retries the original operation

This only works if `oauthContext` was passed → `tokenGetter` was created → `tokenGetter` can call `refreshOAuthToken()`.

---

## OAuth Context Wiring

Every tRPC procedure that handles OAuth MCP params must construct and pass `oauthContext` to `MCPService`. Without it, `getClient()` never creates a `tokenGetter`, and proactive refresh + 401 retry are both dead code.

```typescript
// MCPOAuthContext interface (src/server/services/mcp/index.ts)
interface MCPOAuthContext {
  oauthService: McpOAuthService;  // instantiated with ctx.serverDB
  pluginIdentifier: string;       // e.g. input.params.name
  userId: string;                 // ctx.userId!
}
```

The pattern applies to `callTool`, `listTools`, `listResources`, and `listPrompts` -- all four methods accept `oauthContext?` as their last parameter and forward it to `getClient()`.

---

## OAuth Handoff Payload

Stored in `oauthHandoffs` table during the OAuth flow:

```
{
  codeVerifier: string;     // PKCE code verifier
  clientId: string;         // OAuth client ID
  pluginIdentifier: string; // MCP plugin identifier
  redirectUri: string;      // MUST match authorization request
  tokenEndpoint: string;    // OAuth token endpoint URL
  userId: string;           // Authenticated user
}
```
