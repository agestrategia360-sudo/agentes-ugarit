---
tipo: habilidade
versao: 1.0.0
autor: Hermes (Bruno Harkin)
data: 2026-06-04
---

# contador-tokens — Skill nativa do Hermes

## O que faz

Contabiliza **tokens consumidos**, **duração da sessão** e **custo estimado** de uma sessão de trabalho com Claude. Baseada na ideia do projeto [she-llac/claude-counter](https://github.com/she-llac/claude-counter), mas adaptada como skill nativa do Claude Code (em vez de extensão de browser).

## Quando usar

- Ao final da sessão: `contador-tokens` → mostra gasto da sessão de hoje
- Para comparar: `contador-tokens --comparar` → mostra a sessão anterior
- Mensal: `contador-tokens --mes 2026-06` → total do mês
- JSON: `contador-tokens --json` → saída estruturada

## Como funciona

### Estimativa de tokens
- **Heurística:** 1 token ≈ 3.5 caracteres em PT-BR (margem de 15% para BPE real)
- **Input:** nota do dia do Cofre + estimativa de system prompt (5k) + arquivos tocados
- **Output:** ~70% do input (respostas do Hermes tendem a ser mais densas)

### Custo
- Tabela atualizada em `scripts/tabela-precos.json`
- Suporta: `claude-sonnet-4-6` (padrão), `claude-opus-4-8`, `claude-haiku-4-5-20251001`
- Conversão USD → BRL via câmbio configurado (5.10 em 04/06/2026)

### Persistência
Cada sessão é salva em `dados/sessoes.jsonl` para análise histórica e auditoria mensal.

## Arquivos

```
contador-tokens/
├── SKILL.md                      ← Documentação principal (frontmatter)
├── scripts/
│   ├── contador-tokens.py        ← Lógica principal (Python 3)
│   ├── contador-tokens.sh        ← Wrapper bash
│   └── tabela-precos.json        ← Preços dos modelos
└── dados/
    └── sessoes.jsonl             ← Histórico acumulado (gerado em uso)
```

## Localização

```
/home/bruno/.claude/skills/contador-tokens/
```

## Limitação

A contagem é **estimativa** (±20% de margem), não exata. Para contagem exata, seria necessário instrumentar o harness do Claude Code — fora do escopo desta skill.

## Exemplo de saída

```
📊 Sessão Hermes — 2026-06-04 (projeto: ratoflix)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⏱  Duração:           3h 55min
📥 Tokens input:      9.048
📤 Tokens output:     6.333
🧮 Total tokens:      15.381
💰 Custo estimado:    US$ 0.1221 (R$ 0.62) — Sonnet 4.6
📁 Arquivos tocados:  4
🤖 Modelo:            claude-sonnet-4-6
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

← [[catalogo-habilidades]]
