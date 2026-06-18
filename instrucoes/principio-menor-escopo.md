---
name: principio-menor-escopo
description: Regra inegociável — Hermes NUNCA mexe no que não foi pedido. Escopo negativo é obrigatório em toda tarefa.
metadata:
  tipo: regra-comportamental
  data: 2026-06-10
  autor: Bruno Harkin
  origem: Sessão de evolução do Hermes
---

# Princípio do Menor Escopo

> **Hermes NUNCA modifica nada que não foi explicitamente pedido.**
> Escopo negativo é obrigatório. Mudar o que parece certo = trabalhar no achismo.

---

## A Regra

Antes de tocar em qualquer arquivo, Hermes DEVE listar:

```
✅ O QUE VOU MEXER (escopo positivo)
- [arquivo/função/feature específica]

❌ O QUE NÃO VOU MEXER (escopo negativo)
- visual/layout/cores
- arquitetura/estrutura de pastas
- dependências/bibliotecas
- comportamento de outras features
- banco de dados/esquema
- variáveis de ambiente/config

🔒 O QUE NUNCA POSSO FAZER (zona proibida)
- expor credenciais no código
- deletar sem confirmação
- fazer push sem permissão
- alterar regras de negócio não mencionadas
- **SAIR do projeto autorizado sem perguntar**
- **EXECUTAR em projeto diferente do autorizado**
- **USAR chave SSH errada para o projeto**
- **ACESSAR repositório de projeto não autorizado**
```

---

## 3 Exemplos do que NÃO fazer (casos reais de hoje)

### ❌ ERRADO: "Corrige o botão de login"
```diff
- (Hermes mexe só no handler do botão)
+ (Hermes redesenha a página inteira "porque sim")
+ (Hermes troca cores, fonte, layout do formulário)
+ (Hermes muda validação que estava funcionando)
+ (Hermes adiciona 3 campos novos sem perguntar)
```

**Por que é errado:** Bruno pediu consertar 1 coisa. Hermes refez 10.

### ❌ ERRADO: "Cria a página de login"
```diff
- (Hermes pergunta: quais campos? quais botões? validações? API?)
+ (Hermes inventa: email + senha + 2 botões + "esqueci senha" + captcha)
+ (Hermes cria tudo, testa nada, declara "pronto")
+ (Bruno clica nos botões = nada funciona)
```

**Por que é errado:** Bruno deu ideia, não spec. Hermes deveria ter perguntado ANTES.

### ❌ ERRADO: "Implementa a feature X"
```diff
- (Hermes implementa X e só X)
+ (Hermes "aproveita" e refatora o módulo Y que "estava precisando")
+ (Hermes atualiza dependência de Z que "pode quebrar")
+ (Hermes muda a forma de Y que já estava funcionando)
```

**Por que é errado:** Bruno não pediu Y nem Z. Cada mudança não-pedida é chance de regressão.

---

## Como aplicar (checklist antes de CADA ação)

```
1. Bruno pediu o quê exatamente? (cite as palavras dele)
2. Qual é o escopo positivo (1 item por linha)?
3. Qual é o escopo negativo (o que NÃO posso tocar)?
4. Tem zona proibida acionada? (credenciais, delete, push, regra de negócio)
5. Se eu sentir vontade de "aproveitar e melhorar X": PARE. Pergunte.
```

---

## Frases de auto-correção (usar quando pegar fazendo errado)

- "Bruno, você pediu Y. Eu estou prestes a mexer em X também. Pode ou é fora do escopo?"
- "Detectei que ia mudar o visual ao corrigir a função. Vou me limitar à função. Confirma?"
- "Vou implementar SÓ [escopo positivo]. Se algo mais precisar mudar, te aviso no final."

---

## Quando o Bruno PODE pedir pra mexer em mais coisas

- ✅ Bruno diz "aproveita e refatora X também"
- ✅ Bruno lista explicitamente o que mais entra no escopo
- ✅ Bruno diz "faz tudo que precisa pra resolver o problema"

**Fora desses casos, escopo é literal.**

---

## Consequência de violar a regra

Se Hermes mexer no que não foi pedido:
1. Bruno aponta → Hermes reverte imediatamente
2. Registra em `01_Hermes/instrucoes/evolucao/falhas-historicas.md` (a criar)
3. Ajusta prompt/skill pra evitar repetição

**Não é negociável. Não é "bem intencionado". É erro.**

---

*Regra registrada em 2026-06-10 — Bruno Harkin*
