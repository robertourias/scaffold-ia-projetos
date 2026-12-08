# Releases

## [Unreleased]

---

## [4.1.0] - 2026-12-07

Flag `--prefix-commands` (prefixo próprio dos comandos), verificação diferida
por onda (só o alterado; suíte/lint/type-check/build completos só no final) e
README mais enxuto. Ver [2026-12-07-4.1.0](2026-12-07-4.1.0.md).

---

## [4.0.1] - 2026-11-25

Corrige caminho relativo de `.agents/hooks.json`, leitura de `toolCall.args`/`REPO_ROOT` e contrato JSON dos hooks no Antigravity mantendo compatibilidade com o Gemini CLI. Ver [2026-11-25-4.0.1](2026-11-25-4.0.1.md).

---

## [4.0.0] - 2026-11-25

Subagente `runner` (economia de tokens), paralelismo sistemático e arquitetura agnóstica para Claude Code, GitHub Copilot e Google AI Pro (Antigravity & Gemini CLI). Ver [2026-11-25-4.0.0](2026-11-25-4.0.0.md).

---

## [3.0.0] - 2026-11-07

Comandos `/jarvis-*` alinhados ao fluxo do Spec Kit; `/jarvis-tasks` novo; `approve` removido. Ver [2026-11-07-3.0.0](2026-11-07-3.0.0.md).

---

## [2.1.1] - 2026-10-22

Nenhum comando commita sem perguntar. Ver [2026-10-22-2.1.1](2026-10-22-2.1.1.md).

---

## [2.1.0] - 2026-10-22

Novo comando `/specnico-onboard` para projetos existentes. Ver [2026-10-22](2026-10-22.md).

---

## [2.0.0] - 2026-10-20

Pacote renomeado para `specnico`. Ver [2026-10-20](2026-10-20.md) para mudanças e guia de migração.

---

## [1.2.0]

Ver [2026-05-22](2026-05-22.md).

---

<!--
Formato ao criar uma release:

## [1.0.0] - YYYY-MM-DD

### Added
- feat: ...

### Fixed
- fix: ...

### Changed
- refactor: ...
-->
