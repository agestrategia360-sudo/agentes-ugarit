---
name: frontend-ugarit-ui
description: Criar frontends com nível de agência — do site institucional ao SaaS completo. Nunca cara de IA, nunca template genérico.
version: 2.0.0
projeto: /home/bruno/ugarit-ui
---

# Habilidade: Frontend — Ugarit UI

## Para que serve

Template Next.js da Ugarit Digital para criar frontends para clientes e produtos internos. Do site de uma página ao SaaS completo — com identidade própria, tipografia editorial e design que não parece gerado por IA.

**A regra mais importante:** Nenhuma entrega pode ter "cara de IA". Isso é uma violação de padrão.

---

## Stack

| Tecnologia | Versão | Função |
|---|---|---|
| Next.js | 16.x | Framework (App Router + Turbopack) |
| React | 19.x | UI runtime |
| TypeScript | 5.x | Tipagem estrita |
| Tailwind CSS | 4.x | Estilos + tokens |
| shadcn/ui (Base UI) | latest | Componentes acessíveis |
| GSAP | 3.x | Animações (todos os plugins gratuitos) |
| @gsap/react | latest | Hook `useGSAP` para React |
| Fraunces | variable | Fonte display editorial (headings) |
| Plus Jakarta Sans | variable | Fonte sans profissional (body/UI) |
| Geist Mono | — | Fonte mono para código |
| next-themes | latest | Dark mode |

---

## Projeto

```
/home/bruno/ugarit-ui/
├── src/
│   ├── app/
│   │   ├── layout.tsx            ← fontes + ThemeProvider
│   │   ├── globals.css           ← design system completo
│   │   ├── page.tsx              ← landing page demo
│   │   └── dashboard/            ← dashboard SaaS demo
│   └── components/
│       ├── marketing/            ← Navbar, Hero, BentoGrid, Pricing, FAQ, Footer
│       ├── dashboard/            ← Sidebar, DashboardHeader
│       ├── animations/           ← ScrollReveal, TextSplit, Parallax, CountUp
│       └── ui/                   ← shadcn base components
└── 01_Hermes/specs/internos/ugarit-ui/    ← spec formal
```

---

## Princípios de Design — Nível de Agência

### O que NUNCA fazer (cara de IA)

- ❌ Texto com gradiente (`text-gradient-brand`, `bg-clip-text`)
- ❌ Blobs/orbes de luz com `blur-[120px]` no fundo
- ❌ Badge com ícone ✨ no topo do hero
- ❌ Cor de marca azul/roxo padrão (`#6366f1`, `#8b5cf6`)
- ❌ `border-radius: 9999px` em cartões e cards
- ❌ `font-bold tracking-tight` em todos os headings
- ❌ Fundo preto puro (#000) ou branco clínico (#fff)
- ❌ Seções centradas em tudo, todas as vezes
- ❌ Animações que distraem do conteúdo
- ❌ Emoji na interface

### O que SEMPRE fazer (agência)

- ✅ **Tipografia lidera** — fonte display editorial (Fraunces) + sans clean (Plus Jakarta Sans)
- ✅ **Restraint de cor** — máximo 2 cores de acento por projeto, paleta definida pelo cliente
- ✅ **Raio de borda sutil** — `0.25rem` padrão, quase reto, nunca pílula em cartões
- ✅ **Espaço em branco intencional** — seções com `py-32`, não comprimidas
- ✅ **Hierarquia tipográfica clara** — display → headline → body → eyebrow
- ✅ **Alinhamento à esquerda** para conteúdo editorial, centrado apenas onde faz sentido
- ✅ **Cor de marca única por projeto** — nunca reutilizar a mesma paleta entre clientes
- ✅ **Dark mode quente** — background `oklch(0.09 0.005 80)`, não preto puro

---

## Sistema de Fontes

### Padrão (editorial sofisticado)
```css
--font-display: Fraunces    /* headings, hero, logo */
--font-sans: Plus Jakarta Sans  /* body, UI, labels */
--font-mono: Geist Mono     /* código */
```

### Presets por tipo de projeto

**`studio`** — agências, design, criativo
```tsx
// layout.tsx
import { Syne, DM_Sans } from 'next/font/google'
// Syne: display + headings (geométrica, unique)
// DM Sans: body clean
// Cor: near-black + single accent bold (vermelho, laranja ou verde)
```

**`luxury`** — moda, premium, lifestyle
```tsx
import { Cormorant_Garamond, Jost } from 'next/font/google'
// Cormorant: serifada elegante, fina nos headings
// Jost: geométrica limpa no body
// Cor: creme (#f5f1eb) + dourado (oklch 0.65 0.12 55) + near-black
```

**`tech`** — SaaS, produto, startup B2B
```tsx
import { Bricolage_Grotesque, Inter } from 'next/font/google'
// Bricolage Grotesque: grotesca com personalidade nos headings
// Inter: leitura perfeita no body
// Cor: charcoal + 1 acento elétrico único (nunca azul genérico)
```

**`health`** — saúde, wellness, clínicas
```tsx
import { DM_Serif_Display, DM_Sans } from 'next/font/google'
// DM Serif Display: sereno e confiável
// DM Sans: par natural
// Cor: off-white quente + verde floresta + sage
```

**`finance`** — fintech, contabilidade, jurídico
```tsx
import { Instrument_Serif, Instrument_Sans } from 'next/font/google'
// Instrument Serif: authority e confiança
// Instrument Sans: precisão
// Cor: navy escuro + cobre + off-white
```

---

## Paletas por Indústria

### Como trocar a paleta no `globals.css`
Alterar apenas as variáveis `--brand`, `--background`, `--foreground`. O sistema todo se adapta.

**Studio (padrão do boilerplate)**
```css
--brand: oklch(0.62 0.13 55);   /* âmbar editorial */
--background: oklch(0.98 0.005 80); /* off-white quente */
```

**Luxury**
```css
--brand: oklch(0.65 0.11 55);   /* dourado */
--background: oklch(0.97 0.008 85); /* creme */
.dark { --background: oklch(0.1 0.008 85); } /* sépia escuro */
```

**Tech (dark-first)**
```css
--brand: oklch(0.72 0.18 145);  /* verde elétrico — ou definir pelo cliente */
--background: oklch(0.07 0 0);  /* quase preto neutro */
```

**Health**
```css
--brand: oklch(0.55 0.1 155);   /* verde floresta */
--background: oklch(0.97 0.01 90); /* creme suave */
```

---

## Componentes

### Landing page
```tsx
<Navbar logo="Nome" />
<Hero
  eyebrow="Rótulo da seção"
  headline="Headline em fonte display."
  subheadline="Texto de suporte, medida 65ch."
  ctaPrimary="CTA principal"
  ctaSecondary="Link secundário"
/>
<BentoGrid eyebrow="Label" title="Heading da seção." subtitle="Suporte." items={[...]} />
<Pricing eyebrow="Label" title="Heading." plans={[...]} />
<FAQ eyebrow="Label" title="Heading." items={[...]} />
<Footer logo="..." sections={[...]} />
```

### Layout do Hero
- Alinhado à esquerda, não centrado
- `eyebrow` em uppercase tracking — sem badge com ícone
- Headline com `.text-display` — fonte display grande, letra negativa
- Linha fina (`rule-h`) separando headline de body
- Body e CTA em row — texto à esquerda, botão à direita
- Sem blob de luz, sem gradiente de fundo

### Dashboard
```tsx
<Sidebar logo="..." />
<DashboardHeader title="..." user={...} />
```

### Animações GSAP
```tsx
<ScrollReveal direction="up" delay={0.2}>...</ScrollReveal>
<TextSplit type="words">Título</TextSplit>
<Parallax speed={0.3}>...</Parallax>
<CountUp end={1000} prefix="R$" />
```

---

## Classes de Tipografia

| Classe | Uso | Fonte |
|---|---|---|
| `.text-display` | Hero principal | Fraunces, clamp(3.5rem, 9vw, 8rem) |
| `.text-display-italic` | Ênfase editorial | Fraunces italic |
| `.text-headline` | Headings de seção | Fraunces, clamp(2rem, 4.5vw, 4rem) |
| `.eyebrow` | Rótulo pré-heading | Jakarta Sans, 11px uppercase tracked |
| `.measure` | Largura de leitura | max-width: 65ch |
| `.measure-sm` | Leitura compacta | max-width: 50ch |
| `.rule-h` | Linha horizontal fina | 1px, var(--border) |
| `.rule-v` | Linha vertical fina | 1px, var(--border) |
| `.glass` | Blur de nav | backdrop-filter: blur(16px) |
| `.nav-link` | Link com underline animado | Só para nav |

---

## MCP 21st.dev Magic

Instalado em `~/.claude.json` com `API_KEY` configurada.  
Usar para buscar componentes e referências de UI de alto padrão.  
Nunca usar para gerar estrutura completa de página — o resultado será genérico.

---

## Atenção — Base UI (não Radix)

A shadcn v4 usa Base UI. Diferenças críticas:
- Sem `asChild` → usar `render={<Component />}` no trigger
- `Accordion` sem `type="single"` → padrão já é single (`multiple={false}`)
- `SheetTrigger` e `DropdownMenuTrigger` aceitam `render` prop

---

## Como usar para um novo cliente

1. `cp -r /home/bruno/ugarit-ui /home/bruno/clientes/<nome>`
2. Trocar fontes em `layout.tsx` (ver presets acima)
3. Trocar `--brand` e fundo em `globals.css`
4. Substituir textos nos componentes de landing
5. `npm run dev` → verificar antes de qualquer commit
6. Deploy: `vercel` na raiz

---

## Voltar
← [[catalogo-habilidades]]
