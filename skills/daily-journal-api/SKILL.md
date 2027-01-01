---
name: daily-journal-api
description: Brazilian and world news in Portuguese from Daily Journal, each story linked to its primary source. Use for Brazilian current events (Congresso, STF, Lula, economia), the document behind a story, or background on a person or scandal. Also for official figures from its datasets: elections, Congress, federal budget, public debt, state finances and companies, civil service pay, government card, information requests, indicators, foreign trade, US measures, sanctions, BNDES loans, bank interest rates, securities offerings, real-estate funds, crypto, unclaimed money, Pix scams, betting brands, food, home and electricity prices, mines, oil, dams, tenders, auctions, jobs and AI, INSS claims, FGTS calamity withdrawal, Sisu scores, transplants, highways, drivers, stolen phones, cinema, cyberattacks, slave-labour list. Also when they mention Daily Journal.
---

# Daily Journal

Daily Journal (dailyjournal.news) is a Brazilian news publication in Portuguese
(pt-BR). The news tools return Daily Journal articles written using primary sources.
Topic pages provide background on people, institutions and ongoing stories. Datasets hold
official figures, compiled from the publishers named in each one.

## Tools

This plugin connects the Daily Journal MCP server. Six read-only tools:

| Tool | Use it for |
| --- | --- |
| `search_news` | Finding stories. No arguments = the latest news. Filters: `category`, `country`, `topic` (slug), `date_from` / `date_to` (YYYY-MM-DD), `search` (full-text, Portuguese works best), `limit`, `cursor`. |
| `get_news` | One story in full, by `slug` (not `id`): body, bullets, the primary sources behind it (`primary_sources`: title, publisher, url, type) and supplementary citations. |
| `list_topics` | Finding a topic page: `search` takes a name in any word order, tolerates accents and typos, and ranks by relevance. Without it, browse by `category`; `hot: true` returns the stories Daily Journal is following most closely right now. `search` and `hot` don't combine. |
| `get_topic` | Background on one topic: summary, sections, FAQ, recent news. |
| `list_datasets` | The datasets, what each covers, its `key` format and its parameters. |
| `get_dataset` | Official figures from one dataset: the whole of it, or one entry by `key` (a country, a UF, a series group). Narrow with `path`, `where`, `fields`, `offset`, `limit`. |

If a tool is unavailable, explain the limitation. Use only the connected tools for this plugin's coverage. Never fill gaps with other feeds.

## Flow

0. **A figure, a count, a ranking or a series** (how many women were elected
   to the Senate, how many votes a deputy got, which state spends most on payroll, the
   electricity price in Germany, who owns a mine) →
   `get_dataset` first, news after for what the figure means. Our news can quote
   several numbers for one fact; the dataset holds the one figure with its date.
1. **What's happening with X** → `search_news` with `search` (or `topic` if you
   already know the slug). Scan titles and descriptions. Search in Portuguese:
   `tarifas trump`, not `trump tariffs`.
2. **Evidence behind a story** → call `get_news` with the returned slug. Check the
   publisher, title and URL in `primary_sources`. Separate what the document states
   from Daily Journal's explanation. If there is a next cursor, continue as needed
   even when a filtered page is empty.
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
| `fila-inss` | Pending INSS benefit claims by state, benefit type and waiting time, monthly since January 2026 | month: `2026-10` |
| `sisu` | Sisu cut-off scores, current edition: every course per institution, cut-off by quota, daily history | institution: `ufpe` |
| `rodovias` | Federal highways: length, concessions, DNIT road condition and PRF crash deaths since 2017, by highway and segment | highway: `br-116` |
| `celulares-roubados` | Phones stolen in São Paulo state (SSP-SP), 2026: police reports by street, hour, brand and city | street: `avenida-paulista-sao-paulo` |
| `medidas-eua` | US Federal Register documents that reach Brazil since 2026: tariffs, antidumping, sanctions, deadlines | document number: `2026-24231` |
| `sancoes-internacionais` | US (OFAC SDN) and EU sanctions lists: totals, organizations on both, US entries and exits by month | month since 2022-10: `2026-07` |
| `comercio-exterior` | Foreign trade (Comex Stat), US$ FOB: exports and imports by product, country, state, customs office | `pais-china`, `estado-mt`, `exportacao-soja` |
| `bndes` | BNDES financing contracts since 2002: borrower, amount signed and released, rate, term, state, sector | UF or 8-digit CNPJ root |
| `juros-por-banco` | Interest rates each bank charges individuals (BC), by credit modality | modality: `cartao-de-credito` |
| `ofertas-publicas` | Securities offerings registered at the CVM since 2023: amount registered and sold, buyers | kind: `debentures`, `fidc` |
| `fundos-imobiliarios` | Real-estate funds (CVM): shareholders, equity, declared income, holdings, vacancy | trading code or CNPJ: `MXRF11` |
| `criptoativos-declarados` | Crypto operations declared to the Receita Federal, monthly by coin, Aug 2019 to Jun 2026 | coin: `USDT`, `BTC` |
| `dinheiro-esquecido` | Unclaimed money in banks (BC SVR): balance, returned, claimants, monthly | month: `2026-10` |
| `bets` | Betting brands authorised before the September 2026 ban (Fazenda): company, CNPJ, sanctions | brand, site address or CNPJ: `betano` |
| `salarios-federais` | Federal civil service pay by post and agency: median, spread, newcomers | `cargo:<id>` or `orgao:<code>` |
| `cartao-corporativo` | Federal government payment card: monthly bill by agency, secret share, cash, companies | month: `2026-11` |
| `lei-de-acesso` | Access-to-information requests to federal agencies: answers, denials, days, appeals | agency slug: `policia-federal` |
| `ia-e-emprego-jovem` | Formal hires (Caged) by age and the occupation's exposure to AI, since 2021 | CBO 2002 code: `411010` |
| `saque-calamidade` | Cities where the FGTS calamity withdrawal is open (Caixa): last day, disaster, ordinance | UF, or UF and city: `rs/caxias-do-sul` |
| `preco-dos-imoveis` | Declared apartment sale prices by neighbourhood (ITBI), last 12 months | `belo-horizonte`, `recife` |
| `barragens` | Mining dams (ANM): alert and emergency level now and by month, risk, damage, place | UF: `MG` |
| `motoristas-habilitados` | Registered drivers (Senatran) by state, sex, age and licence category | UF: `SP` |
| `bilheteria` | Cinema tickets (Ancine) by film, weekend and year since 2014, Brazilian share | year: `2026` |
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
- Link the Daily Journal story or topic using its `url`. For facts from a primary
  source, name its publisher and link `primary_sources[].url`. Attribute any
  supplementary reporting you use and link the corresponding `sources[].url`.
- **Cite every figure from a dataset**: link its `page_url`, name the original
  publisher the data gives (Tesouro Nacional, ANEEL, Eurostat…) and the reference
  date or period.
