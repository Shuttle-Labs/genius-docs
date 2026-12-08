# MCP Server for AI Agents

`@shuttle-labs/genius-trading-client` includes a zero-dependency **Model Context Protocol (MCP)** server (`genius-trading-mcp`) over stdio JSON-RPC 2.0 (`2025-03-26` and `2024-11-05`). AI agents (Claude Desktop, Claude Code, Cursor, Antigravity, or custom MCP hosts) can price swaps and bridges, execute 2-of-2 co-signed trades, place Aster perpetuals orders, and recover interrupted submissions strictly within a single scoped Trading API key.

---

## Security Boundary

* **Bot key only:** `genius-trading-mcp` loads the P-256 bot private key **once at startup** from `GENIUS_TRADING_KEY_FILE` (enforcing regular file, `O_NOFOLLOW`, owner UID, mode `0600`). It never holds the account owner's Turnkey key and never accepts filesystem paths or private keys from tool arguments.
* **Local 2-of-2 verification:** Every `genius_execute_trade` call runs the SDK's full local transaction and sponsorship verification before co-signing, and verifies Turnkey activities directly when `GENIUS_TURNKEY_API_URL` is configured.
* **Owner-signed guardrails enforced server-side:** Permitted wallets, networks, actions, per-token spending caps, max slippage, hourly trade cap, IP allowlist, and perps leverage/deviation limits remain cryptographically enforced by Genius and Turnkey.
* **Secret redaction & bounded framing:** Tool errors redact PEM blocks and 32-byte hex keys before returning structured responses, and stdio input enforces a 256 KiB per-line limit with diagnostics written exclusively to `stderr`.

---

## Build & Configure

Build the bundled CLI/MCP binaries once:

```bash
cd trading-api/client
pnpm install --frozen-lockfile
pnpm build
```

This produces `dist/mcp.cjs` (also exposed as the `genius-trading-mcp` binary) and `dist/mcp.mjs` (`@shuttle-labs/genius-trading-client/mcp` programmatic export).

### Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `GENIUS_API_ORIGIN` | Yes | Canonical HTTPS origin of the Genius deployment (e.g. from **Connect a bot** on your key's page; DEV also allows HTTP loopback). |
| `GENIUS_ENV` | Yes | Signing environment: `dev`, `staging`, `preprod`, or `prod`. |
| `GENIUS_TRADING_CREDENTIAL_ID` | Yes | UUID v4 of the enrolled Trading API key. |
| `GENIUS_TRADING_KEY_FILE` | Yes | Path to the `0600` P-256 bot private key PEM file. |
| `GENIUS_TURNKEY_API_URL` | No | Turnkey API base URL (e.g. `https://api.turnkey.com`) to enable independent activity readback before co-signing. |

Pass `maxSponsorshipFee` per trade on `genius_execute_trade` in base units of that trade's fee asset rather than as a global environment variable.

### MCP Client Configuration Example

Add `genius-trading` to your MCP client config (Claude Desktop, Cursor, Antigravity, or Claude Code `mcpServers`):

```json
{
  "mcpServers": {
    "genius-trading": {
      "command": "node",
      "args": ["/absolute/path/to/trading-api/client/dist/mcp.cjs"],
      "env": {
        "GENIUS_API_ORIGIN": "https://dev-api.tradegenius.com",
        "GENIUS_ENV": "dev",
        "GENIUS_TRADING_CREDENTIAL_ID": "<credential-uuid>",
        "GENIUS_TRADING_KEY_FILE": "/home/user/.genius-agent/bot.pem",
        "GENIUS_TURNKEY_API_URL": "https://api.turnkey.com"
      }
    }
  }
}
```

---

## Available Tools

| Tool | Read-Only | Purpose |
| --- | --- | --- |
| `genius_get_credential` | Yes | Read active credential permissions, wallets, chains, token caps, guardrails, and expiry. |
| `genius_get_price` | Yes | Fetch an indicative spot swap or cross-chain bridge quote (fees, output, gas sponsorship). |
| `genius_execute_trade` | No | Execute an EVM or Solana spot swap or bridge with local verification and 2-of-2 co-signing. Requires a caller-supplied UUIDv4 `idempotencyKey`. |
| `genius_get_trade` | Yes | Poll trade execution and settlement status (`submitted`, `unknown`, `succeeded`, `failed`, `refunded`, `expired`) and `txHash`. |
| `genius_find_trade_by_idempotency_key` | Yes | Recover the original `operationId` after an uncertain or interrupted `genius_execute_trade` call. |
| `genius_get_operation` | Yes | Read a historical trading operation by `operationId`. |
| `genius_place_aster_order` | No | Submit a qualified Aster perpetuals limit IOC order (`open_long`, `open_short`, `close_long`, `close_short`). |
| `genius_get_aster_order` | Yes | Read Genius's reconciliation state for an Aster perpetuals order. |

---

## Agent Safety Checklist

1. Call `genius_get_credential` first so the agent knows which wallets, chains, actions, and spending caps are authorized.
2. Call `genius_get_price` before trading to check net output, fees, and gas sponsorship.
3. Persist a fresh UUID v4 `idempotencyKey` before calling `genius_execute_trade` or `genius_place_aster_order`. Never generate a new `idempotencyKey` after a timeout or `trade_dispatch_uncertain` error: recover spot/bridge trades with `genius_find_trade_by_idempotency_key` and `genius_get_trade`; recover Aster perpetuals orders by retrying `genius_place_aster_order` with the exact same `idempotencyKey` and parameters (or calling `genius_get_aster_order` once an `operationId` is known).
