---
name: idemcore-verify-receipt
description: Verify an Idemcore receipt or audit bundle locally, without an account. Use when the user gives you an Idemcore receipt (JSON, file or receipt id) or an exported Idemcore audit bundle and asks whether it is genuine or matches an answer.
---

# Verify an Idemcore receipt

Verification runs locally inside the Idemcore MCP server. It needs no API key.

## Pick the tool

| The user has | Tool |
| --- | --- |
| Receipt JSON (object, JSON string, base64url, or a file they point to) | `idemcore_verify_receipt` with `receipt` |
| Only a receipt id | `idemcore_get_receipt` (needs `IDEMCORE_API_KEY`), which fetches and verifies it |
| An exported audit bundle file | `idemcore_verify_audit` with `path`: the file name relative to `IDEMCORE_AUDIT_DIR` (default `./idemcore-exports`) |
| A question about which signing keys are trusted | `idemcore_trusted_keys` |

## Levels of checking

- **L1 (always):** receipt format and the Ed25519 signature against the
  trusted Idemcore public keys.
- **L2 (optional):** pass the per-token log as `log_text`, or as `log_path`
  when the user names a log file, to recompute the chain digest. `log_path`
  is a file name relative to `IDEMCORE_AUDIT_DIR`; if the file is elsewhere,
  ask the user to copy it there (or set `IDEMCORE_AUDIT_DIR`) or pass its
  contents as `log_text`.
- **Disclosure (optional):** pass `messages`, `output_ids` or `output_text`
  to check that a prompt or a displayed answer matches the receipt's hashes.
  `hash_only` receipts also need `salt_b64u`.

Only read files the user pointed you to. Do not search the disk for logs,
receipts or keys.

## Report

State the verdict exactly as returned:

- `VERIFIED`: every requested check passed.
- `FAILED`: a signature, hash or chain did not match, so the receipt or the
  data was changed. Say which check failed.
- `UNVERIFIED`: the signing key is not trusted or no key set could be loaded.
  This is not proof of tampering; suggest checking the key source with
  `idemcore_trusted_keys`.

Mention which levels were checked (L1 only, or L1 plus L2 and disclosure), so
the user does not read an L1 pass as a check of the answer text.
