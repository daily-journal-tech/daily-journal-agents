# Daily Journal — Kit para Agentes

Ferramentas para agentes de IA consumirem o [Daily Journal](https://dailyjournal.news).

O Daily Journal é uma publicação de notícias e dados do Brasil e do mundo, em português. O MCP oferece notícias escritas a partir de fontes primárias. A API REST dá acesso ao acervo mais amplo e os dados vêm dos órgãos que os publicam. Cada resultado traz a URL canônica para citação.

## Duas formas de conectar

| | [Servidor MCP](https://dailyjournal.news/mcp) | Plugin (este repo) |
| --- | --- | --- |
| Onde funciona | Claude (web, desktop, Code), ChatGPT, Grok, qualquer cliente MCP | Claude (web, desktop, mobile), Cowork, Claude Code |
| Instalação | Colar uma URL | Diretório de plugins do Claude, ou clonar o repo |
| O que traz | As seis ferramentas (`search_news`, `get_news`, `list_topics`, `get_topic`, `list_datasets`, `get_dataset`) | O mesmo servidor MCP, mais um skill que ensina o fluxo e a citação, e os comandos `/resumo` e `/topico` |

O plugin inclui o servidor MCP (`.mcp.json`), então não é preciso instalar os dois. No claude.ai e no Cowork, o conector aparece na aba **Connectors** do plugin; conecte por lá (sem login, sem chave). Fora do Claude, use o servidor MCP direto.

## Servidor MCP

```bash
claude mcp add --transport http daily-journal https://dailyjournal.news/mcp
```

No Claude, ChatGPT ou Grok: Configurações → Conectores → adicionar conector personalizado → colar `https://dailyjournal.news/mcp`.

A página nessa mesma URL é o guia de instalação, em inglês e português. Sem autenticação, sem chave de API, todas as ferramentas somente leitura.

Seis ferramentas: `search_news`, `get_news`, `list_topics` e `get_topic` para
notícias e contexto, `list_datasets` e `get_dataset` para as bases de dados
(eleições de 2026, composição da Câmara e do Senado, dívida pública, contas dos
estados e capitais, estatais federais e estaduais, preço da eletricidade, capacidade
instalada de geração elétrica por país e fonte, mapa dos ativos do Brasil, ataques
hackers de 2026, licitações federais abertas, leilões da
Receita Federal, indicadores econômicos e sociais de 157 países, preços dos
alimentos no atacado das CEASAs, a lista suja do trabalho escravo, por CNPJ, o
Orçamento da União de cada ano no Congresso, com os valores por órgão e as emendas por autor, os votos SIM e NÃO da consulta pública
do e-Cidadania do Senado, a fila de transplantes do SNT, por órgão, estado, sexo e idade, e os golpes no Pix contestados no MED do Banco Central, mês a mês desde 2022, com quanto voltou para as vítimas, a fila de pedidos do INSS por estado, benefício e tempo de espera, as notas de corte do Sisu, por curso e por cota, com a nota de cada dia das inscrições, as rodovias federais, com as mortes em acidentes e a conservação de cada trecho, os celulares roubados e furtados em São Paulo, por rua, hora, marca e cidade, as medidas dos Estados Unidos que atingem o Brasil, as sanções dos EUA e da União Europeia, o comércio exterior, os financiamentos do BNDES, os juros que cada banco cobra, as ofertas públicas registradas na CVM, os fundos imobiliários, os criptoativos declarados à Receita, o dinheiro esquecido nos bancos, as marcas de bets que eram autorizadas, os salários dos servidores federais, o cartão corporativo, os pedidos pela Lei de Acesso à Informação, as contratações de jovens e a exposição à IA, o saque-calamidade do FGTS, o preço dos apartamentos em Belo Horizonte e no Recife, as barragens de mineração, os motoristas habilitados e a bilheteria dos cinemas). As bases voltam cortadas no mesmo orçamento, por `path`,
`where`, `fields` e páginas de linhas. As
páginas de tópico grandes voltam cortadas num orçamento de 25 mil caracteres,
porque `guerra-do-ira` sozinha tem ~170 mil. O índice completo das seções vem
sempre, e `sections_notice` diz qual chamada busca o que ficou de fora:
`sections: ["linha-do-tempo"]`, ou `section_offset` para continuar uma seção
maior que o orçamento.

## Plugin

No Claude: **Customize → Plugins → Discover**, procure "Daily Journal" e instale. Depois conecte o servidor na aba **Connectors** do plugin.

No Claude Code, a partir do repo:

```bash
git clone https://github.com/daily-journal-tech/daily-journal-agents.git
claude --plugin-dir ./daily-journal-agents
```

O que vem no plugin:

- **Servidor MCP** `daily-journal`: as seis ferramentas.
- **Skill** `daily-journal-api`: quando usar cada ferramenta, como lidar com tópicos grandes e como citar. Dispara sozinho em perguntas sobre notícias do Brasil.
- **`/daily-journal:resumo [tema]`**: resumo do dia, com data, link e fonte primária de cada notícia.
- **`/daily-journal:topico <tema>`**: contexto de uma pessoa, instituição ou história em andamento, a partir da página de tópico.

### Skill avulso

O skill avulso usa o mesmo servidor MCP. Conecte-o antes de instalar o skill.

```bash
D=~/.claude/skills/daily-journal-api
mkdir -p "$D"
curl -fsSL https://raw.githubusercontent.com/daily-journal-tech/daily-journal-agents/main/skills/daily-journal-api/SKILL.md -o "$D/SKILL.md"
```

## Exemplos de uso

Depois de instalar, por qualquer um dos caminhos:

**"O que aconteceu no STF esta semana?"**
O agente busca por tópico (`stf`) com filtro de data, devolve as manchetes com data e link, e cita as fontes primárias.

**"Me dá o contexto completo da guerra do Irã, com fontes."**
O agente abre a página de tópico, que traz resumo editorial, seções ordenadas, perguntas frequentes e as notícias recentes ligadas ao tema. Cada notícia recente leva à matéria do Daily Journal.

**"Qual é a dívida bruta do governo geral em relação ao PIB?"**
O agente consulta a base `divida-publica`, indica o mês de referência e cita o Banco Central.

## Uso direto (sem MCP e sem skill)

A partir de 14 de janeiro de 2027, a API exige uma chave gratuita, para 500 requisições por dia. Crie a sua em [dailyjournal.news/profile/api](https://dailyjournal.news/profile/api), guarde na variável `DAILY_JOURNAL_API_KEY` e envie no cabeçalho `X-API-Key`. Até lá, as chamadas funcionam sem chave. O servidor MCP não pede chave.

```bash
# Últimas notícias (os outros exemplos levam o mesmo cabeçalho)
curl -s -H "X-API-Key: $DAILY_JOURNAL_API_KEY" 'https://dailyjournal.news/api/public/news?limit=10' | jq '.'

# Por categoria
curl -s 'https://dailyjournal.news/api/public/news?category=world&limit=5' | jq '.items[] | {title, url, primary_sources}'

# Por tópico (slug achado em /topics?search=; slug errado responde 404 com sugestões)
curl -s 'https://dailyjournal.news/api/public/news?topic=emmanuel-macron&limit=10' | jq '.'

# Por país (código ISO alfa-3 ou alfa-2, ou o slug: CHL, CL, chile)
curl -s 'https://dailyjournal.news/api/public/news?country=chile&limit=10' | jq '.'

# Busca full-text (combina com qualquer filtro)
curl -s 'https://dailyjournal.news/api/public/news?search=trump%20tariffs&limit=10' | jq '.'

# Detalhe de uma matéria (com body, bullets, fontes citadas)
curl -s 'https://dailyjournal.news/api/public/news/{slug}' | jq '.'

# Achar um tópico pelo nome (qualquer ordem de palavras, tolera acento e erro de digitação)
curl -s 'https://dailyjournal.news/api/public/topics?search=banco%20master&limit=5' | jq '.items[] | {slug, title}'

# Páginas de tópico (cobertura evergreen; filtra por category e hot)
curl -s 'https://dailyjournal.news/api/public/topics?limit=10' | jq '.'

# Detalhe de um tópico (com seções, perguntas frequentes e notícias recentes)
curl -s 'https://dailyjournal.news/api/public/topics/{slug}?news_limit=10' | jq '.'
```

Documentação completa em [`references/curl-api.md`](skills/daily-journal-api/references/curl-api.md) ou em [dailyjournal.news/llms.txt](https://dailyjournal.news/llms.txt). A especificação OpenAPI 3.1, com o schema de cada resposta, para gerar um cliente tipado ou importar no Postman, está em [dailyjournal.news/api/public/openapi.json](https://dailyjournal.news/api/public/openapi.json).

## Como citar

Quando seu agente usar dados do Daily Journal:

- **Linkar** `items[].url` (a página do DJ) ao parafrasear a síntese editorial
- **Linkar** `sources[].url` (URL externa do veículo original) ao citar reportagem direta
- **Citar** o órgão e o documento em `primary_sources[].url` para os fatos que ele informa.

## Privacidade

Política completa: [dailyjournal.news/privacidade](https://dailyjournal.news/privacidade).

O que se aplica especificamente a estas ferramentas:

- **MCP sem conta e sem chave.** O servidor MCP não pede cadastro nem credencial, então o uso não fica ligado a um nome ou e-mail.
- **API com chave.** A partir de 14 de janeiro de 2027, a API pública exige uma chave, criada numa conta do Daily Journal com o seu e-mail. Contamos as requisições de cada chave por dia.
- **O que é registrado.** Requisições passam pelos logs de servidor padrão da nossa infraestrutura (endpoint, data e hora, user-agent, endereço IP e país derivado dele), usados para operação e diagnóstico e guardados por até um ano.
- **Métricas de uso do servidor MCP.** Cada conexão e cada chamada de ferramenta gera um evento anônimo na nossa ferramenta de análise (PostHog) com o nome e a versão do cliente MCP, o user-agent e a ferramenta chamada. Desde 22 de dezembro de 2026, o termo pesquisado em `search_news` também é registrado, sem endereço IP nem conta. Os demais parâmetros (tópico, slug, datas) não são. Não há identificador de pessoa nem perfil de usuário. Usamos isso para contar quantas chamadas recebemos, de quais clientes e sobre quais assuntos.
- **O conteúdo da conversa não chega até nós.** O agente traduz o pedido do usuário em parâmetros de busca; o texto da conversa fica no cliente.
- **Sem compartilhamento com terceiros** para publicidade ou perfilamento. Provedores de infraestrutura processam o tráfego apenas para entregá-lo.
- **Dados devolvidos são públicos.** É o mesmo conteúdo editorial publicado em dailyjournal.news.

## Segurança

Para reportar uma vulnerabilidade, veja [SECURITY.md](SECURITY.md).

## Suporte

Dúvidas, problemas ou sugestões: abra um [issue no repositório](https://github.com/daily-journal-tech/daily-journal-agents/issues).

## Licença

MIT. Ver [LICENSE](LICENSE).

---

Daily Journal | [dailyjournal.news](https://dailyjournal.news) | [@dailyjournal.news](https://www.instagram.com/dailyjournal.news)
