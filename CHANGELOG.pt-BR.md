# Changelog

[English](CHANGELOG.md) | Português

Todas as mudanças relevantes do projeto ficam registradas aqui. O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), e o projeto usa [Versionamento Semântico](https://semver.org/lang/pt-BR/):

- **MAJOR:** uma regra muda de posição, e o código que a seguia precisa mudar.
- **MINOR:** uma skill, workflow, receita ou tarefa de eval nova.
- **PATCH:** fatos revisados, correções, documentação.

`Measured` lista os números que mudaram, antes → depois, com o link para a evidência.

As entradas anteriores a 2026-12-15 foram escritas depois, a partir do histórico do git.

## [Unreleased]

## [0.5.0] — 2026-12-15

Primeira tag desde a v0.3.0: este release também entrega as mudanças da 0.4.0 e da 0.4.1 abaixo.

### Added
- Hook de sessão (`hooks/hooks.json`, `hooks/session-context.md`): uma nota curta no início da sessão lista todas as skills e diz ao agente para carregar a certa; o `validate.sh` falha se faltar alguma.
- Ponteiros para as skills correspondentes do [db-skills](https://github.com/rafapeixer/db-skills) em `postgres-pgx-pool`, `sql-queries-and-transactions`, `db-migrations` e `background-jobs-outbox`. Regras e exemplos não mudaram.
- `CHANGELOG.md`, `CHANGELOG.pt-BR.md` e a seção Versões nos dois READMEs.
- O CI revisa as migrations dos pull requests com o lurie-guard (`.github/workflows/lurie-guard.yml`).
- Benchmark: o serviço gerado de novo com a 0.4.0 e a 0.4.1, e o custo mensal de 10.000 req/s nos EUA e no Brasil, com o RDS ([BENCHMARKS.pt-BR.md](BENCHMARKS.pt-BR.md)).

### Changed
- `sqlite-single-node`: exemplos no `modernc.org/sqlite` v1.64.0 (era v1.60.1), que traz o SQLite 3.54.1; o texto da skill cita o release novo.
- Os grupos do catálogo nos READMEs e no `CLAUDE.md` se chamam Base, Dados e operação e Especializadas, em vez de "v1", "v1.1" e "v2"; o benchmark nomeia as gerações pela versão do go-skills, em vez de "v1", "v2" e "v3". A única versão é a do `.claude-plugin/plugin.json`.
- `db-migrations`: o `DROP COLUMN` da etapa de contração no exemplo bom traz uma supressão do lurie-guard que diz por que ele é seguro.

### Measured
- Capacidade dentro do SLO por réplica da API de pedidos, gerada pelo mesmo agente: 5.000 req/s (go-skills 0.3.0) → 10.000 req/s em 3 de 3 rodadas (0.4.1) ([BENCHMARKS.pt-BR.md](BENCHMARKS.pt-BR.md)).

## [0.4.1] — 2026-10-18

Nunca ganhou tag: o `plugin.json` subiu no commit `c7468ab`, mas não existe tag `v0.4.1` nem GitHub Release.

### Changed
- `overload-protection`: dimensionar o bulkhead pelo pico que a réplica admite (capacidade × chamadas por requisição × latência), não por uma média suposta.

## [0.4.0] — 2026-10-17

Nunca ganhou tag: o `plugin.json` subiu no commit `ebaab55`, mas não existe tag `v0.4.0` nem GitHub Release.

### Added
- Suíte de eval: seis casos de `claude plugin eval` com graders por regex, rodados com e sem o plugin ([evals/](evals/)).
- Benchmark: a mesma API de pedidos em Go (com e sem go-skills), Java e Python em tamanhos t4g da AWS, mais uma versão Go otimizada por perfil ([BENCHMARKS.pt-BR.md](BENCHMARKS.pt-BR.md)).
- `outbound-http-client`: timeout por chamada e circuit breaker com uma sonda em half-open (regra e exemplo novos).

### Changed
- `sql-queries-and-transactions`: uma instrução com `LEFT JOIN LATERAL` para conjuntos pequenos e limitados de filhos.
- `overload-protection`: dimensionar bulkheads pela lei de Little e nunca esperar por vaga.
- `performance-profiling`: contar idas e voltas ao banco primeiro quando syscalls dominam o perfil.

### Measured
- Nota do eval sem → com o plugin: fan-out limitado 0,33 → 1,00, tamanho do pool pgx 0,50 → 1,00, limites de container 0,67 → 1,00; os outros três casos 1,00 nos dois lados ([evals/](evals/)).

## [0.3.0] — 2026-10-17

### Added
- Primeiro release com tag: 24 skills, cada uma com exemplos bom e ruim que rodam no CI.
- `validate.sh`, `test-examples.sh` e `check-freshness.sh`: formato das seções, trechos que precisam existir nos exemplos testados, o piso do Go e a idade do `metadata.verified`.

[Unreleased]: https://github.com/rafapeixer/go-skills/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/rafapeixer/go-skills/compare/v0.3.0...v0.5.0
[0.4.1]: https://github.com/rafapeixer/go-skills/commit/c7468ab103a5aa2b482880c7092407b8f331f901
[0.4.0]: https://github.com/rafapeixer/go-skills/commit/ebaab55e8f8b29d9ea2af2e402d9c511a9be6716
[0.3.0]: https://github.com/rafapeixer/go-skills/releases/tag/v0.3.0
