# Karpathy + MemPalace Nexus

## O que e isto

Analise de viabilidade para um sistema de conhecimento pessoal que une dois conceitos complementares:

- **Karpathy LLM Wiki** — raw sources compilados em wiki estruturada por LLM
- **MemPalace** — armazenamento verbatim com hierarquia espacial (method of loci)

**Hipotese central:** cada um resolve o gap do outro. Juntos, formam algo que nenhum faz sozinho.

## Status

- [x] Pesquisa de fontes (6 URLs + repos)
- [x] Analise nexialista (6 pontos de conexao reais)
- [x] Identificacao de dead ends (AAAK, Obsidian como nexo, method of loci literal)
- [ ] Validacao de escala (funciona para 1 pessoa? precisa de infra?)
- [ ] Definicao de produto (personal tool vs plataforma)
- [ ] Identidade visual e simbologia (ancestralidade Sttan)
- [ ] POC minimo

## Visao

Sistema de conhecimento com assinatura pessoal do Sttan — conectado a ancestralidade, regiao e preceitos pessoais. Nao e clone de nenhum dos dois projetos. E uma sintese autoral que usa os principios aprendidos.

## Estrutura da pasta

```
karpathy-mempalace-nexus/
  README.md                    # este arquivo
  01-fontes-pesquisadas.md     # todas as fontes com resumo
  02-analise-nexialista.md     # 6 conexoes + dead ends + sintese
  03-visao-pessoal.md          # conceito autoral, escala, identidade
```

## Projetos conectados

| Projeto | Relação | Path |
|---------|---------|------|
| **Whisper Knowledge Pipeline** | Input feeder — transcreve cursos em corpus para validação | `../whisper-knowledge-pipeline/` |
| **AI Agency Venture** | Beneficiário — usa knowledge compilada para serviço + educação | `../ai-agency-venture/` |

O pipeline Whisper produz o **primeiro corpus real** (10h+ de cursos transcritos) para validar as 6 conexões nexialistas com dados concretos — pré-requisito para artigo científico + livro.

## Publicação planejada

- **Artigo científico:** validação da técnica de knowledge compilation (Anti-RAG, 3 camadas isomórficas, compounding loop) com corpus real de cursos transcritos
- **Livro:** metodologia completa com identidade autoral Sttan — sistema de conhecimento pessoal para profissionais

## Fontes

- Karpathy Gist: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- Karpathy Repos: https://github.com/karpathy?tab=repositories
- Antigravity KB: https://antigravity.codes/blog/karpathy-llm-knowledge-bases
- Antigravity Wiki: https://antigravity.codes/blog/karpathy-llm-wiki-idea-file
- MemPalace: https://github.com/milla-jovovich/mempalace
- Analise previa MyAIOS: `D:/Projetos/03 Sandbox/mempalace-analysis/`
