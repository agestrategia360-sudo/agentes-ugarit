---
tipo: navegacao
nivel: habilidades
ultima-atualizacao: 2026-06-10
---

# Habilidades do Hermes

> **Status legend:**
> - 🟢 **validada** = testada em produção, comportamento confiável
> - 🟡 **parcial** = funciona mas tem casos não cobertos
> - 🔴 **deprecada** = substituída por outra, mantida só como referência
> - 🆕 **nova (2026-06-10)** = criada na rodada de evolução do Hermes

## Habilidades Ativas

### 🆕 Habilidades Novas (criadas 2026-06-10 + 2026-06-16)
[[fluxo-completo-debug]] 🆕 — debug com fluxo completo (call sites, logs, teste real) — REGRA CRUCIAL 2026-06-16
[[principio-menor-escopo]] 🆕 — regra inegociável: nunca mexer no que não foi pedido
[[definition-of-done]] 🆕 — critérios binários de "feito" por tipo de feature
[[fluxo-discovery-design-build]] 🆕 — 3 modos integrados (Discovery/Build/Mudança), substitui GSD fraco
[[gate-seguranca-credenciais]] 🆕 — regra INEGOCIÁVEL: credenciais no código = bloqueio
[[snapshot-de-contexto]] 🆕 — snapshot compacto pra retomar sessão entre dias
[[auto-relatabilidade]] 🆕 — toda resposta termina com `🛠️ Skills ativas: ...` (auditoria em tempo real)
[[micro-rotinas]] 🆕 — 5 micro-rotinas R1-R5 (Carregar Contexto, Planejar, Re-ler, Registrar, Verificar)
[[registro-de-erros]] 🆕 — catálogo de erros com gatilho "registra esse erro"
[[analise-de-erros]] 🆕 — análise periódica + sugestões de correções (com aprovação)
[[regras-criadas]] 🆕 — sistema de promoção erro → regra (loop fechado de auto-aprendizado)
[[resposta-final-pronta]] 🆕 — REGRA-MÃE: toda resposta = fechada, completa, pronta pra implementar
[[analise-de-lacunas]] 🆕 — checklist 15 dimensões pra detectar o que falta no pedido
[[amarracao-logica]] 🆕 — mapa frontend↔backend↔DB↔UX, sem botão sem função
[[recomendador-stack]] 🆕 — 7 critérios de escala + tabela por cenário
[[modo-mudanca]] 🆕 — diff + impacto ANTES de aplicar mudança no design
[[markitdown-extractor]] 🆕 — extração de documentos limpos (PDF/DOCX/PPTX/XLSX) em Markdown via MarkItDown (Microsoft), economia massiva de tokens vs. Claude native

### 🟢 Habilidades Validadas (uso cotidiano)
[[memoria-obsidian]] 🟢 — registrar e recuperar interações no Obsidian
[[recuperacao-contexto]] 🟢 — buscar histórico relevante antes de decidir
[[gestao-notas-diarias]] 🟢 — criar e organizar notas por dia e mês
[[seguranca]] 🟢 — scanner de credenciais, proteção contra injeções, hook de bloqueio automático
[[analise-bugs]] 🟢 — scanner estático + log watch em tempo real
[[feedback-anti-puxa-saco]] 🟢 — gate global carregado em memória automática (NÃO listado em `habilidades/`, vive em `~/.claude/projects/.../memory/`)

### 🟡 Habilidades Parciais (funcionam mas revisar)
[[acesso-youtube]] 🟡 — extrai título, descrição, transcrição (nem sempre funciona via WebFetch)
[[pesquisa-web]] 🟡 — pesquisa e extrai conteúdo (nem todo site renderiza)
[[ouvinte-whatsapp]] 🟡 — ouvir mensagens, transcrever áudio, analisar mídia
[[frontend-ugarit-ui]] 🟡 — criar frontends com Next.js + GSAP + shadcn (depende do contexto)
[[biblioteca-design]] 🟡 — biblioteca anti "cara de IA" (6 camadas + receitas)
[[inspecao-browser-devtools]] 🟡 — inspecionar sites via Chrome DevTools MCP
[[copy-vendas]] 🟡 — copywriter sênior (AIDA, PAS, PASTOR)
[[marketing-estrategia]] 🟡 — estrategista brutal (viabilidade, precificação)
[[contador-tokens]] 🟡 — contabiliza tokens consumidos por sessão

### 🔴 Habilidades Deprecadas (substituídas, mantidas como legado)
[[fluxo-gsd-desenvolvimento]] 🔴 — **SUBSTITUÍDA** por [[fluxo-discovery-design-build]]. Manter como referência histórica.
[[especificacao-projetos]] 🔴 — coberta por [[fluxo-discovery-design-build]] (fase Design)
[[browser-hermes]] 🔴 — usar [[inspecao-browser-devtools]] no lugar
[[descoberta-skills]] 🔴 — `npx skills find` raramente necessário, manter como fallback
[[client-ops]] 🔴 — coberta por `01_Hermes/instrucoes/mandamentos-projetos-clientes.md` + memória
[[orquestracao-multi-agente]] 🔴 — sub-agentes só pra tarefas grandes e específicas

## Mapa: Qual Skill Usar Quando

| Situação | Skill |
|---|---|
| Bruno deu uma ideia vaga | [[principio-menor-escopo]] + [[fluxo-discovery-design-build]] (fase Discovery) |
| Vou codar feature nova | [[fluxo-discovery-design-build]] (todas as fases) |
| Vou declarar "Pronto" | [[definition-of-done]] (escolher o DoD certo) |
| Vou commitar/pushar código | [[gate-seguranca-credenciais]] (scan obrigatório) |
| Vou criar/modificar página web | [[frontend-ugarit-ui]] + [[biblioteca-design]] |
| Cliente mandou demanda | `01_Hermes/instrucoes/mandamentos-projetos-clientes.md` |
| Bug reportado | [[fluxo-completo-debug]] + [[analise-bugs]] (fluxo completo OBRIGATÓRIO antes de corrigir) |
| Pesquisa de mercado | [[pesquisa-web]] + [[marketing-estrategia]] |
| Indeciso entre opções | [[feedback-anti-puxa-saco]] (memória automática) |
| **Bruno disser "registra esse erro"** | [[registro-de-erros]] (criar entrada) |
| **Bruno disser "analisa os erros"** | [[analise-de-erros]] (gerar relatório) |
| **Bruno disser "cria regra / implementa correção"** | [[regras-criadas]] (promover erro → regra) |
| **Bruno quiser extrair conteúdo de documento (PDF, Word, Excel)** | [[markitdown-extractor]] (MarkItDown local, economia de tokens vs. Claude native) |
| **Bruno disser "vamos encerrar"** | [[snapshot-de-contexto]] (gerar snapshot) |
| **Início de nova sessão** | `00_Memoria/Indice-Mestre.md` + [[snapshot-de-contexto]] (ler último) + [[micro-rotinas]] (R1) |
| **Toda resposta** | [[auto-relatabilidade]] (rodapé de skills) |
| **Bruno fez pedido vago / MVP / feature nova** | [[resposta-final-pronta]] (MODO DISCOVERY) + [[analise-de-lacunas]] + [[recomendador-stack]] + [[amarracao-logica]] |
| **Bruno aprovou design, vou implementar** | [[fluxo-discovery-design-build]] (MODO BUILD) + [[principio-menor-escopo]] + [[definition-of-done]] |
| **Bruno pediu mudança no design** | [[modo-mudanca]] (diff + impacto) |

## Voltar
← [[agente-hermes]]
