---
name: daily-journal-api
description: Brazilian and world news in Portuguese from Daily Journal, each story linked to its primary source (decree, court ruling, filing, official statistic) and to the reporting it cites. Use for Brazilian current events (Congresso, STF, Lula, economia, Selic), news in Portuguese, the document behind a story, or background on an ongoing story, person or scandal. Also for official figures from its datasets: 2026 election results, who sits in the Câmara and Senado, bills awaiting sanction and vetoes, Senado e-Cidadania votes, the federal budget and emendas, public debt, state and capital finances, state-owned companies, indicators for Brazil and 156 countries, electricity prices and generation capacity, mines, oil fields and power plants, CEASA food prices, open PNCP tenders, Receita Federal auctions, the slave-labour dirty list by CNPJ, the transplant waiting list, Pix scams and refunds, Sisu cut-off scores, and 2026 cyberattacks and outages. Also when they mention Daily Journal.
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

| Dataset | Holds | `key` (params) |
| --- | --- | --- |
| `eleicoes-2026` | 2026 election (TSE): candidates, who was elected, gender, party, votes | office: `senador`… (`uf`, `outcome`, `turno`) |
| `congresso` | Câmara and Senado members today; bills awaiting sanction, recent sanctions and vetoes, vetoes not yet voted | `camara`, `senado` |
| `consulta-publica` | Senado e-Cidadania YES/NO votes per proposition, daily series | e-Cidadania id |
| `orcamento` | Federal budget bills in Congress: CMO calendar, values per órgão, emendas by author | year (`autor`) |
| `divida-publica` | Public debt (Tesouro, BC): DPF, DBGG, net debt, % of GDP, Focus | series group: `headline`… |
| `contas-estaduais` | States and capitals (Siconfi): payroll against the LRF limit, revenue, spending | UF |
| `estatais` | 398 federal and state-owned companies: control, finances, dividends, boards, shareholders | slug: `petrobras`… |
| `indicadores` | Indicator series for Brazil and 156 countries (IBGE, BC, IMF, WHO…) | `brasil/pib-variacao-anual`… (`country`) |
| `electricity-prices` | Retail electricity price by country, Brazilian state and distributor | `BRA`, `BRA-SP`… (`segment`) |
| `electricity-capacity` | Installed generation capacity by country and source since 2000 (Ember) | ISO3 or `WLD` (`year`) |
| `mapa` | Brazil's major assets (fields, mines, plants, ports): owner, output, location | pin id |
| `precos-alimentos` | CEASA wholesale food prices per kg (Conab) since 2021, monthly and 12-month change | product: `tomate`… (`regiao`, `categoria`) |
| `licitacoes` | Federal tenders open on the PNCP | PNCP control number (`uf`, `q`, `ordem`) |
| `leiloes` | Lots in live Receita Federal auctions | lot id (`tipo`, `uf`, `q`, `ordem`) |
| `trabalho-escravo` | MTE slave-labour dirty list, with entries and exits | CNPJ or its 8-digit root |
| `transplantes` | SNT transplant waiting list by organ, state, sex and age, daily | organ: `rim`, `figado`… |
| `golpes-pix` | Pix scams (BC MED), monthly since 2022: disputed, accepted, amount, refunded and why the rest was not | month: `2026-10` |
| `sisu` | Sisu cut-off scores, current edition: every course per institution, cut-off by quota, daily history | institution: `ufpe` |
| `ataques-hackers` | 2026 cyberattacks and outages worldwide: victim, kind, damage, amount | case id |

`list_datasets` gives each key's full format and every parameter's values.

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
