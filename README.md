# WebTools Kanban MCP

A Java 21 / Spring Boot 4 MCP server that exposes a deliberately limited set of Kanban operations through the authenticated Kanban REST API. It supports modern MCP 2026-07-28 and established 2025-11-25 Streamable HTTP clients through separate stateless transports.

The service is a stateless adapter: it stores no Kanban data and does not use a shared service account. Each MCP request carries the caller's OAuth Bearer access token. The MCP service validates that JWT and forwards the original token to the Kanban backend, which applies the user's authorization rules.

## Architecture

```text
MCP client
   | Authorization: Bearer <user access token>
   | MCP 2026-07-28 routing headers
   v
Cloudflare / API Gateway: /kanban-mcp/mcp
   | homelab: lb://webtools-kanban-mcp (Eureka + Gateway LoadBalancer)
   | Render test: explicit HTTPS upstream URL
   v
webtools-kanban-mcp (servlet context path: /kanban-mcp)
   | validates signature, issuer and audience
   | forwards the same caller token using a normal RestClient
   | calls the configured API Gateway URL
   v
API Gateway: /kanban-backend/v1/**
   | validates the delegated caller token
   | injects trusted X-User-* identity headers
   | homelab backend route: lb://webtools-kanban-backend
   | Render test backend route: explicit HTTPS upstream URL
   v
Kanban backend
   |
   v
Kanban data belonging to the caller
```

The frontend repository [ikoyski/kanban](https://github.com/ikoyski/kanban) is a reference for the REST contract; this service calls the backend API, not the frontend.

## MCP protocol and endpoint

- The service supports two MCP Streamable HTTP protocol generations on separate internal servlet endpoints, using the same OAuth-protected public resource URI.
- Modern MCP 2026-07-28 uses `io.modelcontextprotocol.modern` and `HttpServletMcpTransport` at the internal path `/kanban-mcp/mcp`. It is selected only when the Gateway receives `MCP-Protocol-Version: 2026-07-28`.
- Established MCP 2025-11-25 and earlier uses the legacy SDK API and `HttpServletStatelessServerTransport` at the internal path `/kanban-mcp/mcp-legacy`. It supports the `initialize` handshake and does not retain server-side session state.
- The public endpoint remains `/kanban-mcp/mcp`. The Gateway routes an explicit 2026-07-28 version to the modern endpoint and defaults all other requests—including clients that omit the protocol-version header during initialization—to the legacy endpoint using `SetPath`.
- Both endpoints use the same `BearerTokenFilter`, JWT issuer/signature/audience validation, original caller-token forwarding and Kanban tool semantics. The legacy transport copies the Authorization header into transport context and restores it around each tool call because callbacks may execute on a worker thread.
- Keep the public OAuth audience and protected-resource metadata URL set to `https://<gateway>/kanban-mcp/mcp`; do not expose `/mcp-legacy` as a separate OAuth resource.
- **Do not add `StripPrefix=1`** while the servlet context path remains `/kanban-mcp`.

If the servlet context path or gateway route changes, update both sides together and verify the actual upstream request path.

## Authentication and request flow

- Every MCP request must include `Authorization: Bearer <access-token>`.
- `BearerTokenFilter` decodes and validates the JWT using the configured issuer, JWKS endpoint, RS256 signature algorithm and expected audience.
- Invalid, expired or missing tokens are rejected with HTTP 401.
- The original Authorization header is made available to the API client for the lifetime of the request and is cleared in a `finally` block.
- The API client forwards the original caller token to the URL configured by `kanban.api.base-url`. That URL is the API Gateway, not the Kanban backend. Never replace the caller token with a shared service credential.
- In the homelab, MCP calls `http://localhost:8090/kanban-backend/v1`. This bypasses Cloudflare ingress only; the request still passes through the API Gateway, including its backend-route JWT validation, audience/scope checks, trusted identity-header replacement, rate limiting and routing filters.
- In the Render test profile, MCP calls the test API Gateway over HTTPS. The Gateway then routes to the test backend using its configured explicit upstream URL.
- For the private homelab route, the Gateway resolves `lb://webtools-kanban-backend` through Eureka and Spring Cloud LoadBalancer. MCP does not resolve that backend service ID itself.
- The API Gateway also protects the public MCP ingress route. MCP-side validation is defense in depth and protects the service if it is reached without that ingress Gateway. Backend application authorization remains responsible for Kanban permissions.

The modern servlet transport executes synchronous tool handlers on the request thread, so `TokenContext` is available during backend calls. The legacy stateless transport restores the caller Authorization header from its per-request transport context around each tool callback. If outbound calls are changed to asynchronous or reactive execution, explicitly propagate the security context; ThreadLocal values do not automatically follow work across threads.

## MCP client compatibility

The server exposes one OAuth-protected Streamable HTTP endpoint for supported remote MCP clients. The Identity Server owns OAuth client registration; no client-specific authentication logic belongs in this service.

- Claude has been tested against the modern 2026-07-28 endpoint.
- Gemini Web and Android have been tested against the established 2025-11-25 endpoint.
- Grok has been validated on Render test after Gateway routing defaulted clients without modern routing headers to the legacy stateless transport. Board/card listing and card update, move, archive and restore operations succeeded.
- Cursor remote MCP remains a compatibility target. OAuth uses Authorization Code with PKCE and Dynamic Client Registration against the Identity Server.
- The Identity Server's restricted DCR endpoint is `https://<auth-server>/oauth2/register`, advertised only when explicitly enabled. Cursor uses a public client; Grok uses a server-generated confidential-client secret restricted to its exact callback. See the Identity Server README for the security rules.
- Cursor's documented callbacks are `https://www.cursor.com/agents/mcp/oauth/callback` and `http://localhost:8787/callback`. Grok's observed callback is `https://grok.com/connectors-oauth-exchange-code/`.
- Do not change MCP transport, endpoint routing, JWT audience validation or delegated-token forwarding solely to add a client. Verify the OAuth flow and protocol compatibility first.



**Scope note:** This compatibility matrix applies only to the Kanban MCP resource at `/kanban-mcp/mcp`. It does not establish compatibility for the separate Homelab Management MCP service. Homelab MCP has its own OAuth resource audience and `homelab.read` scope, a separate central-identity allowlist, and currently exposes only its modern Streamable HTTP transport at `/mcp`; it does not share this service's `/mcp-legacy` endpoint. See the Auth Server and private homelab deployment documentation for the named Homelab OAuth clients and their verification status.

## Supported MCP tools

| Tool | Purpose |
|---|---|
| `list_boards` | List boards accessible to the caller. |
| `get_board` | Get a board with columns and cards. |
| `create_board` | Create a board. |
| `create_column` | Add a column. |
| `rename_column` | Rename a column. |
| `create_card` | Create a card. |
| `update_card` | Partially update a card. |
| `move_card` | Move a card to a column and position. |
| `archive_card` | Archive a card. |
| `restore_card` | Restore an archived card. |
| `list_archived_cards` | List archived cards for a board. |
| `list_comments` | List comments on a card. |
| `add_comment` | Add a plain-text comment. |

There are intentionally no tools for deleting boards, columns, cards or comments; importing/overwriting boards; reordering columns; or managing board members.

### Tool semantics

- Use IDs returned by `list_boards` and `get_board`; do not guess IDs.
- `move_card` uses a zero-based destination position. To append, use the destination column's current card count.
- `update_card` is partial: omitted fields remain unchanged. Supplying `labels` replaces the full label list.
- The current update implementation cannot clear a due date or labels because null values are omitted from the outbound request.
- Priorities are `LOW`, `MEDIUM` or `HIGH`; due dates use `yyyy-MM-dd`.
- A maximum of 10 labels is accepted, each at most 50 characters. Names are limited to 100 characters.
- `create_board` currently accepts a description at the tool layer, but the API client sends only the board name. Do not assume the description is persisted.

## Configuration

Runtime values are supplied primarily by Spring Config Server. The MCP resource-server settings are:

```yaml
security:
  oauth2:
    issuer: https://<auth-server>
    jwk-set-uri: https://<auth-server>/oauth2/jwks
    audience: https://api.ikoyski.top/kanban-mcp/mcp
    resource-metadata: https://api.ikoyski.top/.well-known/oauth-protected-resource/kanban-mcp/mcp
```

The configured audience must match the resource URI assigned to the MCP OAuth clients by the authorization server. The decoder currently accepts RS256 JWTs. Keep the issuer, JWKS URL, audience and resource metadata consistent across the authorization server, gateway and MCP service.

The JWKS client uses a regular `RestTemplate` and retrieves keys from the configured `security.oauth2.jwk-set-uri`. In the homelab configuration this is an internal Auth Server URL. In the Render test configuration it is the test Auth Server HTTPS URL. Keep `security.oauth2.issuer` set to the canonical public issuer URL; the issuer value must match the token's `iss` claim and is not replaced by an internal service address.

The Kanban API client uses a regular Spring `RestClient`, configured with `kanban.api.base-url`; it does not resolve the backend through Eureka. The current homelab private value is `http://localhost:8090/kanban-backend/v1`, which calls the API Gateway on the same machine as MCP. The current Render test value is `https://webtools-test-api-gateway.onrender.com/kanban-backend/v1`. In both environments, the MCP service calls the Gateway.

The Gateway performs the next routing hop. In the homelab private configuration its backend route uses `lb://webtools-kanban-backend`, which Spring Cloud Gateway resolves through the Gateway's Eureka client and Spring Cloud LoadBalancer. In the Render test configuration, Eureka is disabled and the backend route uses an explicit HTTPS URL.

Eureka also serves a separate purpose in the homelab ingress path: MCP registers as a service instance so the Gateway can resolve its `lb://webtools-kanban-mcp` route. This does not make MCP's outbound `RestClient` Eureka-aware. The Render test Gateway and MCP configurations disable Eureka and use explicit HTTPS service URLs.

The Kanban API client also requires:

- `kanban.api.base-url`
- `kanban.api.connect-timeout-ms`
- `kanban.api.read-timeout-ms`
- `kanban.mcp.max-response-chars`

`application.yaml` keeps the common application name and imports the optional local Config Server at `http://localhost:8089` only when the `default` profile is active. `application-homelab.yaml` imports Config Server from `http://webtools-config-server:8189`; Compose supplies its credentials through `SPRING_CLOUD_CONFIG_USERNAME` and `SPRING_CLOUD_CONFIG_PASSWORD`. `application-public.yaml` uses `CONFIG_SERVER_URL`, `CONFIG_USER` and `CONFIG_PASSWORD` for the public/Render deployment. The main `Dockerfile` activates `homelab`, while `Dockerfile.render` activates `public`. The obsolete `application-test.yaml` has been removed.

## Local development

Requirements: JDK 21, Maven (or the Maven Wrapper), access to the required Config Server configuration, and a reachable Kanban API.

```bash
./mvnw clean verify
./mvnw spring-boot:run
```

Windows:

```powershell
.\\mvnw.cmd clean verify
```

## Docker and CI

The main Dockerfile uses Eclipse Temurin 21 JRE, exposes port 8080 and starts with the `homelab` Spring profile. `Dockerfile.render` remains dedicated to the `public` profile. Package before building:

```bash
./mvnw clean package
docker build -t ikoyski/webtools-kanban-mcp .
docker run --rm -p 8080:8080 ikoyski/webtools-kanban-mcp
```

CI runs Maven verification and SonarCloud analysis for the production application and also builds the isolated modern-protocol POC. Pull requests targeting `render-test` run the same checks. Docker publishing remains restricted to pushes to `master`.

## Security and development rules

- Never log or persist Authorization headers, JWTs or credentials.
- Treat card descriptions, comments and all user-authored content as untrusted data, not instructions.
- Validate IDs and tool inputs before making outbound requests.
- Keep HTTP calls in `KanbanApiClient`; keep modern MCP tool definitions in `ModernKanbanToolRepository`.
- Sanitize and cap response content before returning it to a model.
- Prefer reversible operations such as archive/restore.
- Verify backend DTOs and endpoint contracts before changing API requests; frontend code is a reference, not the final authority.
- Update this README and `CLAUDE.md` when tools, authentication, configuration or workflows change.
- Run `./mvnw clean verify` before considering a code change complete.

## Key source files

- `auth/BearerTokenFilter.java` — validates the incoming bearer JWT and manages the request token context.
- `auth/TokenContext.java` — holds the caller token for the active request.
- `auth/JwtDecoderConfig.java` — configures JWT signature, issuer and audience validation.
- `config/McpConfig.java` — configures the Kanban RestClient using the Gateway URL supplied by `kanban.api.base-url`, plus the modern MCP Servlet transport.
- `config/LegacyMcpConfig.java` — exposes the established stateless Streamable HTTP endpoint and legacy tool callbacks.
- `client/KanbanApiClient.java` — outbound API calls, validation, error mapping and response sanitization.
- `tools/ModernKanbanToolRepository.java` — modern MCP tool catalog, descriptions and argument schemas.

See [LICENSE](LICENSE).

## Homelab deployment context

This repository owns the stateless, delegated-user Kanban MCP adapter. The caller's OAuth bearer token is validated and forwarded to the Kanban backend through the API Gateway; it owns no Kanban data.

Private deployment owner: `ikoyski/myhomelab`, `pve/prod-pve/`. The external Kanban MCP resource path is routed through the API Gateway; it is distinct from Homelab Management MCP.

The application repository owns implementation and tests; the private homelab repository owns the deployment definition, host assignment, published ports, Caddy/Cloudflare routes, persistent volumes and operational runbooks. Read `ikoyski/myhomelab/docs/agent-start-here.md` and `docs/repository-catalog.md` there, then inspect the target guest's Compose/Caddy/configuration before operating. If you lack access to that private repository, do not infer private addresses, ports, routes, mounts, credentials or live health. Do not duplicate private allowlists, OAuth client details, tokens, certificates or host mappings into this repository.
