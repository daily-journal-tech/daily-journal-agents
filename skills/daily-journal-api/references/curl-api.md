# Daily Journal public API over curl

The fallback route, for when the Daily Journal MCP tools are not connected and the
environment has a shell with network access. Same data as the MCP tools.

Base URL: `https://dailyjournal.news/api/public`. From January 14, 2027 it requires
a free API key, for 500 requests a day: a person creates one, signed in, at
https://dailyjournal.news/profile/api. Read it from `DAILY_JOURNAL_API_KEY` and add
`-H "X-API-Key: $DAILY_JOURNAL_API_KEY"` to every `curl` below. Without a key, the answer is a 401
`api_key_required`; tell the user where to create one, or use the MCP server, which takes no key.

A `GET` on the base URL lists every endpoint, its parameters and the category values. `GET /api/public/openapi.json` is the
same API as an OpenAPI 3.1 document, with the schema of every response.

## List news

```bash
curl -s 'https://dailyjournal.news/api/public/news?limit=10' | jq '.'
```

**Query params** (all optional):

| Param       | Type       | Notes                                                                                                    |
| ----------- | ---------- | -------------------------------------------------------------------------------------------------------- |
| `category`  | enum       | `world`, `politics`, `economy`, `finance`, `business`, `agribusiness`, `technology`, `science`, `sports`, `entertainment`, `brazil` |
| `country`   | code/slug  | ISO 3166-1 alpha-3 (`CHL`), alpha-2 (`CL`) or the Portuguese slug (`chile`), any case. An unknown country returns 400 `invalid_query`. |
| `topic`     | slug       | e.g. `emmanuel-macron`, `relacoes-eua-canada`, `stf`. Find slugs with `/topics?search=`. A wrong slug returns 404 with `suggestions`. |
| `date_from` | YYYY-MM-DD | Inclusive                                                                                                |
| `date_to`   | YYYY-MM-DD | Inclusive (covers full day in UTC)                                                                       |
| `search`    | text       | Full-text over headline/summary/body (prefix match; multi-word ANDs terms)                               |
| `limit`     | 1–50       | Default 20                                                                                               |
| `cursor`    | opaque string     | Pass `next_cursor` from previous response for pagination                                                 |

**Examples:**

```bash
# Latest world news
curl -s 'https://dailyjournal.news/api/public/news?category=world&limit=5' | jq '.items[] | {title, url, primary_sources}'

# Everything on a topic this week
curl -s 'https://dailyjournal.news/api/public/news?topic=emmanuel-macron&date_from=2026-04-20&limit=20' | jq '.items[] | {title, published_at, url}'

# News about one country (combine with any filter)
curl -s 'https://dailyjournal.news/api/public/news?country=chile&limit=10' | jq '.items[] | {title, countries, url}'

# Full-text search (combine with any filter)
curl -s 'https://dailyjournal.news/api/public/news?search=trump%20tariffs&limit=10' | jq '.items[] | {title, url}'

# Paginate
curl -s 'https://dailyjournal.news/api/public/news?limit=20' | jq '.next_cursor'
curl -s 'https://dailyjournal.news/api/public/news?limit=20&cursor=<next_cursor-from-previous-response>' | jq '.'
```

**Response shape:**

```json
{
  "items": [
    {
      "id": "uuid",
      "slug": "acordao-de-castro-nao-define-eleicao...",
      "url": "https://dailyjournal.news/news/2026-04-17/acordao-de-castro...",
      "title": "Acórdão de Castro não define eleição...",
      "description": "summary in Portuguese",
      "published_at": "2026-04-17T23:02:15Z",
      "updated_at": null,
      "categories": ["politics"],
      "countries": ["BRA"],
      "topics": [{ "slug": "stf", "title": "Supremo Tribunal Federal" }],
      "source_count": 0,
      "outlet_count": 0,
      "outlets": [],
      "primary_sources": [
        {
          "title": "Acórdão do julgamento",
          "publisher": "Tribunal Superior Eleitoral",
          "url": "https://www.tse.jus.br/...",
          "type": "court"
        }
      ]
    }
  ],
  "next_cursor": "<opaque cursor returned by the server>"
}
```

`primary_sources` = the documents behind the story (decree, ruling, filing, release, official data), each with `title`, `publisher`, `url` and `type` (`press_release`, `social_post`, `filing`, `court`, `gazette`, `legislative`, `data_release`, `video`, `interview`, `press_report`, `paper`, `other`; `null` on entries stored before 2026-09-10); `[]` when none was found. `countries` = the countries the story is about, ISO 3166-1 alpha-3; `[]` when it has none or was not tagged (stories from before 2026-12-01 are not tagged, so `country` finds nothing older). `source_count` = number of linked articles. `outlet_count` = distinct parent brands. `outlets[]` lists every one, the outlet with the most articles first.

## Get news detail

```bash
curl -s 'https://dailyjournal.news/api/public/news/{slug}' | jq '.'
```

Adds to the list shape:

- `body` — full article in Portuguese (markdown)
- `bullets` — 3–5 key points in Portuguese
- `sources[]` — every cited article with `title`, `url` (external, to original outlet), `published_at`, `outlet` (object `{slug, name, logo_url}` or `null` when the source has no outlet mapping)

Use detail when the user wants depth, quotes, or a full list of citations. List is enough for "what's happening" scans.

## List topics

Topic pages are curated, evergreen coverage of people, events, institutions, and ongoing stories — distinct from dated news items.

```bash
# Find a topic by name
curl -s 'https://dailyjournal.news/api/public/topics?search=banco%20master&limit=5' | jq '.items[] | {slug, title}'

# Browse
curl -s 'https://dailyjournal.news/api/public/topics?limit=10' | jq '.'
```

**Query params** (all optional):

| Param      | Type   | Notes                                                                            |
| ---------- | ------ | -------------------------------------------------------------------------------- |
| `search`   | text   | A name in any word order, accents and typos tolerated. Ranked by relevance. Not combinable with `hot` |
| `category` | enum   | Same set as news: `world`, `politics`, `economy`, `finance`, `business`, `agribusiness`, `technology`, `science`, `sports`, `entertainment`, `brazil` |
| `hot`      | `true` / `false` | `true` = only featured/hot topics. Omit for all topics.               |
| `limit`    | 1–50   | Default 20                                                                       |
| `cursor`   | opaque string | Pass `next_cursor` from previous response for pagination                         |

Without `search`, ordered by `last_updated_at` (most recently updated first).

**Response shape:**

```json
{
  "items": [
    {
      "id": "uuid",
      "slug": "guerra-do-ira",
      "title": "Guerra do Irã",
      "url": "https://dailyjournal.news/topics/guerra-do-ira",
      "summary": "editorial summary in Portuguese",
      "categories": ["world", "politics"],
      "hot": false,
      "last_updated_at": "2026-06-18T19:47:53Z"
    }
  ],
  "next_cursor": "2026-06-18T19:47:53Z"
}
```

## Get topic detail

```bash
curl -s 'https://dailyjournal.news/api/public/topics/{slug}?news_limit=10' | jq '.'
```

**Query params:** `news_limit` (0–20, default 10) — how many recent news items to include.

Adds to the list shape:

- `sections[]` — ordered page sections, each `{ type, title, order, body_markdown }` (markdown, Portuguese)
- `faq` — array of `{ question, answer }` pairs, or `null` when the topic has no FAQ
- `recent_news[]` — latest linked news, each `{ slug, url, title, description, published_at }`

Use this for comprehensive context on a person, event, organization, or ongoing story. Find the slug with `/topics?search=`.

### Big topics: trim before you read

This endpoint returns every section in full, because it also serves the web page.
Most topics are small, around 3.6k characters of sections at the median, but the
prominent ones are not, and those are the ones worth asking about. `guerra-do-ira`
is about 170k characters, `guerra-ucrania-x-russia` 100k, `caso-banco-master` 62k.
Piping one of those straight into context can blow a tool-result limit and leave
you with nothing.

Read the index first, then pull the section you need:

```bash
# 1. What sections exist, and how big is each?
curl -s 'https://dailyjournal.news/api/public/topics/caso-banco-master?news_limit=0' \
  | jq '.sections[] | {type, title, chars: (.body_markdown | length)}'

# 2. Fetch just the section you want
curl -s 'https://dailyjournal.news/api/public/topics/caso-banco-master?news_limit=0' \
  | jq -r '.sections[] | select(.type == "linha-do-tempo") | .body_markdown'

# 3. Or take the summary and the FAQ only. Cheap, and often enough
curl -s 'https://dailyjournal.news/api/public/topics/caso-banco-master?news_limit=0' \
  | jq '{summary, faq}'
```

`type` is a stable slug (`visao-geral`, `linha-do-tempo`, `principais-atores`,
`termos-importantes`, `contexto-historico-e-desenvolvimento`) and is unique within
a topic, so select on it rather than on the title.

Over MCP this is handled for you. `get_topic` packs whole sections under a 25,000
character budget, returns the rest as index entries with a null body, and says in
`sections_notice` how to fetch them: call it again with
`sections: ["linha-do-tempo"]`, or with `section_offset` to keep reading a section
longer than the budget.

## Datasets

Official figures Daily Journal compiles from official sources. The catalogue lists every
dataset, with its key and parameters:

```bash
curl -s 'https://dailyjournal.news/api/public/datasets' | jq '.datasets[] | {name, summary, key, params}'
```

Read one with `/api/public/datasets/{name}`. The response is cut to 25,000
characters: a list comes back a page of rows at a time with `next_offset`, anything
larger as an `outline` of its fields and sizes, and `notice` names the next call.

| Param             | Notes                                                                                   |
| ----------------- | --------------------------------------------------------------------------------------- |
| `key`             | One entry: an area code (`BRA-SP`), a UF (`SP`), a series group (`headline`), a pin id  |
| `path`            | Dot path into the data: keys and array indexes (`pins`, `0.revenue`)                    |
| `where`           | JSON, equality on row fields; strings ignore case (`{"uf":"PA"}`)                       |
| `fields`          | Comma list of fields to keep                                                            |
| `offset`, `limit` | Window over the rows                                                                    |
| anything else     | Goes to the dataset, e.g. `segment=business` for `electricity-prices`                   |

```bash
# Women elected to the Senate in 2026
curl -sG 'https://dailyjournal.news/api/public/datasets/eleicoes-2026' \
  --data-urlencode key=senador --data-urlencode outcome=elected --data-urlencode path=candidates \
  --data-urlencode 'where={"gender":"feminino"}' --data-urlencode fields=ballot_name,uf,party | jq '.data'

# Assets in Pará: name, type, owner
curl -sG 'https://dailyjournal.news/api/public/datasets/mapa' \
  --data-urlencode path=pins --data-urlencode 'where={"uf":"PA"}' \
  --data-urlencode fields=nome,tipo,dono,pais | jq '.data'

# Household electricity price in every Brazilian state
curl -sG 'https://dailyjournal.news/api/public/datasets/electricity-prices' \
  --data-urlencode key=BRA --data-urlencode path=subnational \
  --data-urlencode 'where={"kind":"Estado"}' --data-urlencode fields=code,name,price,period_label | jq '.data'
```

Each response carries `page_url`. Cite it with the original publisher named in the
data. `raw_api` in the catalogue gives the unsliced JSON (and `?format=csv` where the
dataset has it) for a client that can take the whole payload.

## Attribution fields

What each field identifies, for building citations:

- `items[].url` — canonical Daily Journal page for the item. This is the URL that corresponds to DJ's own editorial synthesis.
- `primary_sources[].url` — the original document behind the story, at its publisher (`primary_sources[].publisher`).
- `sources[].url` — external URL of the original outlet's article, on the outlet's own domain.
- `outlets[].name` — the outlet's display brand, for attribution when using a cited article.
- Headlines, summaries and body text are Portuguese (pt-BR).

## Errors

Consistent shape across endpoints:

```json
{
  "error": "invalid_query",
  "message": "limit: Number must be less than or equal to 50",
  "fields": { "limit": ["..."] }
}
```

Codes: `invalid_query` (400), `invalid_slug` (400), `not_found` (404), `unknown_topic` (404), `internal_error` (500).

A topic slug that doesn't exist, in `/topics/{slug}` (`not_found`) or in `topic` on `/news`
(`unknown_topic`), names the closest topics:

```json
{
  "error": "unknown_topic",
  "message": "No topic found with slug \"banco-master\". Did you mean \"caso-banco-master\"?",
  "suggestions": [{ "slug": "caso-banco-master", "title": "Caso Banco Master" }],
  "docs": "https://dailyjournal.news/llms.txt"
}
```

A `200` with no items means the topic exists and nothing matched the filters.

## Discovery

- `https://dailyjournal.news/api/public` — every endpoint and its parameters, as JSON
- `https://dailyjournal.news/api/public/openapi.json` — the same, as an OpenAPI 3.1 document with every response schema
- `https://dailyjournal.news/llms.txt` — human-readable API summary
- `https://dailyjournal.news/sitemap.xml` — full URL index
- Over the daily limit the answer is a 429 `daily_limit_exceeded`, with the wait in `Retry-After`.
  Cache, and batch when sensible.
