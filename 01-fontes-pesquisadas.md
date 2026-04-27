# Fontes Pesquisadas

Data da pesquisa: 2026-04-10

---

## 1. Karpathy Gist — LLM Wiki Pattern

**URL:** https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

### Conceito Central
LLMs manteem uma wiki estruturada entre raw sources e o usuario. Em vez de RAG (retrieve on query), o LLM "le, extrai, integra no wiki existente". Wiki = conhecimento compilado, nao redescoberto a cada query.

### Arquitetura 3 Camadas
1. **Raw sources** — imutaveis (artigos, papers, dados). LLM le mas nunca modifica.
2. **Wiki** — markdown gerado pelo LLM, organizado por categoria. LLM "owns this layer entirely".
3. **Schema** — CLAUDE.md/AGENTS.md define estrutura, convencoes, workflows.

### 3 Operacoes
- **Ingest:** processa novas fontes, atualiza 10-15 pages por fonte, mantem cross-references
- **Query:** perguntas contra o wiki, sintetiza com citacoes, opcionalmente salva respostas como novas pages
- **Lint:** auditoria periodica — contradicoes, claims velhos, orphan pages, gaps

### Arquivos de Navegacao
- `index.md` — catalogo por categoria com resumos de 1 linha
- `log.md` — append-only, registro cronologico de ingests/queries/lints

### Ferramentas
- qmd (search local markdown com BM25/vector hybrid)
- Obsidian como IDE de visualizacao
- Git para versionamento
- Markdown como interface universal

### Linhagem Filosofica
Vannevar Bush — Memex (1945): "personal, curated knowledge store with associative trails". Karpathy resolve o problema que Bush nao resolveu: quem faz a manutencao.

### Uso Real Declarado
~100 artigos wiki, ~400K palavras em topicos de pesquisa. Sem RAG — index + summaries bastam nessa escala.

---

## 2. Antigravity — Karpathy LLM Knowledge Bases (blog)

**URL:** https://antigravity.codes/blog/karpathy-llm-knowledge-bases

### Evolucao Karpathy
- Fev 2025: Vibe Coding (aceitar output AI sem review)
- Dez 2025: Agentic Engineering (orquestrar agentes)
- Abr 2026: LLM Knowledge Bases (LLMs gerenciam conhecimento em si)

### Workflow 6 Passos
1. Data Ingest → `raw/`
2. LLM Compilation → wiki com backlinks, categorias, cross-refs
3. Scale → massa critica (~100 artigos) = substrate poderoso
4. Querying → perguntas complexas contra wiki compilado
5. Multi-Format Output → markdown, slides (Marp), visualizacoes (Matplotlib)
6. Health Checks → linting automatizado

### Analogia do Compilador
Raw = source code → LLM = compiler → Wiki = executable → Health checks = test suite → Queries = runtime

### Principios
- **Vault Separation** (Steph Ango, CEO Obsidian): vaults pessoais limpos, vaults AI separados
- **Traceability**: todo artigo wiki linka para raw original
- **Graph Structure**: wikilinks = Graph RAG implementado manualmente com markdown

### Patterns Avancados
- Multi-source ingestion (PDFs, YouTube, GitHub, podcasts, RSS)
- Compilation profiles (research vs competitive vs learning)
- Scheduled health checks (diario, semanal, mensal)
- Cross-wiki linking entre multiplas knowledge bases
- Version control com Git (historia de evolucao do conhecimento)

### Mudanca de Papel
Developer: prompter → agent orchestrator → **curator and questioner**

---

## 3. Antigravity — Karpathy LLM Wiki Idea File (blog)

**URL:** https://antigravity.codes/blog/karpathy-llm-wiki-idea-file

### Complementos ao Gist
- Wiki organizado em: `concepts/`, `entities/`, `sources/`, `comparisons/`
- Frontmatter requirements nos wiki pages
- Concept de "idea file" — compartilhar pattern arquitetural, nao codigo

### Ferramentas Adicionais
- **Web Clipper** para converter artigos em markdown
- **Marp** para gerar apresentacoes do wiki
- **Dataview** para dashboards dinamicos via frontmatter

### Path de Implementacao
1. Criar estrutura (raw/ + wiki/ com subdiretorios)
2. Escrever schema com convencoes
3. Configurar Obsidian + Web Clipper
4. Ingest primeiras 10-20 fontes (validacao)
5. Comecar queries e filing de insights
6. Lint periodico
7. Evoluir schema com base em padroes descobertos

---

## 4. MemPalace

**URL:** https://github.com/milla-jovovich/mempalace

### Score
96.6% LongMemEval — maior resultado benchmarkado. Local-only, sem subscricoes.

### Filosofia
Em vez de deixar AI decidir o que importa, implementa "method of loci" — organiza memorias em estruturas navegaveis. Usuario retem contexto completo.

### Hierarquia Palace
- **Wings** — pessoas ou projetos (quantidade ilimitada)
- **Rooms** — divisoes topicas dentro de wings (auth, billing, deploy)
- **Halls** — corredores por tipo de memoria conectando rooms
  - `hall_facts`: decisoes e compromissos
  - `hall_events`: sessoes, milestones, debugging
  - `hall_discoveries`: breakthroughs e insights
  - `hall_preferences`: habitos e opinioes
  - `hall_advice`: recomendacoes e solucoes
- **Tunnels** — conexoes cross-wing (ligam rooms identicos entre dominios)
- **Closets** — summary pointers direcionando ao conteudo original
- **Drawers** — arquivos verbatim originais (NUNCA sumarizados)

### Stack de 3 Camadas
- **L0** (~50 tokens): camada identidade — sempre carregada
- **L1** (~120 tokens): fatos criticos via AAAK — sempre carregada
- **L2**: recall room-specific sob demanda
- **L3**: busca semantica profunda em todo conteudo

### Tecnologia
- ChromaDB (vector storage de conversas raw)
- SQLite (knowledge graph com janelas de validade temporal)
- Busca semantica filtrada por wing/room metadata
- Estrutura melhora retrieval em 34% sobre busca nao filtrada

### AAAK Dialect (Experimental)
Sistema de abreviacao lossy. **FRACASSOU:** 84.2% vs 96.6% modo raw. Nao economiza tokens em textos pequenos. Modo verbatim e o padrao de producao.

### MCP Integration
19 tools via Model Context Protocol. Claude, ChatGPT, Cursor, Gemini podem buscar automaticamente.

### Custo
- LLM summaries approach: ~$507/ano para 650K tokens
- MemPalace com 5 buscas: ~$10/ano para 13.5K tokens

### Honest Status (Abril 2026)
Criadores reconheceram publicamente overclaims. AAAK foi mal representado. "+34% palace boost" conflata metadata filtering padrao com retrieval novel. Contradicao detection existe separado mas nao integrado. O 96.6% e definitivamente do modo verbatim raw.

---

## 5. Karpathy Repos (GitHub)

**URL:** https://github.com/karpathy?tab=repositories

### Repos Relevantes (60 total)
Nenhum repo implementa o wiki pattern. Todos sao ML/DL:
- `llm.c`, `llama2.c` — LLM training em C puro
- `minbpe` — tokenizer minimal
- `micrograd` — autograd engine
- `build-nanogpt`, `makemore` — educacionais
- `nn-zero-to-hero`, `LLM101n` — cursos
- `arxiv-sanity-lite` — paper browser

**Contribuicao de Karpathy para knowledge management e 100% conceitual** (gist + tweets), nao codigo.

---

## 6. Analise Previa MyAIOS (Sandbox)

**Path:** `D:/Projetos/03 Sandbox/mempalace-analysis/`

Analise de 2026-04-08 avaliou MemPalace para integracao com MyAIOS:
- 6 documentos (overview, value-core, value-per-project, value-per-squad, risks, recommendation)
- EPIC-MPL-001 criado mas em validacao
- Decisao: aguardar POC antes de integrar
