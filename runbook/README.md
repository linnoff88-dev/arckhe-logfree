# Runbooks LogFree

Cada runbook segue o template: **sintoma → o que verificar → comandos seguros → quando escalar → rollback**.

| Arquivo | Sinal disparador | Severidade |
|---|---|---|
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | `/melhor-posto` 5xx > 1% por 5 min | P1 |
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | `/melhor-posto` p95 > 800ms por 5 min | P2 |
| [osrm.md](osrm.md) | `osrm.fallback` > 20% req em 5 min | P2 |
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | cobertura fresca < SLO por 6h | P2 |
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | `melhor_posto.no_result` > 20% por 30 min | P2 |
| [backup.md](backup.md) | backup diário falhou | P1 |
| [restore.md](restore.md) | restore-test semanal falhou ou restore manual | P1 |
| [audit-chain-break.md](audit-chain-break.md) | `audit.chain_break` | P1 |
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | `audit.verifier_error` | P2 |
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | DB busy/lock retry > 50/min | P2 |
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | `owner_lease.lose` | P1 |
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | `authz.deny` em rota nunca-deve-falhar | P2 |
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | volume > 80% / > 90% | P2/P1 |
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | WAL > 200 MB | P2 |
| [secrets.md](secrets.md) | rotaçêo de segredos (planejada) | — |
| [capacity.md](capacity.md) | quotas e cleanups | — |
| [rollback.md](rollback.md) | reverter deploy após bug | P1 |
| [https://linnoff88-dev.github.io/arckhe-logfree/](https://linnoff88-dev.github.io/arckhe-logfree/) | anonimizaçêo atrasada | P2 |
