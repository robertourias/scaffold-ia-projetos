# Specnico

[![npm version](https://img.shields.io/npm/v/specnico.svg)](https://www.npmjs.com/package/specnico)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](#licença)

Fluxo **spec-driven agnóstico de ferramenta** para **Claude Code**, **GitHub
Copilot** e **Google AI Pro (Antigravity & Gemini CLI)**. Uma fonte única
(`AGENTS.md` + Agent Skills + núcleo de hooks) que o CLI adapta para cada
assistente.

**A proposta, em quatro pontos:**

- **Contexto antes do código.** A constituição e a memória em `.specify/memory/`
  entregam ao agente só o que ele não infere sozinho — sem inventar padrões nem
  repetir perguntas.
- **Pronto = com evidência.** Nenhum critério de aceite vira `[x]` sem a saída
  real de um comando de verificação; o que exige ação humana vira **Pendência
  Manual** rastreável.
- **Aprovar antes de implementar.** O hook `spec-gate` bloqueia a edição dos
  arquivos da Spec enquanto ela está em `review`; a aprovação é um gate humano no
  início do `/jarvis-implement`.
- **Economia de tokens.** Comandos verbosos (`test`, `build`, `lint`,
  `type-check`) rodam no subagente `runner` (somente leitura, modelo econômico) e
  voltam só como status e erros em `arquivo:linha`; rotinas independentes rodam
  em paralelo.

Inspirado no [Spec Kit](https://github.com/github/spec-kit), com aprovação
humana, hooks mecânicos e isolamento de contexto via subagentes.

---

## Instalação

**Pré-requisitos:** Node ≥ 18, git e ao menos um assistente suportado. O `gh`
(GitHub CLI) é opcional, só para abrir o PR.

```bash
cd seu-projeto

npx specnico                          # interativo (CI/não-interativo usa claude)
npx specnico --target claude,copilot  # ou informe os targets
npx specnico --target all             # claude + copilot + gemini
npx specnico --prefix-commands nicoletti   # prefixo próprio (padrão: jarvis)
```

- `--target`: `claude`, `copilot`, `gemini` ou `all`.
- `--prefix-commands <nome>`: troca o prefixo `jarvis` dos comandos (ex.:
  `/nicoletti-specify`); fica gravado no projeto e o `--upgrade` o preserva.
- Nunca sobrescreve arquivos existentes.

Depois, no assistente: `/jarvis-constitution` (projeto novo) ou
`/jarvis-onboard` (projeto que já existe — lê o código em vez de entrevistar). O
CLI indica qual usar ao fim da instalação.

---

## Atualização

```bash
npx specnico --check                             # versão, targets e drift (só leitura)
npx specnico@latest --upgrade                    # atualiza o harness
npx specnico@latest --upgrade --target +copilot  # adiciona um assistente
```

O `--upgrade` sobrescreve o harness (`AGENTS.md`, `.specify/{templates,packs,workflows,hooks}`
e os adapters), inclusive edições locais, mas **preserva** `.specify/memory/`,
`specs/` e seus `settings.json`. O `--force` sobrescreve tudo (pede confirmação).

**Migrações:** da 2.x/3.x → `--upgrade`. Do `@robertourias/scaffold-ia` 1.x →
`npx specnico@latest --migrate` (mostra o plano, preserva seu texto e gera
`.specify/memory/` + `specs/legacy/`).

---

## Comandos

| Comando | Quando | O que produz |
|---|---|---|
| `/jarvis-constitution` | 1× no projeto novo; de novo para emendar | memória do projeto, `product-backlog.md`, settings/hooks, CI |
| `/jarvis-onboard [área]` | projeto existente, no lugar da constitution | memória inferida do código, backlog com features entregues, `overview.md` |
| `/jarvis-specify [Bnn \| texto]` | especificar um item (ou requisito novo) | branch `spec/NNN-slug`, `spec.md` (Status `review`), checklist |
| `/jarvis-clarify` | Spec ambígua (`[NEEDS CLARIFICATION]`) | até 5 perguntas; respostas em `## Clarificações` |
| `/jarvis-plan` | Spec pronta para plano técnico | `plan.md` (Constitution Check, contratos), ADRs |
| `/jarvis-tasks` | plano pronto para virar trabalho | `tasks.md` em ondas (propriedade de arquivos, rastreabilidade) |
| `/jarvis-analyze` | checar consistência antes de implementar | relatório spec ↔ plan ↔ tasks ↔ constituição (só leitura) |
| `/jarvis-implement [Tnnn,…]` | executar o `tasks.md` (começa pelo gate humano) | aprovação da Spec, código em ondas, verificação final via `runner`, commit por onda, PR |
| `/jarvis-converge` | depois do implement (fecha a Spec) | fecha Pendências, roda `runner` + `reviewer`, conclui (`done`) ou lista lacunas |
| `/jarvis-review [alvo]` | revisar o diff do branch ou um alvo | revisão em 2 estágios (Funcional → Qualidade), só leitura |
| `/jarvis-fix "<sintoma>"` | bug sem Spec completa | reprodução + correção mínima + verificação, `specs/bugs/NNN-slug.md` |

Fluxo típico: `constitution`/`onboard` → por item: `specify` → [`clarify`] →
`plan` → `tasks` → [`analyze`] → `implement` → `converge`. Todo comando termina
com `Próximo:`; os que commitam perguntam `"Posso commitar?"` antes.

### Subagentes

| Subagente | Edita? | Função |
|---|---|---|
| `planner` | Specs/memória | escreve `spec.md`, `plan.md`, `tasks.md` |
| `backend` / `frontend` | só `Arquivos:` | implementa 1 tarefa por subagente, com verificação escopada |
| `reviewer` | **não** | revisão independente em 2 estágios |
| `runner` | **não** | roda comandos verbosos fora da thread principal (modelo econômico) |

### Hooks (`.specify/hooks/core/`, falham em aberto)

- `spec-gate` — aprovação/emenda de Spec exige confirmação; bloqueia os
  `Arquivos:` da Spec em `review`.
- `verify-file` — ESLint no arquivo alterado.
- `verify-project` — type-check no fim do turno quando algum `.ts`/`.tsx` mudou.

Desligar: `SPECNICO_VERIFY=0`. Detalhes e matriz de paridade em
[`.specify/hooks/README.md`](.specify/hooks/README.md).

---

## Desenvolvimento

Este repositório é o template e onde o Specnico é desenvolvido. Veja
[`CLAUDE.md`](CLAUDE.md) para a organização. Antes de commitar: `npm run check`.

## Licença

MIT
