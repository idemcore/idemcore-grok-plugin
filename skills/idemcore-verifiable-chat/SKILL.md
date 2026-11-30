---
name: idemcore-verifiable-chat
description: Ask an open model on Idemcore and keep the signed receipt for the answer. Use when the user asks to use Idemcore, wants an answer with an Idemcore receipt, or wants proof of which model and settings produced an answer.
---

# Idemcore verifiable chat

Idemcore runs open models behind an OpenAI-compatible API and returns a
signed receipt with every answer. The receipt records which model, inputs and
settings produced the answer, so the user can check it later.

## Before you call

- `idemcore_chat` needs an Idemcore API key in the `IDEMCORE_API_KEY`
  environment variable of the Grok Build session. If the tool reports that the
  key is not set, tell the user to create a key in the Idemcore console
  (https://console.idemcore.net), export it as `IDEMCORE_API_KEY`, and restart
  the session. Never ask the user to paste a key into chat, and never print,
  log or write a key to a file.
- Only send content the user asked you to send to Idemcore. Do not attach
  files, environment variables or secrets that the user did not explicitly
  include in the request.

## Call

Call `idemcore_chat` with either `prompt` (plus an optional `system`) or a full
`messages` array. Useful options:

| Option | When to use |
| --- | --- |
| `model` | The user named a model. Otherwise leave it unset to use the default. Current model ids are listed at https://idemcore.net/docs. |
| `privacy` | `hash_only` (API default) stores only salted hashes of the prompt and answer. Use `full` only when the user wants the text itself kept with the receipt. |
| `token_log` | `per_token` when the user wants a deeper (L2) check of the token log later. |
| `seed`, `temperature`, `max_tokens` | Only when the user asks for them. |

If the call fails because the model is still starting (an error saying the
model is warming up, often with a retry-after time), wait for the time given
and retry once. If it fails again, report the error to the user.

## After the call

1. Give the user the answer.
2. Report the receipt id and the verification verdict returned by the tool:
   `VERIFIED`, `FAILED` or `UNVERIFIED`. Do not describe an answer as verified
   unless the verdict is `VERIFIED`.
3. Offer to save the full receipt JSON to a file the user chooses, for example
   `receipts/<receipt_id>.json`, so it can be checked later with the
   `idemcore-verify-receipt` skill. For `hash_only` receipts, also keep the
   `idemcore_salt` value if the tool returned it, because it is needed to check
   the answer text against the receipt.
