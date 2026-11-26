The plugin has no telemetry, no analytics and no account. It phones nothing
home, ever. The only code in it that can open a network connection is the
OpenAlex provider, and it is **off by default**.

| Strategy | Network | On by default | What leaves your machine |
|---|---|---|---|
| `pdf-links` | offline | yes | nothing |
| `text-doi` | offline | yes | nothing |
| `title-match` | offline | yes | nothing |
| `locator-match` | offline | yes | nothing |
| `ref-strings` | offline | no | nothing |
| `openalex` (edges) | **network** | **no** | DOIs only |
| `openalex` (metadata enricher) | **network** | **no** | DOIs and OpenAlex IDs only |

How the offline strategies work: [[Offline Referencing Strategies|Offline-Referencing-Strategies]].

## What goes to OpenAlex

The following UI actions will result in a request to OpenAlex:
- *OpenAlex references* - Referencing strategy
- *Query node metadata*
- Setting node *size* to *global citations*, will automatically enable *Query node metadata*.

These will send bare DOIs (or OpenAlex work IDs) as a filter on
`https://api.openalex.org/works`. They will **NEVER** expose your titles, authors, notes, tags,
annotations, collection names, PDF text, library size or anything identifying
you. The retired `mailto` polite-pool parameter is not sent. If you configure an
API key it travels in an `Authorization` header rather than the query string, so
it stays out of URLs, logs and error messages.

Answers are cached, so a paper is asked about once: a warm rebuild of the same
graph makes no request at all. Requests go through Zotero's own HTTP stack,
which honours your proxy settings and Zotero's offline mode.

## Everything else stays local

Everything else — reading PDFs, extracting DOIs, matching titles, clustering,
gap detection, layout — happens locally, on your machine, from files you already
have.
