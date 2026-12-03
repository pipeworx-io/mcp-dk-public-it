# @pipeworx/dk-public-it

Trace a supplier name or a Danish public IT system across EU and Danish procurement and the Folketing's questions, in one call: contract-award notices (EU Publications Office, TED), tender notices (Danish national tender portal), and parliamentary questions, bills and cases (Folketinget) that name it, each with dates, the buyer or minister, links, and how the row matched.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 2098+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `dk_supplier_system_trace(name, kind?, limit?)` -- `name` is a supplier ("Netcompany") or a public IT system ("MitID", "NemLog-in", "nyt våbenregister"). Returns `ted.supplier_awards` (award notices that list the name as a winner, with total and top buyers), `ted.notices_naming_it` (notices from Danish buyers whose text names it), `udbud` (portal notices), `folketinget` (§ 20 questions with the minister, asker, question file and answer file; committee questions with their answers; bills and other cases). Returns `found: false` with the searched terms and `nearest_matches` when nothing matches.

## How to read a row

Every row has `match_basis`; the legend ships with each answer. `winner_name` is the only established link (the award notice lists that supplier as a winner). Everything else is a mention: the name occurs in a title, a description, a questioner's stated reason, or only in the source's full-text index (`full_text_only`, the weakest). A question that names a supplier is not evidence that an award relates to the question.

Danish inflection and compounds are matched and labelled in `match_form`: `exact`, `genitive` (Netcompanys), `hyphenated_compound` (MitID-løsningen), `compound_head` (våbenregistersystemet). A name inside a longer word is rejected and counted in `rows_dropped_by_word_check`.

Names for public IT systems that have more than one spelling (MitID and NemLog-in; the weapons register and its Danish and English spellings) are searched together; the spellings used are in `query.forms_searched`.

## Limits

- At most 12 upstream calls per request; `upstream_calls` reports the number used.
- TED covers above-EU-threshold procurement only. The Danish national tender portal also carries smaller Danish notices.
- Minister answers are linked, not searched, so an answer that names the supplier while its question does not is not found.
- A source that fails is listed in `source_errors`; it is never reported as an empty result.

## Auth

Keyless.

## Data sources

- EU Publications Office, Tenders Electronic Daily (TED), contract notices
- Konkurrence- og Forbrugerstyrelsen, Danish national tender portal
- Folketinget (Danish Parliament), open data register of cases, questions and answers

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "dk-public-it": {
      "url": "https://gateway.pipeworx.io/dk-public-it/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/dk-public-it/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/dk-public-it/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/dk-public-it/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 2098+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/dk_supplier_system_trace \
  -H 'Content-Type: application/json' \
  -d '{"name":"MitID","limit":5}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/dk_supplier_system_trace`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-dk-public-it` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/dk-public-it/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "dk-public-it": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-dk-public-it"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Dk Public It data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
