---
name: daily-journal-api
description: Brazilian and world news in Portuguese written by Daily Journal, every story linked to its primary source (the decree, the court ruling, the filing, the official statistic) and to the reporting it cites. Use when the user asks about Brazilian current events (politics, Congresso, STF, Lula, eleições, economia, Petrobras, the Real, BC/Selic), wants news in Portuguese, wants the document behind a story, or wants background on an ongoing story (a war, an election, a scandal, a public figure). Also for official figures Daily Journal keeps as datasets: the 2026 Brazilian election (every candidate, who was elected, gender, party, votes), who sits in the Câmara and the Senado today, Brazil's public debt, the payroll, revenue and spending of Brazilian states and capitals, Brazil's federal and state-owned companies (control, revenue, profit, dividends, boards, shareholders), retail electricity prices by country, Brazilian state and distributor, installed electricity generation capacity by country and source (hydro, solar, wind, nuclear, gas, coal) for every year since 2000, Brazil's major physical assets (mines, oil fields, power plants, ports) with owners and output, cyberattacks on companies and governments worldwide since January 2026 (victim, country, attack type, damage, amount), federal procurement notices open on the PNCP (buyer, object, estimated value, deadline), lots in live Receita Federal auctions (type, minimum bid, appraisal, discount, city), economic, fiscal and social indicator series for Brazil and 156 other countries (GDP, IPCA and inflation, unemployment, debt, crime, health), each with its source, and wholesale food prices at Brazil's CEASAs from Conab (price per kg of tomato, potato, onion, fruit, fish and 450 other products, with the monthly and 12-month change, by region and per CEASA, since 2021); and the Ministério do Trabalho's slave-labour 'dirty list' (employers caught with workers in conditions analogous to slavery, with CNPJ, municipality, sector and workers, entries and exits per update, searchable by CNPJ or CNPJ root); and the Brazilian federal budget (Orçamento da União) of each year in Congress: the PLOA and LDO stages and dates at the CMO, rapporteurs, values per government body in each version (government proposal, sectoral reports, general report, law) and parliamentary amendments (emendas) by author, requested and approved; and the organ transplant waiting list of the Sistema Nacional de Transplantes (fila de transplantes: patients by organ, state of registration, sex and age band, read daily, with transplants per year), searchable by organ. Also when they mention Daily Journal.
---

# Daily Journal

Daily Journal (dailyjournal.news) is a Brazilian news publication in Portuguese
(pt-BR). Each story is written from several outlets' reporting and keeps the list of
those articles, so every claim can be traced to its source. Topic pages hold
evergreen background on people, institutions and ongoing stories. Datasets hold
official figures, compiled from the publishers named in each one.

## Tools

This plugin connects the Daily Journal MCP server. Six read-only tools:

| Tool | Use it for |
| --- | --- |
| `search_news` | Finding stories. No arguments = the latest news. Filters: `category`, `country`, `topic` (slug), `date_from` / `date_to` (YYYY-MM-DD), `search` (full-text, Portuguese works best), `limit`, `cursor`. |
| `get_news` | One story in full, by `slug` (not `id`): body, bullets, the primary sources behind it (`primary_sources`: title, publisher, url, type) and every source article with its URL and outlet. |
| `list_topics` | Finding a topic page: `search` takes a name in any word order, tolerates accents and typos, and ranks by relevance. Without it, browse by `category`; `hot: true` returns the stories Daily Journal is following most closely right now. `search` and `hot` don't combine. |
| `get_topic` | Background on one topic: summary, sections, FAQ, recent news. |
| `list_datasets` | The datasets, what each covers, its `key` format and its parameters. |
| `get_dataset` | Official figures from one dataset: the whole of it, or one entry by `key` (a country, a UF, a series group). Narrow with `path`, `where`, `fields`, `offset`, `limit`. |

If the tools are not available (connector not added, or another client), read
`references/curl-api.md` and call the same public API with `curl`. If there is no shell fallback, explain that the Daily Journal MCP connection
needs to be enabled in the host application before these tools can be used.

## Flow

0. **A figure, a count, a ranking or a series** (how many women were elected
   to the Senate, how many votes a deputy got, which state spends most on payroll, the
   electricity price in Germany, who owns a mine) →
   `get_dataset` first, news after for what the figure means. Our news can quote
   several numbers for one fact; the dataset holds the one figure with its date.
1. **What's happening with X** → `search_news` with `search` (or `topic` if you
   already know the slug). Scan titles and descriptions. Search in Portuguese:
   `tarifas trump`, not `trump tariffs`.
2. **Depth, quotes or "who reported this"** → `get_news` on the one or two stories
   that matter. List results name every outlet, most articles first, and the story's
   `primary_sources`; `sources[]` in
   the detail has every article.
3. **Background, "explain", "what is", "how did we get here"** → `list_topics` with
   `search` to find the slug, then `get_topic`. A wrong slug, in `get_topic` or in
   `topic` on `search_news`, returns an error with `suggestions`,
   the closest topics with their slugs. Retry with the one that fits. An empty list
   with no error means the topic exists and nothing matched your filters, not that
   Daily Journal doesn't cover it.
4. **Big topics** come back trimmed to a 25k-character budget. Every section is
   listed with its size; read `sections_notice` and call `get_topic` again with
   `sections: ["<type>"]` for the part the user asked about. Don't fetch every
   section of a large topic.

Datasets come back within a 25,000-character budget. A list arrives a page of rows
at a time with `next_offset`; anything larger arrives as an `outline` of its fields
and sizes. Read `notice`: it names the next call (`path="pins"`, a `where` value
the field actually takes). Ask for the rows you need with `where` and `fields`
rather than paging through everything.

`category` takes English keys: `world`, `politics`, `economy`, `finance`,
`business`, `agribusiness`, `technology`, `science`, `sports`, `entertainment`, `brazil`.

`country` keeps the stories about one country: an ISO 3166-1 alpha-3 or alpha-2 code
or the Portuguese slug (`CHL`, `CL`, `chile`). Every story lists its `countries` as
alpha-3 codes; Brazil (`BRA`) is on every national story, so a story without `BRA`
is international news. Stories from before 2026-12-01 carry no country.

## Coverage limits

The tools only read public news, topics and datasets. They cannot publish, edit, or retrieve
private subscriber data. Search may return partial or loosely related matches;
check relevance before claiming coverage. If there is no relevant evidence, say
so.

## Answering

- Reply in the user's language. The content is in Portuguese; translate when the
  user writes in another language.
- Give dates. News moves fast and `published_at` is what tells the user how fresh it is.
- **Cite on every story you use**: link the Daily Journal `url` for the summary, and
  name the outlets (`outlets[].name`) — "segundo Folha e BBC". For a fact the
  original document states (the decree, the ruling, the filing), link it from
  `primary_sources[].url` and name its `publisher`. When quoting an
  outlet's own reporting, link its article from `sources[].url`.
- **Cite every figure from a dataset**: link its `page_url`, name the original
  publisher the data gives (Tesouro Nacional, ANEEL, Eurostat…) and the reference
  date or period.
- When outlets disagree or cover a story differently, say so; that comparison is
  what the source list is for.
- Don't present Daily Journal's synthesis as the original outlet's words, or the
  reverse.
