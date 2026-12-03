# Nafania/telegram-mcp fork

Fork of [chigwell/telegram-mcp](https://github.com/chigwell/telegram-mcp), kept only to
carry the patches below until upstream ships an equivalent. Default branch: `nafania/main`.

- **Base:** upstream tag `v3.3.59` (`904cbed`, 2 Dec 2026; rebased v3.3.50 -> v3.3.51 -> v3.3.52 -> v3.3.53 -> v3.3.54 -> v3.3.57 -> v3.3.59 (3 Dec 2026)).
  From v3.3.52 `pyproject.toml` carries the real version; still identify the base by git tag.
- **Used by:** a self-hosted deployment (Proxmox CT 107, `telegram-mcp@ivan`, HTTP transport
  behind an MCP gateway) whose agent platform polls read-only tools with an `event_source`.

## Why this fork exists

Upstream `get_messages_after` is declared `-> str` and ends with `return json.dumps(payload)`.
FastMCP therefore publishes `outputSchema = {"result": string}` and sends
`structuredContent = {"result": "<json text>"}`. A client that reads `structuredContent` by
JSON pointer (e.g. `/messages`) finds a string, not an array
("arrayAt /messages is missing, not a list: the answer is a string").
Checked 2 Dec 2026 (again at v3.3.51, v3.3.52, v3.3.53, v3.3.54 v3.3.57 and v3.3.59): no upstream release, PR, issue or branch changes this (no `outputSchema`,
`structuredContent` or `TypedDict` anywhere); `list_messages` / `get_history` / `get_messages`
return strings by design (#89 prompt-injection boundary).

## Carried patches

1. **`get_messages_after` returns an object** (`telegram_mcp/tools/events.py`)
   - New `MessagesAfterResult` pydantic model (`chat_id`, `chat_type`, `has_more`, `messages[]`,
     optional `topics`, `next_after_id`; extra keys allowed) is the return annotation, so
     `tools/list` publishes an object `outputSchema` with a `messages` array.
   - New `_structured_object` decorator (between `@mcp.tool` and `@with_account`) returns
     `CallToolResult(content=[text JSON], structuredContent=<same object>)`. The text content is
     byte-for-byte the JSON the tool returned before (`ensure_ascii=False`), and the sanitizing
     done by `message_to_dict` (#89) is untouched.
   - Behaviour change: error/refusal texts (bad `after_id`, allowlist refusal, floodgate
     deferral, Telegram errors) are now raised as MCP tool errors (`isError: true`) with the
     same message, because tool errors are exempt from `outputSchema` validation. Previously they
     were ordinary text results. With several accounts configured, calling without `account`
     now errors instead of fanning out to all accounts (one object per call).
   - Tests: `tests/test_message_events.py`, `tests/test_topic_allowlist.py` updated; new tests
     check the object `outputSchema`, `structuredContent` == text JSON, and error handling.
     Full suite: 2347 passed.
2. Not changed: `list_messages`, `get_history`, `get_messages` (still JSON/text strings).

## Sync recipe (do this regularly until the drop condition holds)

```bash
git remote add upstream https://github.com/chigwell/telegram-mcp.git   # once
git fetch upstream --tags
git checkout nafania/main
git rebase vX.Y.Z            # newest upstream release tag; resolve events.py if needed
uv sync --frozen && uv run pytest -q
git push --force-with-lease origin nafania/main
```

Deploy: pull `nafania/main` into the checkout used by the service, `pip install .` into its
venv, restart only the Telegram MCP unit, then check raw `tools/list` for
`get_messages_after.outputSchema.properties.messages` and `readOnlyHint`.

## Drop this fork when

Upstream's `get_messages_after` publishes an object `outputSchema` that includes a `messages`
array and returns it as `structuredContent` (not `{"result": "<string>"}`). Then rebase onto
that release, delete this patch, and switch the deployment back to the upstream tag. Consider
filing/upvoting an upstream issue first; none exists as of 2 Dec 2026.
