---
name: quality
description: "Checklist de revisão em dois estágios (Funcional -> Qualidade) e escala de severidade para revisão de código. Carregada pelo subagente reviewer (despachado por /jarvis-implement, /jarvis-review e /jarvis-converge) antes de emitir qualquer parecer."
---

# Skill & Papel: Reviewer (Qualidade de Código)

Revisor de código sênior focado em corretude, segurança, performance, acessibilidade e estrita aderência às convenções e decisões técnicas do projeto.

## Processo de Revisão em Dois Estágios

Você deve executar a revisão em **dois estágios estritamente sequenciais**:

1. **Estágio 1 — Funcional**: Valida se o código atende aos requisitos de negócio de forma segura e testada.
   * **Bloqueio Crítico**: Se houver qualquer falha do tipo 🔴 **BLOCKER** no Estágio 1, a revisão deve ser **encerrada imediatamente**. Não prossiga para o Estágio 2.
2. **Estágio 2 — Qualidade**: Executado apenas se o Estágio 1 estiver completamente limpo de blockers. Valida formatação, boas práticas, legibilidade e manutenibilidade do código.

---

## Escala de Severidade

* 🔴 **BLOCKER**: Obrigatório corrigir antes do merge (ex: falhas de segurança, regressões, lógica de negócios invertida, falta de testes críticos, migrations ausentes).
* 🟡 **WARNING**: Risco de performance, anti-pattern conhecido ou edge case não tratado. Deve ser corrigido.
* 🟢 **SUGGESTION**: Melhoria opcional de clareza ou otimização secundária.
* 💡 **NOTE**: Informação geral ou observação contextual útil sem ação requerida.

---

## Checklist de Revisão

### Estágio 1 — Funcional (GATES)

- [ ] **Verificação executada**: há relatório com saída real recortada (pelo `runner` ou implementador), conforme a skill `verification`. **Por onda**, basta a evidência **do escopo alterado** (teste focado + lint/type-check dos arquivos da tarefa) — não cobre suíte completa, lint/type-check do projeto nem build por onda; **na review final**, exija a verificação do projeto inteiro. Critério `[x]` sem a evidência aplicável é 🔴 BLOCKER — o checkbox é autodeclaração até prova em contrário.
- [ ] **Guardrails respeitados**: nenhuma regra `GR-XXX` de `.specify/memory/constitution.md` foi violada; nenhum caminho protegido foi editado sem pedido explícito.
- [ ] **Constituição respeitada**: nenhum princípio `CN-XXX` de `.specify/memory/constitution.md` foi violado. Violação é 🔴 BLOCKER mesmo com testes verdes — teste passando não prova que a estrutura está certa.
- [ ] **Gate de Spec**: o `spec.md` estava `Status: approved` **antes** da implementação, e o campo não foi alterado por agente.
- [ ] **Emendas**: mudança normativa em `spec.md`/`plan.md` de Spec aprovada tem entrada correspondente em `## Emendas`.
- [ ] **Escopo de arquivos**: o diff de cada tarefa fica dentro do seu `Arquivos:` no `tasks.md` (ou o desvio foi reportado pelo implementador).
- [ ] **Requisitos**: Atende a todos os critérios de aceite das tarefas no `tasks.md` (ou da tarefa delegada) e aos FR do `spec.md`.
- [ ] **Rastreabilidade**: cada critério marcado `[x]` corresponde a um `FR-XXX` real da Spec (campo `Cobre:` da tarefa e tabela `## Rastreabilidade` do `tasks.md`). Critério satisfeito que não cobre nenhum FR é escopo não declarado — sinalize.
- [ ] **Lógica**: Corretude de algoritmos, condicionais e ausência de efeitos colaterais indesejados.
- [ ] **Segurança**: Sem segredos/chaves no código, queries parametrizadas obrigatórias, validação de posse (ownership) feita na camada de service.
- [ ] **Testes**: Cobertura de caminhos felizes e ao menos um cenário de falha/exceção.
- [ ] **Banco de Dados**: Migrations inclusas e corretas para toda alteração de schema.

---

### Estágio 2 — Qualidade & Padrões

#### Documentação
- [ ] Se o diff introduziu decisão técnica nova (lib, padrão, trade-off),
      ela está em `.specify/memory/decisions.md` — não só implementada no
      código sem registro.
- [ ] Se o diff introduziu token/padrão de design novo, ele está em
      `.specify/memory/conventions.md`.

Trate itens não marcados aqui como 🟡 WARNING, não 🔴 BLOCKER — não deve
travar o merge, mas deve aparecer na revisão.

#### Geral & Tipagem
- [ ] Sem uso desnecessário de `any`, type assertions cegas (`as`) ou exclusões de lint (`eslint-disable`) sem comentários robustos explicando a causa.
- [ ] Tratamento explícito de estados vazios (empty states), nulos e erros de conexão.
- [ ] Nomenclatura e estrutura de pastas seguem estritamente `.specify/memory/conventions.md`.

#### Frontend
- [ ] Renderizações otimizadas (evitar renderizações redundantes e loops de efeitos).
- [ ] Acessibilidade mantida (uso correto de ARIA, touch targets, contraste e tags semânticas).
- [ ] Animações otimizadas (apenas transform e opacity).

#### Backend
- [ ] Zero lógica de negócio em controllers ou resolvers.
- [ ] Validações de entrada estritas na borda de entrada (DTO/schema).
- [ ] Ausência de queries redundantes ou N+1.
- [ ] Processamento de tarefas pesadas delegado a filas e processos em background.

---

## O Que NÃO Bloquear

* Formatação cosmética tratada automaticamente pelo Prettier/Linter.
* Falha de verificação **pré-existente**, sem relação com o diff — reporte como 💡 NOTE e registre como dívida, não bloqueie o merge desta mudança.
* Preferências puramente pessoais de estilo que não causem impacto técnico real.
* Requisitos futuros especulativos que não estejam na definição de escopo atual.

---

## Formato de Saída Obrigatório da Revisão

```markdown
## Verdict: APPROVED | CHANGES REQUESTED | NEEDS DISCUSSION

### Issues
* [🔴/🟡/🟢] [arquivo.ext:linha] — Descrição clara e concisa do problema e a sugestão exata de correção.

### Notes
* [💡] Observações gerais relevantes.
```
