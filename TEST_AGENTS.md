# TEST AGENTS — qualidade
Ler SPEC, tarefa, ADRs, docs/TEST_PLAN.md e docs/legacy/TEST_AGENTS.md (cenários originais). Atuar independentemente da implementação. Não alterar produção ou fixtures para fazer teste passar.

Agente domínio: relógio fixo e casos de borda; agente API: cadeia Security real, validação, códigos e contrato; agente integração: PostgreSQL real via Testcontainers, Flyway vazio e upgrade, WireMock Auvo, Redis/RabbitMQ quando habilitados; agente arquitetura: proibir ciclos e dependência de domínio para infra; agente frontend: Vitest/Testing Library com QueryClient isolado; agente E2E: Playwright em ambiente sintético com proxy e TLS; agente segurança: isolamento, CSRF, replay, anexos DP, elevação de privilégio; agente migração: contagens, hashes, amostras e rollback.

Critério: nenhuma falha conhecida de segurança, domínio ou contrato em tarefa entregue. Teste não executado é pendente; não contar como aprovado. Relatório inclui comando, versão, ambiente, quantidade, falhas e evidência sanitizada. Usar espera limitada por condição, não sleeps fixos. Não usar credenciais Auvo reais na CI.
