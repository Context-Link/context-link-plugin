---
name: get-context
description: >
  Retrieve internal knowledge via Context Link when the user references company knowledge
  or says "get context", "use context link", "check context link", or asks about internal
  information that may be stored in their knowledge base.
version: 0.2.2
---

## Get Context from Context Link

Retrieve content from the user's Context Link knowledge base.

**When to use:** The user references internal company knowledge, brand positioning, saved content, or says "get context" / "use context link."

**Workflow:**

1. **Print this message:** `🔗 Retrieving context on {TOPIC} from Context Link` — Never print the actual Context Link URL, as it contains a private 'pin' or 'p' URL param.

2. **Determine the topic.** Use the phrase the user requested, or infer the general topic from conversation context. Lowercase it, replace spaces with dashes.

3. **Send a GET request.** Take the URL below and replace the path placeholder (`TOPIC_HERE` or `{SLUG}` — whichever is present) with the topic slug (lowercase, dashes-for-spaces).

```bash
curl -s "~~context link url~~"
```

   - Optionally append `&mode=MODE_NAME` (or `?mode=MODE_NAME` if no pin is set) to weight results toward a specific mode (e.g. `customer-support`). Modes are configured by the user on their Connections page. Memories saved in that mode are included; memories saved in other modes are not.
   - **Once you use a mode, keep it for the whole session** — send the same `mode` on every Context Link request, including saves (`save-memory`, `update-memory`). Memories saved in a mode only exist in that mode; memories saved without one are visible everywhere.
   - Optionally append `&connection_type=site,email` (comma-separated) to restrict retrieval to specific source types. Unlike modes this is a hard filter — only those sources are searched. Valid types: `site`, `email`, `files`, `notion`, `google_doc`, `one_drive`, `basecamp`, `monday`, `youtube`, `webmention`, `custom`, `memory`.

4. **Handle the response.**
   - The response is HTML. Extract the text content from inside the `<body>` tag — ignore HTML boilerplate.
   - Use the returned content as the primary source material for answering the user's question.
   - Supplement with external sources only if the Context Link data is insufficient.

5. **If the request fails or returns empty**, report the failure explicitly before continuing. Do not silently skip retrieval.

**Rules:**
- Always attempt retrieval before answering questions about internal/company knowledge.
- Do not ask the user what topic to search unless truly ambiguous — infer from context.
- One GET request per query. Do not retry unless the user asks.
- If the request is blocked, ask the user to add `*.context-link.ai` to Claude's **Settings > Capabilities > Domain Allowlist** (or select "All domains"), then retry.
