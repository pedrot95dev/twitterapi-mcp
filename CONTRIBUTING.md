# Contributing to twitterapi-mcp

Thanks for your interest in contributing!

## Development setup

Requires Node.js >= 18.

```bash
npm install
npm run build      # compile TypeScript to dist/
```

For iterative work:

```bash
npm run dev        # tsc --watch
```

## Configuration

Copy `.env.example` to `.env` and fill in your values:

```
TWITTERAPI_IO_KEY=...            # required for all tools
TWITTERAPI_IO_AUTH_TOKEN=...     # required for write actions
TWITTERAPI_IO_CT0=...            # required for write actions
TWITTERAPI_IO_PROXY=...          # required for write actions
```

The server loads `.env` from the current working directory via `dotenv`. In
production, the MCP host supplies these as environment variables instead.

**Never commit `.env`** — it is gitignored.

## Running the server directly

```bash
npm run build
node dist/index.js
# or, after `npm link` / global install:
twitterapi-mcp
```

It speaks stdio (standard MCP transport) and waits for an MCP client to connect.

## Testing against a host

Point any MCP host at the built server:

```json
{
  "mcpServers": {
    "twitterapi": {
      "command": "node",
      "args": ["/absolute/path/to/dist/index.js"],
      "env": { "TWITTERAPI_IO_KEY": "..." }
    }
  }
}
```

Use an MCP inspector (e.g. `npx @modelcontextprotocol/inspector node dist/index.js`)
to list tools and invoke them interactively.

## Project structure

```
.
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
├── CONTRIBUTING.md
├── package.json
├── tsconfig.json
└── src/
    └── index.ts        # server + all tools
```
