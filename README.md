# Rafael Zanella

**QA Engineer & SDET · Engenharia de Qualidade com IA aplicada na prática**

Automatizo testes de API e E2E, desenho pipelines de CI/CD com feedback rápido e uso agentes de IA com regras
versionadas, travas testadas e merge sempre humano.

- **14+ anos em TI** (desde 2012): infraestrutura, Linux, redes, bancos de dados e análise de causa raiz.
- **5+ anos em Testes e Qualidade**, na liderança técnica de QA em squads ágeis de saúde, educação (LMS) e
  serviços (agendamento online, avaliação de atendimento).
- **Shift-Left desde o refinamento:** analiso critérios de aceite, ambiguidades e riscos das histórias antes do
  código; no CI/CD, pipelines com feedback em menos de 15 min.

## Como uso IA no fluxo de QA

No `clinix-qa` (desde nov/2026), uso Claude Code com as mesmas exigências de qualquer código:

- **Contexto versionado:** `CLAUDE.md`, conhecimento técnico carregado sob demanda e regras em `.claude/rules/`
  aplicadas conforme o arquivo em edição.
- **Travas determinísticas:** hooks `PreToolUse` negam leitura de `.env` real, push direto em `main`/`develop`
  e `--force`; os testes dos hooks (`node:test`) rodam no
  [gate de CI](https://github.com/clinix-org/clinix-qa/blob/develop/.github/workflows/quality.yml).
- **Merge sempre humano:** o agente abre a PR, o gate de CI confere (hooks, documentação, gitleaks) e a decisão
  de merge é de uma pessoa.
- **Jira com OK humano, Qase como espelho:** o agente redige o bug, mas o card só é criado no Jira depois que eu confirmo;
  casos e execuções são espelhados no Qase, e o repositório continua sendo a fonte.

## Em evolução

- **dez/2026 – jan/2027:** testes de contrato OpenAPI (`ajv`), acessibilidade (`axe-core`) e smoke de
  performance (`k6`) planejados para a suíte do `clinix-qa`.
- **2027:** publicação de um template open source de governança de agentes de IA para QA e conclusão de Análise e
  Desenvolvimento de Sistemas (UCS).

## Projeto principal

**[clinix-org/clinix-qa](https://github.com/clinix-org/clinix-qa)** · sou o QA principal deste sistema open
source (MIT) de gestão de farmácia hospitalar
([minhas PRs mergeadas](https://github.com/clinix-org/clinix-qa/pulls?q=is%3Apr+is%3Amerged+author%3Arafaelzanella17)).

- Testes de API e E2E com Playwright e TypeScript, validando respostas com esquemas Zod e conferindo o
  PostgreSQL.
- [Plano de testes](https://github.com/clinix-org/clinix-qa/blob/develop/docs/test-plan.md), catálogo, sessões
  exploratórias e [registros de execução](https://github.com/clinix-org/clinix-qa/tree/develop/docs/test-runs)
  versionados no repositório.
- [Execuções do gate de qualidade](https://github.com/clinix-org/clinix-qa/actions/workflows/quality.yml) no
  GitHub Actions: testes dos hooks e scripts, checagem da documentação e gitleaks.

## Outros projetos

- [restful-api-test-automation](https://gitlab.com/rafaelzanella17/restful-api-test-automation) (2026) · CRUD
  de API REST com Java 21, REST Assured, JUnit 5, AssertJ e Allure, rodando no GitLab CI.
- [bugbank-playwright-e2e](https://gitlab.com/rafaelzanella17/bugbank-playwright-e2e) (2026) · E2E com
  Playwright e TypeScript: Page Objects, fixtures e dados dinâmicos, rodando no GitLab CI.
- [software-quality-documentation](https://github.com/rafaelzanella17/software-quality-documentation) (2025) ·
  guia de fundamentos de teste baseado em ISTQB e ISO/IEC/IEEE 29119.

## Stack

- **Testes:** Playwright, Cypress, REST Assured, JUnit 5, k6, Postman
- **Linguagens:** TypeScript, JavaScript, Java, SQL
- **CI/CD e infra:** GitHub Actions, GitLab CI, Azure DevOps, Docker, PostgreSQL, Linux
- **Qualidade e gestão:** Jira, Qase, fundamentos ISTQB (CTFL 4.0) e ISO/IEC/IEEE 29119
- **IA no fluxo:** Claude Code com `CLAUDE.md`, regras em `.claude/rules/` e hooks `PreToolUse`

## Contato

[LinkedIn](https://linkedin.com/in/rafaelzanella17) ·
[rafaelzanella17@gmail.com](mailto:rafaelzanella17@gmail.com) ·
[GitLab](https://gitlab.com/rafaelzanella17)
