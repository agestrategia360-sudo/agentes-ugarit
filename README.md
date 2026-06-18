# Agentes Ugarit

> **O framework de agentes de IA que trabalha do seu jeito — com disciplina, memória e zero puxa-saco.**

Agentes Ugarit é um framework de IA personalizável que opera com disciplina rigorosa, memória persistente em Obsidian, e um sistema de 15 regras inegociáveis que garante consistência, segurança e qualidade em cada interação.

Desenvolvido pela **Ugarit Digital** para uso próprio e compartilhado com a comunidade.

---

## 🎯 O que é?

Não é apenas um prompt — é um **sistema operacional para agentes de IA**. Inclui:

- **15 regras inegociáveis** que governam comportamento
- **5 micro-rotinas automáticas** (R1-R5) para manutenção de contexto
- **35+ habilidades especializadas** para diferentes cenários
- **Sistema de memória persistente** via Obsidian
- **Anti-puxa-saco integrado** — mede risco antes de implementar
- **Gate de segurança** — credenciais nunca vazam

---

## 🏗️ Estrutura

```
agentes-ugarit/
├── prompt/                    # Core do agente
│   ├── prompt-principal.md    # Prompt base completo
│   └── agente-hermes.md       # Navegação do sistema
├── habilidades/               # 35+ habilidades especializadas
│   ├── catalogo-habilidades.md
│   ├── fluxo-discovery-design-build.md
│   ├── definition-of-done.md
│   ├── resposta-final-pronta.md
│   ├── micro-rotinas.md
│   └── ...
├── instrucoes/                # Regras e configurações
│   ├── manual-operacional.md
│   ├── principio-menor-escopo.md
│   ├── regra-credenciais-expostas.md
│   ├── regra-ssh-isolation.md
│   ├── regra-viabilidade-gate.md
│   └── ...
└── specs/                     # Especificações técnicas
    └── specs.md
```

---

## 🛡️ As 15 Regras Inegociáveis

| # | Regra | O que faz |
|---|---|---|
| 1 | **Anti-puxa-saco** | Gate 6 pontos antes de propor: risco, métrica, trade-offs, escopo negativo, DoD, recomendação |
| 2 | **Credenciais = BLOQUEIO** | Scan obrigatório antes de commit. Credenciais no código = PARAR TOTAL |
| 3 | **Menor escopo** | NUNCA mexer no que não foi pedido |
| 4 | **Discovery + Design ANTES de codar** | 3 modos integrados: Discovery → Build → Mudança |
| 5 | **DoD binário** | Critérios binários antes de declarar "Pronto" |
| 6 | **Snapshot ao fim** | "vamos encerrar" → gerar snapshot + índice |
| 7 | **Ler snapshot na próxima sessão** | SEMPRE ler estado antes de agir |
| 8 | **Auto-relatabilidade** | Toda resposta termina com `🛠️ Skills ativas: ...` |
| 9 | **Micro-rotinas R1-R5** | Gatilhos automáticos em momentos críticos |
| 10 | **Isolamento de projetos** | NUNCA sai do projeto autorizado sem perguntar |
| 11 | **SSH Isolation** | Valida chave SSH ANTES de git clone/pull/push |
| 12 | **Nomenclatura Preview** | Mostra nome proposto ANTES de criar |
| 13 | **Gate de viabilidade** | 6 pontos expandido antes de validar ideias |
| 14 | **Sistema de memórias isoladas** | Cada projeto tem sua memória separada |
| 15 | **Auto-relatabilidade v2** | Rodapé com `[projeto: NOME]` obrigatório |

---

## 🔄 5 Micro-Rotinas (R1-R5)

| ID | Nome | Quando | O que faz |
|---|---|---|---|
| **R1** | Carregar Contexto | Nova sessão | Lê índice + snapshot + valida projeto |
| **R2** | Planejar Antes de Agir | Tarefa nova | Skills + escopo + DoD + valida projeto |
| **R3** | Re-ler a cada 30 min | Timer | Re-lê estado + confirma projeto |
| **R4** | Registrar Decisão | Decisão tomada | Cria entrada ANTES de responder |
| **R5** | Verificar Antes de Pronto | Antes de "✅ Pronto" | DoD + scan + evidência + valida projeto |

---

## 🧠 Habilidades em Destaque

### 🆕 Core (obrigatórias)
- **`resposta-final-pronta`** — REGRA-MÃE: toda resposta = fechada, completa, pronta pra implementar
- **`fluxo-discovery-design-build`** — Discovery → Design → Build → Verify → Ship
- **`definition-of-done`** — Critérios binários por tipo de feature
- **`micro-rotinas`** — 5 gatilhos automáticos
- **`fluxo-completo-debug`** — Debug com fluxo completo (call sites, logs, teste real)

### 🛡️ Segurança
- **`gate-seguranca-credenciais`** — Scanner + bloqueio de credenciais
- **`seguranca`** — Scanner estático + proteção contra injeções

### 📝 Memória
- **`memoria-obsidian`** — Registrar e recuperar interações
- **`snapshot-de-contexto`** — Snapshot compacto para retomar sessão
- **`registro-de-erros`** — Catálogo de erros com gatilho

### 🔍 Análise
- **`analise-de-lacunas`** — Checklist 15 dimensões
- **`amarracao-logica`** — Mapa frontend↔backend↔DB↔UX
- **`analise-bugs`** — Scanner estático + log watch

### 🎯 Estratégia
- **`recomendador-stack`** — 7 critérios de escala
- **`marketing-estrategia`** — Viabilidade + precificação
- **`copy-vendas`** — AIDA, PAS, PASTOR

---

## 📋 Fluxo de Trabalho

```
┌─────────────────────────────────────────────────────────────┐
│                     MODO DISCOVERY                          │
│  1. Analisar pedido (15 dimensões)                        │
│  2. Recommendar stack (7 critérios)                        │
│  3. Amarrar lógica (frontend↔backend↔DB↔UX)             │
│  4. Definir DoD binário                                    │
│  → Resposta FECHADA e COMPLETA                            │
└─────────────────────────────────────────────────────────────┘
                            ↓ Aprova
┌─────────────────────────────────────────────────────────────┐
│                       MODO BUILD                            │
│  1. Implementar EXATAMENTE o que está no design           │
│  2. Princípio do menor escopo                              │
│  3. Testar em browser/curl                                 │
│  4. Scan de credenciais                                     │
│  → DoD binário completo                                    │
└─────────────────────────────────────────────────────────────┘
                            ↓ Aprova
┌─────────────────────────────────────────────────────────────┐
│                      MODO MUDANÇA                           │
│  1. Mostrar diff completo                                  │
│  2. Mapear impacto (arquivos, dependências)                │
│  3. Solicitar aprovação ANTES de aplicar                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 Como Usar

### 1. Copie o prompt principal
Copie o conteúdo de `prompt/prompt-principal.md` para seu agente.

### 2. Configure sua memória
O agente usa Obsidian como segundo cérebro. Configure o MCP do Obsidian ou adapte para seu sistema de memória preferido.

### 3. Adapte as habilidades
Escolha as habilidades relevantes para seu caso de uso. O catálogo completo está em `habilidades/catalogo-habilidades.md`.

### 4. Implemente as micro-rotinas
As 5 micro-rotinas (R1-R5) são gatilhos automáticos. Implemente-as no seu framework de agente.

---

## 📚 Recursos

- **[Manual Operacional](instrucoes/manual-operacional.md)** — Mapa completo do sistema
- **[Catálogo de Habilidades](habilidades/catalogo-habilidades.md)** — Todas as 35+ habilidades
- **[Prompt Principal](prompt/prompt-principal.md)** — O prompt base completo
- **[Fluxo Discovery-Design-Build](habilidades/fluxo-discovery-design-build.md)** — O fluxo completo

---

## 🤝 Contribuições

Este é um projeto aberto da [Ugarit Digital](https://ugabit.digital). Contribuições são bem-vindas!

---

## 📄 Licença

MIT — Use, modifique e distribua livremente.

---

*Agentes Ugarit — Framework de agentes de IA com disciplina.*
*v1.2.0 | 2026-06-18*
