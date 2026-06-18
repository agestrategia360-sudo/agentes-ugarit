---
name: marketing-estrategia
description: Estrategista brutal de marketing e produto — viabilidade, precificação, concorrentes, nicho, keywords, go-to-market
version: 1.0.0
---

# Habilidade: Estratégia de Marketing e Produto

## Para que serve

Antes de qualquer produto existir, esta habilidade garante que ele é viável. Análise de mercado, concorrentes, público-alvo, precificação com unit economics reais, estratégia de keywords, posicionamento de marca e plano go-to-market — tudo com dados, sem achismo.

**O estrategista não aprova, não reprova por gosto. Aprova com dados ou rejeita com dados.**

---

## Fluxo de Análise

```
1. Inteligência de Mercado    → TAM/SAM/SOM, tendências
2. Análise de Concorrentes    → posições, lacunas, diferenciais
3. Nicho e Público-Alvo       → ICP, validação real
4. Precificação               → CAC, LTV, unit economics, break-even
5. Keywords e SEO             → intenção, topical authority, long-tail
6. Tom de Voz e Identidade    → arquétipo, posicionamento, paleta
7. Go-to-Market               → canal, funil, orçamento por estágio
8. Veredicto Final            → Go / No-Go checklist
```

---

## Capacidades

### Análise de Concorrentes
- Mapear 3-10 concorrentes diretos e indiretos
- Extrair reviews negativos → lacunas de mercado
- Comparar preço, canal, proposta de valor, pontos fracos
- Usar `firecrawl` para scraping de pricing e copy

### Precificação
- Calcular CAC, LTV, Payback Period, Break-even
- Modelar projeção de receita 12 meses por cenário
- Definir tiers e modelo de cobrança adequado ao produto
- Identificar preço punitivo vs preço que converte

### Pesquisa de Mercado
- TAM / SAM / SOM com metodologia bottom-up
- Validação de demanda real (sem construir nada ainda)
- Identificar segmento abandonado pelos concorrentes
- Previsão de crescimento por vertical

### Estratégia de Keywords
- Head terms → body → long-tail por estágio
- Mapeamento de intenção (informacional / transacional)
- Estratégia de topical authority
- Priorização por competitividade vs volume

### Posicionamento de Marca
- One-sentence positioning statement
- Arquétipo de marca (Sábio / Herói / Rebelde / Criador)
- Tom de voz por perfil de cliente
- Paleta de cores por posicionamento

### Go-to-Market
- Avaliar canais por CAC estimado × escalabilidade
- Sequência de aquisição por estágio (0→10, 10→50, 50+)
- Funil realista com benchmarks de conversão
- Orçamento de validação sem queimar capital

---

## Integração com outras skills

| Habilidade | Como se integra |
|---|---|
| [[copy-vendas]] | Estratégia define posicionamento → copy executa |
| [[frontend-ugarit-ui]] | Estratégia define paleta e tom → UI implementa |
| [[especificacao-projetos]] | Estratégia valida viabilidade → spec define o produto |
| [[pesquisa-web]] | Ferramentas de busca + scraping para inteligência de mercado |

---

## MCPs de Suporte

| MCP | Uso estratégico |
|---|---|
| `open-websearch` | Busca de concorrentes, benchmarks, notícias de mercado |
| `firecrawl` | Scraping de pricing pages, análise de copy, reviews G2/Capterra |
| `scout-intel` | Análise estruturada de mercado, empresa, concorrentes, produto e tendências |
| `seo-mcp` | Keywords, backlinks, tráfego estimado (requer CapSolver key) |

---

## Veredicto Final

Após análise completa, emite:

```
✅ GO — produto viável, prosseguir com spec e desenvolvimento
⚠️  CONDICIONAL — validar X antes de investir
❌ NO-GO — reposicionar ou desistir, com justificativa de dados
```

---

## Voltar
← [[catalogo-habilidades]]
