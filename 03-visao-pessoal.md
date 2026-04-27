# Visao Pessoal — Projeto com Assinatura Sttan

Data: 2026-04-10
Status: CONCEITO INICIAL — a ser aprofundado

---

## Intencao declarada pelo Sttan

> "Quero validar e ser algo factual que possa ser usado em pequena escala ou que seja possivel somente em grande escala, ou algo mais intimista usando como algo personal para profissionais liberais em qualquer setor."

> "Virando algo criado por mim, mesmo que nao tenha sido criado do zero, mas a partir dos conceitos aprendidos — algo com a minha assinatura."

> "Ja ate pensei qual simbologia vou usar. Trazendo algo da minha ancestralidade, do meu sobrenome, regiao e simbolos e preceitos que eu acredito. Trazendo um pedaco de mim."

---

## Perguntas abertas para proxima sessao

### Escala
1. **Funciona para 1 pessoa?** — SIM, pelo que os dados mostram. Karpathy usa sozinho com ~400K palavras. MemPalace roda local com $10/ano. A versao minima e um profissional liberal com seu "palace" pessoal.
2. **Precisa de infra grande?** — NAO para uso pessoal. Markdown + ChromaDB + SQLite rodam em qualquer notebook. MCP e opcional.
3. **Escala para times?** — Karpathy ja menciona team/business wikis. MemPalace suporta multiplas wings. Mas time ≠ pessoa — governance, merge, conflitos. Isso e Tier 2, nao Tier 1.

### Identidade
4. **Qual e o sobrenome completo?** — Sttan e o handle. Ancestralidade, regiao, simbolos — precisam ser explorados na proxima sessao.
5. **Que preceitos acredita?** — a definir. Isso vai informar naming, simbologia, principios do sistema.
6. **Que profissionais liberais como target?** — advogados? medicos? consultores? coaches? arquitetos? isso muda o framing.

### Produto
7. **Open source?** — MemPalace e MIT. Karpathy gist e aberto. Derivado pode ser open source com identidade propria.
8. **Nome?** — a definir com base na simbologia pessoal.
9. **MVP: o que faz na versao 0.1?** — sugestao: palace local + wiki compilation + 1 comando de ingest. Sem MCP, sem UI, sem cloud.

---

## Hipoteses de posicionamento

### Opcao A: Tool pessoal para profissionais liberais
- "Seu segundo cerebro profissional"
- Cada profissional liberal (advogado, medico, consultor) acumula conhecimento em PDFs, emails, conversas, notas
- O sistema organiza tudo verbatim + compila wiki navegavel
- Diferencial: nao perde nada, nao depende de AI "decidir o que importa"
- **Escala:** 1 pessoa, local, ~$10/ano

### Opcao B: Framework de knowledge management
- Toolkit open-source com identidade propria
- Outros developers podem usar/extender
- CLI-first (alinhado com Constitution AIOS)
- **Escala:** comunidade, contribuicoes, forks

### Opcao C: Metodologia + ferramenta
- Nao so o software, mas a FORMA de organizar conhecimento
- Publicacao (blog, video, curso) + ferramenta de referencia
- "Metodo [Nome]" — com simbologia e principios
- **Escala:** thought leadership + ferramenta

### Opcao D: Todas as anteriores, em fases
- Fase 1: tool pessoal (Sttan usa)
- Fase 2: open source (comunidade valida)
- Fase 3: metodologia (conteudo + produto)

---

## Principios candidatos (a validar com Sttan)

Baseado no que sei do perfil ate agora:

1. **Nada se perde** — verbatim e sagrado (do MemPalace)
2. **Organize antes, nao durante** — pre-query structure (convergencia Karpathy + MemPalace)
3. **CLI first** — funciona no terminal antes de qualquer interface (da Constitution AIOS)
4. **O humano curadoria, a AI mantem** — separacao de responsabilidades (do Karpathy)
5. **Compounding > searching** — conhecimento que acumula, nao que re-busca (de ambos)
6. **Transparencia radical** — sem magic, sem hidden summarization, sem overclaims (licao do AAAK failure)

---

## Simbologia e ancestralidade

**PENDENTE — proxima sessao.**

Sttan mencionou:
- Ancestralidade ligada ao sobrenome
- Regiao de origem
- Simbolos e preceitos pessoais
- Ja pensou na simbologia

**Acao:** na proxima conversa, explorar:
- Qual o sobrenome completo e sua origem?
- Que regiao? (Brasil, qual estado/cultura?)
- Que simbolos ressoam? (natureza, geometria, elementos, animais, abstratos?)
- Que preceitos guiam? (simplicidade, verdade, ancestralidade, construcao, protecao?)
- Referencia visual ou nome ja pensado?

Isso vai informar: nome do projeto, logo conceitual, terminologia interna, principios fundamentais.

---

## Proximos passos

1. **Explorar identidade** — ancestralidade, simbologia, preceitos (conversa)
2. **Definir target** — que tipo de profissional liberal? (conversa)
3. **Escolher posicionamento** — A, B, C ou D? (decisao)
4. **Naming** — com base na simbologia definida
5. **MVP spec** — o que a versao 0.1 faz, em 1 pagina
6. **POC** — implementar o minimo para validar com dados reais do Sttan
