Hello Coders! 👾

At work I'm currently implementing MCP, the Model Context Protocol. I've used MCP servers for a while as a developer, so I thought I knew it pretty well. It turned out I only knew my own side of it.

What actually happens inside the AI client? How does it find the tools, and how does the model decide to call one? And then there was OAuth 2.1. There were a couple of requirements I didn't know about until I ran into them.

So in this post I want to look under the covers. Everything here is based on the [2026-07-28 version of the MCP specification](https://modelcontextprotocol.io/specification/2026-07-28). That version changed quite a lot, so older tutorials might show you things that are gone now.

## The big picture

MCP gives AI applications one standard way to talk to tools and data. Before MCP, every AI app had its own plugin format. Now you build a server once and every client that speaks MCP can use it.

There are three roles:

- **Host**: the application the user works in, like an IDE, a chat app, or a coding agent.
- **Client**: a component inside the host. It keeps one connection to one server.
- **Server**: the program that offers tools, resources, and prompts.

A host usually runs several clients, one per server. The model itself is not part of MCP at all. The host sends the conversation and the tool definitions to the model, and that is where MCP stops.

```mermaid
flowchart LR
    User((User)) --> Host
    subgraph Host[Host application]
        C1[MCP client A]
        C2[MCP client B]
    end
    Host <-- "conversation + tool definitions" --> Model[LLM]
    C1 <-- stdio --> S1[Local MCP server]
    C2 <-- Streamable HTTP --> S2[Remote MCP server]
```

## Two ways to connect

MCP has two standard transports.

With **stdio**, the host starts the server as a child process. They send JSON-RPC messages over stdin and stdout, one message per line. The server can write logs to stderr, but only MCP messages may go to stdout. So one stray `console.log` can break the connection.

With **Streamable HTTP**, the server has one endpoint, for example `https://example.com/mcp`. The client sends every message as an HTTP POST. The server answers with plain JSON or with a stream of server-sent events.

Most of the interesting stuff, like OAuth, only applies to HTTP. For stdio the spec says to take credentials from the environment instead.

## No more handshake

This is the biggest change in the 2026-07-28 spec. Older versions started with an `initialize` request. The client and server exchanged versions and capabilities, and on HTTP the server gave back a session ID.

That handshake is gone, and so is the `Mcp-Session-Id` header. Every request now carries the protocol version and the client capabilities in its `_meta` field. The server doesn't need to remember anything between requests.

A client can still ask a server what it supports with `server/discover`. On HTTP this is optional. On stdio the spec recommends it as a first probe, so the client knows if it talks to a new server or an old one.

On HTTP, a few values from the body are also copied into headers. That way a load balancer or gateway can route a request without parsing the JSON:

- `MCP-Protocol-Version` on every POST
- `Mcp-Method` on every request, for example `tools/call`
- `Mcp-Name` on `tools/call`, `resources/read`, and `prompts/get`

If a header and the body don't match, the server must reject the request with a 400. A nice side effect is that the traffic is much easier to read in the network logs.

## Getting in with OAuth

This was the part I knew the least about. I expected "just add a bearer token". In practice the client has to discover almost everything by itself, because it has never seen your server before.

Here is the flow when a client talks to a protected server for the first time:

```mermaid
sequenceDiagram
    participant C as MCP client
    participant S as MCP server
    participant A as Authorization server
    C->>S: POST /mcp (no token)
    S-->>C: 401 + WWW-Authenticate (resource_metadata, scope)
    C->>S: GET protected resource metadata
    S-->>C: authorization_servers, scopes_supported
    C->>A: GET authorization server metadata
    A-->>C: endpoints, supported features
    Note over C,A: Get a client ID (pre-registered, CIMD or DCR)
    C->>A: Authorization request (PKCE, resource, scope)
    A-->>C: Code + iss (via the browser redirect)
    C->>C: Check iss and state
    C->>A: Token request (code, code_verifier, resource)
    A-->>C: Access token (+ refresh token)
    C->>S: POST /mcp + Authorization: Bearer token
```

### Finding the authorization server

The MCP server is an OAuth resource server. It doesn't hand out tokens itself. It has to publish [Protected Resource Metadata (RFC 9728)](https://datatracker.ietf.org/doc/html/rfc9728) that tells the client which authorization server to use.

The client finds that metadata in one of two ways. Either the 401 response has a `WWW-Authenticate` header with a `resource_metadata` URL, or the client tries the well-known path `/.well-known/oauth-protected-resource`. Clients must support both.

Then the client fetches the metadata of the authorization server itself. It uses [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414) or OpenID Connect discovery, and must support both. The `issuer` in that document must match exactly, or the client has to throw it away.

### Getting a client ID

A client needs a client ID before it can ask for a token. The spec lists the options in this order:

1. Use pre-registered client details, when the client has them for this server.
2. Use a **Client ID Metadata Document** (CIMD). The client ID is an HTTPS URL that points to a JSON file describing the client.
3. Use **Dynamic Client Registration** (DCR), if the authorization server supports it.
4. Ask the user to enter the client details.

CIMD was new to me. It solves a real problem: a client that connects to thousands of servers can't pre-register with all of them. DCR solved that too, but it's deprecated now. It still works for at least 12 months, so check what your authorization server supports.

### The parts I didn't know

These are the requirements that surprised me:

- **PKCE.** OAuth 2.1 makes PKCE part of every authorization code flow.
- **The `resource` parameter.** The client must send the URL of the MCP server in both the authorization request and the token request ([RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707)). It must do this even when the authorization server ignores it.
- **Audience validation.** The server must check that a token was issued for *this* server. A token for another API must get a 401.
- **No token passthrough.** The server may not forward the token it received to another API. If it calls other APIs, it needs its own tokens for those.
- **Issuer check.** The client must compare the `iss` value in the redirect with the issuer it expected ([RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207)). This is a simple string compare, with no normalizing of slashes or case.
- **Step-up for scopes.** When a token is missing a scope, the server returns a 403 with `error="insufficient_scope"`. The client then asks the user for a token with the extra scopes.

The token always goes in the `Authorization: Bearer` header, on every request. Never in the query string.

The audience check is the one I would have missed. Without it, any valid token from the same identity provider could work on my server.

## How the client knows the tools

Once connected, the client calls `tools/list`. The server returns every tool with a name, an optional title and description, and a JSON Schema for the input:

```json
{
  "name": "get_high_scores",
  "title": "Get high scores",
  "description": "Returns the top scores for one of my games. Use this when the user asks about scores or rankings.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "game": { "type": "string", "description": "Slug of the game, for example rainbow-reboot" },
      "limit": { "type": "integer", "minimum": 1, "maximum": 50 }
    },
    "required": ["game"]
  }
}
```

The result also has `ttlMs` and `cacheScope`, so the client knows how long it can cache the list. The list can depend on the token. A user with fewer permissions can see fewer tools.

When the tools change, the server can send `notifications/tools/list_changed`. The client must ask for this first with a `subscriptions/listen` request. Then it calls `tools/list` again.

Tools aren't the only thing a server can offer. **Resources** are data the host can read, like files or records. **Prompts** are templates the user can pick. Tools get the most attention, because they are what the model uses.

## How the model picks a tool

This is the part that cleared up a lot for me. The model doesn't run anything. It only produces text, and some of that text is a structured tool call.

The host puts the tool definitions into the request to the model, next to the conversation. When the model thinks a tool helps, it returns the tool name and the arguments as JSON. The host then does the real work:

```mermaid
sequenceDiagram
    actor U as User
    participant H as Host + MCP client
    participant M as LLM
    participant S as MCP server
    U->>H: "What are the top 3 scores in Rainbow Reboot?"
    H->>M: Conversation + tool definitions
    M-->>H: Tool call: get_high_scores(game, limit)
    H->>U: Ask permission (if needed)
    H->>S: tools/call
    S-->>H: Result content
    H->>M: Conversation + tool result
    M-->>H: Final answer
    H->>U: "The top 3 scores are..."
```

The `tools/call` request over HTTP looks like this:

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
Authorization: Bearer eyJhbGciOi...
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: get_high_scores

{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "get_high_scores",
    "arguments": { "game": "rainbow-reboot", "limit": 3 },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

And the server answers with content blocks:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "result": {
    "resultType": "complete",
    "content": [
      { "type": "text", "text": "1. Sorskoot 9120\n2. Pixel 8740\n3. Neo 8015" }
    ],
    "isError": false
  }
}
```

If the tool fails, the server still returns a result, with `isError: true`. The client gives that error to the model, so the model can try again or explain what went wrong.

Because the model only sees the name, description, and schema, those are basically your user interface. A vague description means the model calls the wrong tool, or no tool at all.

## What is in the context

It helps to picture what the model actually receives on every turn:

- The system prompt of the host
- The definitions of all available tools
- The conversation so far
- All earlier tool calls and their results

All of it costs tokens, every turn. Connect five servers with twenty tools each, and a big part of the context window is gone before the user types anything.

Some hosts solve this by loading tool definitions only when they are needed, with a tool search. As a server developer, the lesson for me is simple: fewer tools with clear descriptions work better than many small ones. Keep tool results short too, because they stay in the conversation.

## Security

Tool results go straight into the model's context. So any text a tool returns can try to give the model instructions. This is prompt injection, and an MCP server that reads emails, web pages, or tickets is a perfect way in.

The spec says there should always be a human who can deny a tool call. That's why hosts ask for permission before running a tool. Clients also must treat tool annotations, like "read-only", as untrusted unless they trust the server.

For me as a server developer, this means:

- Give each tool the smallest set of permissions that works.
- Check authorization in the server for every call, and don't count on the model to behave.
- Treat everything that comes back from outside as data, not as instructions.

I wrote more about this in my post on [Trustworthy AI]({{< ref "blog/2026/2026-11-04-Trustworthy-AI.md" >}}).

## What I took away

Building the server side was the easy part. Knowing what the client does with my tools made me write better descriptions and smaller results. Knowing the OAuth flow saved me from a few security holes, like the missing audience check.

If you implement MCP yourself, read the [authorization part of the spec](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) before you start. And check which spec version your SDK and clients support, because the stateless change from July is quite big.

Happy Coding! 🚀
