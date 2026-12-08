---
name: verification
description: "Define o que significa \"pronto\" neste projeto: nenhum critério de aceite vira [x] sem evidência real de comando de verificação, e todo critério que exige ação humana vira Pendência Manual rastreável. Carregada por /jarvis-implement, /jarvis-converge, /jarvis-fix, a skill quality e todos os subagentes de implementação."
---

# Skill: Verificação

Fonte canônica do que significa "pronto" neste projeto. Referenciada por
`/jarvis-implement`, `/jarvis-converge`, `/jarvis-fix`, pela skill `quality`
e pelos subagentes de implementação.

> Os comandos concretos vivem em `.specify/memory/constitution.md`, seção 4
> (Comandos de verificação) — em monorepo, também em
> `.specify/memory/projects/<apps-x>.md` do escopo. Este arquivo define **como
> usá-los**; aqueles definem **quais são**.

---

## A regra

Nenhum Critério de Aceite vira `[x]` sem que os comandos de verificação
aplicáveis tenham rodado e a **saída real** esteja registrada.

Checkbox marcado sem evidência é autodeclaração. Um agente afirmando que o
código funciona não é diferente de não ter testado — o leitor não tem como
distinguir os dois casos.

## Execução isolada (`runner`) e recorte de evidência

**Evidência real não significa log bruto.** Para economizar tokens e manter o
contexto principal limpo:

- **Na thread principal / orquestrador** (`/jarvis-implement` Passo 6,
  `/jarvis-fix`, `/jarvis-converge`, `/jarvis-review` e trabalho avulso):
  despache o subagente **`runner`** (modelo econômico, somente leitura +
  terminal). Se houver 2+ verificações independentes que não competem pelo
  mesmo recurso mutável (ex.: `lint` + `type-check` + testes unitários),
  dispare em paralelo na mesma rodada.
- **Dentro de subagentes implementadores (`backend`, `frontend`):** como já
  rodam em contexto isolado e descartável, executam os comandos localmente —
  escopados ao que alteraram — e devolvem apenas o recorte no relatório.
- **Evidência válida:** o relatório condensado do `runner` (comando executado,
  exit code, contagem de casos/erros e recorte real de ≤ 15 linhas) **satisfaz
  integralmente** o gate do `[x]` e o Estágio 1 do `reviewer`.

## O que rodar — por onda vs. ao final

Comando pesado (suíte inteira, lint/type-check do projeto, build) **não** roda a
cada tarefa/onda: roda **uma vez na verificação final** da Spec. Por onda,
verifique **só o que você alterou**.

**Por onda/tarefa — escopo do que mudou:**

| Você alterou | Rode (restrito ao alterado) |
|--------------|------|
| qualquer `.ts` / `.tsx` | type-check do escopo alterado |
| qualquer código | lint dos arquivos alterados |
| lógica de negócio ou de componente | o teste focado que cobre a mudança |

Nunca a suíte inteira, o lint/type-check do projeto todo nem build por onda —
diga qual comando focado rodou.

**Ao final da Spec — projeto inteiro (via `runner`):** suíte completa,
lint e type-check do projeto e build. É o gate do `/jarvis-implement` (Passo 6)
e do `/jarvis-converge`.

## Como reportar

```
Verificação:
  type-check: passou | falhou | não configurado
  lint:       passou | falhou | não configurado
  testes:     N passando | falhou | não configurado
  <saída relevante, recortada — máx. 15 linhas>

Pendências Manuais: (nenhuma) | <critério> — <instrução resumida>
```

## Os cinco casos

**1. Passou.** Marque `[x]`. Inclua a saída recortada.

**2. Reprovou.** Corrija e rode de novo. Não avance, não marque nada.

**3. `(não configurado)` na constituição.** Escreva literalmente:

> ⚠️ `<verificação>` não configurada neste projeto — critério não verificado.

Não marque `[x]` por essa dimensão. Não invente um comando para preencher a
lacuna.

**4. Falha pré-existente**, sem relação com sua mudança. Reporte nominalmente
(arquivo e erro), registre como dívida, e siga. Não silencie e não "conserte de
passagem" — correção fora de escopo entra no diff sem revisão.

**5. Pendência Manual.** O critério exige ação que você não consegue executar
nem verificar sozinho — teste manual em navegador/dispositivo real, credencial
ou ambiente externo que você não acessa, decisão de negócio, aprovação humana.
Não deixe isso em aberto silenciosamente e não marque `[x]` por suposição.
Anote no `tasks.md` (formato abaixo), reporte ao usuário com instrução
concreta do que fazer, e siga sem bloquear o restante da tarefa. Quando o
humano resolver, ele roda `/jarvis-converge` para fechar o critério — não é
seu trabalho como agente de implementação ficar esperando.

## Como anotar uma Pendência Manual no `tasks.md`

Logo abaixo do critério de aceite afetado — na própria tarefa, ou em
`## Pendências Manuais` quando o `/jarvis-tasks` já a previu —, insira
(mantendo o checkbox `- [ ]`):

```markdown
- [ ] <critério de aceite original>
  > 🟡 Pendência Manual: <o que falta e por que você não consegue verificar>
  > Instrução: <ação concreta que o humano precisa tomar — ex: "testar em
  > dispositivo iOS real e colar evidência", "confirmar com o time de negócio
  > se X é aceitável", "gerar a credencial Y em produção e configurar .env">
```

`/jarvis-converge` procura por esse bloco (linha `> 🟡 Pendência Manual:`)
em todo o `tasks.md` para saber o que rechecar, e o troca por
`> ✅ Pendência Manual resolvida em <data> via /jarvis-converge: <resumo>`. Não use esse formato para falhas normais (caso 2) — só para o
que está genuinamente fora do seu alcance como agente.

## Emenda em Spec aprovada

Mudança normativa numa Spec `approved` — texto de FR, user story, critério de
sucesso no `spec.md`; contrato, modelo de dados ou decisão no `plan.md` —
exige, **na mesma edição**, uma entrada em `## Emendas` do próprio arquivo:
`- YYYY-MM-DD — <o que mudou> — <por quê> — <quem>`. O hook `spec-gate`
pede confirmação humana (ou bloqueia com aviso) para edições normativas em
`spec.md` e `plan.md` aprovados. FR novo ou removido **não** é emenda — é
mudança de escopo: pare e escale ao humano.

O `tasks.md` é livre (não é emenda): marcar checkbox, anotar Pendência Manual
(aberta ou resolvida pelo `/jarvis-converge`), tarefas novas em
`## Convergência`. Também não é emenda escrever o `review.md` nem fechar a
Spec (`approved → done`, pelo `/jarvis-converge`).

## Proibido

- `--no-verify`, `--passWithNoTests`, `--force` para fazer um comando passar
- `eslint-disable` / `@ts-ignore` / `@ts-expect-error` sem comentário explicando a causa real
- `expect(true).toBe(true)`, teste que não exercita o código, ou `skip` para ficar verde
- afirmar "os testes passam" sem ter rodado nesta sessão

Fazer o sinal ficar verde não é o objetivo. O sinal existe para ser informativo;
adulterá-lo destrói a única evidência que o revisor tem.

## Se você não rodou nada

A resposta correta não é `[x]`. É:

> Implementado, **não verificado**: `<motivo>`.

Isso é uma entrega honesta e útil. Um `[x]` falso não é.

## Camadas automáticas

Os hooks em `.specify/hooks/` rodam parte disso fora do seu controle: lint por
arquivo editado e type-check no fim do turno (conforme o suporte do assistente
ativo — ver `.specify/hooks/README.md`). Hook verde **não substitui** este
gate — nenhum hook roda testes, e hooks falham em aberto (projeto sem
ESLint/TypeScript não é verificado por eles).
