# Idemcore plugin for Grok Build

Chat with open models on [Idemcore](https://idemcore.net) and get a signed
receipt for every answer, then verify receipts and audit bundles locally.

This plugin bundles:

| Component | What it adds |
| --- | --- |
| MCP server `idemcore` (`.mcp.json`) | The open-source Idemcore MCP server, [`@idemcore/mcp`](https://www.npmjs.com/package/@idemcore/mcp) (source: [idemcore/idemcore-mcp](https://github.com/idemcore/idemcore-mcp)), run locally over stdio with `npx`, pinned to version 0.1.5. |
| Skill `idemcore-verifiable-chat` | How to ask a model on Idemcore and keep the receipt. |
| Skill `idemcore-verify-receipt` | How to verify a receipt or an audit bundle and report the verdict. |

It has no hooks, no commands, no agents and no shell-execution tools.

## Tools provided by the MCP server

| Tool | Needs API key | Network | What it does |
| --- | --- | --- | --- |
| `idemcore_chat` | yes | `api.idemcore.net` | OpenAI-compatible chat; returns the answer, its signed receipt and a local signature check. |
| `idemcore_get_receipt` | yes | `api.idemcore.net` | Fetches a stored receipt (optionally with its token log) and verifies it. |
| `idemcore_export_audit` | yes | `api.idemcore.net` | Exports receipts and audit events for a time range, saves the bundle under `./idemcore-exports`, and checks it. |
| `idemcore_verify_receipt` | no | none (uses cached public keys) | Verifies a receipt locally: signature (L1), optional token-log chain (L2, `log_text` or a `log_path` file name relative to `IDEMCORE_AUDIT_DIR`), optional prompt/answer disclosure checks. |
| `idemcore_verify_audit` | no | none | Verifies a saved audit bundle locally (`path`: a file name relative to `IDEMCORE_AUDIT_DIR`). |
| `idemcore_trusted_keys` | no | `api.idemcore.net/v1/keys` (public keys) | Lists the public signing keys the server trusts. |

## Install

```bash
grok plugin install idemcore/idemcore-grok-plugin --trust
```

Requires Node.js 20 or newer (for `npx`).

## Credentials

| Variable | Required | Purpose |
| --- | --- | --- |
| `IDEMCORE_API_KEY` | only for chat, get and export | Your Idemcore API key, created in the [Idemcore console](https://console.idemcore.net). |
| `IDEMCORE_AUDIT_DIR` | no | The directory the verify tools read audit bundles and token logs from (default: `./idemcore-exports`, where `idemcore_export_audit` saves bundles). Pass file names relative to it. |

Set it in the environment before starting Grok Build:

```bash
export IDEMCORE_API_KEY=...   # your key from console.idemcore.net
grok
```

The plugin never stores the key. `.mcp.json` passes `${IDEMCORE_API_KEY}` from
your environment to the local MCP server, which sends it only in the
`Authorization` header to `api.idemcore.net` and never echoes it in tool
output. Without a key, the verify tools still work.

## Network endpoints

- `https://api.idemcore.net`: chat, receipt fetch, audit export (with your
  key), and the public signing keys at `/v1/keys`.
- `https://registry.npmjs.org`: `npx` downloads `@idemcore/mcp@0.1.6` the first
  time the server starts.

No other endpoints are called and the plugin sends no telemetry.

## Privacy

- Prompts you send through `idemcore_chat` are processed by Idemcore to
  produce the answer. With `privacy: "hash_only"` (the API default) the
  receipt keeps only salted hashes of the prompt and answer; `full` keeps the
  text with the receipt.
- Verification runs on your machine. Receipts, logs and bundles you verify are
  not uploaded.
- The skills tell Grok to send only content you asked it to send, to read only
  files you point to, and never to ask for or print your API key.
- Idemcore privacy policy: https://idemcore.net/privacy

## Links

- Homepage: https://idemcore.net
- MCP server install guide: https://idemcore.net/integrations/mcp
- API docs: https://idemcore.net/docs
- MCP server source: https://github.com/idemcore/idemcore-mcp

## License

Apache-2.0. Copyright 2026 Don Wick. Contact: don.wick@idemcore.net
