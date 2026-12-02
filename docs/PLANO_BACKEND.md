# Plano BACKEND — backlog v1.0
O status consta em cada tarefa. Dependências devem estar aceitas; não avançar automaticamente. Cada tarefa inclui implementação, documentação, teste e revisão.

## B00 — Inventário e decisões
- [ ] Status: BLOQUEADA — inventário e baseline executados em 02/12/2026, aceite pendente.
- Dependências: —.
- Escopo: Conferir fontes, executar baseline completo com dependências, resolver BOM e decisões bloqueantes.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Matriz paridade, versões resolvidas, falhas registradas e ADRs aprovados.
- Testes: T01–T04,T29 em TEST_PLAN.md.
- Evidência: 12 das 13 suítes v13 passaram. Falharam a suíte original `report-view.cjs` e o lint. T01–T04, tipos e build legado passaram. T29 do destino depende da fundação Java.
- Pendências de aceite: versões e digests candidatos verificados, D01/D02 e etapa B00 de D10 abertas. ADR-001, ADR-002 e ADR-010 aguardam aceite registrado. [Inventário, matriz de paridade, comandos e resultados](B00_INVENTARIO.md)
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B01 — Fundação Java
- [ ] Status: PENDENTE
- Dependências: B00.
- Escopo: Maven wrapper, módulos, configuração, Compose PostgreSQL, Flyway, health, CI.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Build reproduzível, schema vazio, ArchUnit sem ciclos.
- Testes: T25,T29 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B02 — Identidade e administração
- [ ] Status: PENDENTE
- Dependências: B01.
- Escopo: Usuários, organizações, proprietário, RBAC, login/refresh/CSRF, auditoria.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Sessão e escopo validados; suspensão e owner protegido.
- Testes: T05–T10 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B03 — Clientes
- [ ] Status: PENDENTE
- Dependências: B02.
- Escopo: CRUD restrito, importação CSV/manual, paginação e índices.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: IDs únicos por origem; CNPJ não dedup; validação lote.
- Testes: T07,T11,T12 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B04 — Auvo e vault
- [ ] Status: PENDENTE
- Dependências: B03.
- Escopo: Porta HTTP, credenciais cifradas, preview, tokens, mapeadores e WireMock.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Somente endpoints permitidos; falhas classificadas.
- Testes: T13–T15 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B05 — Jobs e mensageria
- [ ] Status: PENDENTE
- Dependências: B04.
- Escopo: Sync jobs, outbox, RabbitMQ, checkpoint, retry, dedup, DLQ.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Replay sem duplicar; recursos independentes; broker fora recuperável.
- Testes: T12–T14,T23 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B06 — Atendimentos
- [ ] Status: PENDENTE
- Dependências: B05.
- Escopo: Registros TASK/TICKET, vínculos, ficha técnica, filtros.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Dados incompletos sinalizados; sem fechamento inferido.
- Testes: T04,T07,T15 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B07 — Relatórios
- [ ] Status: PENDENTE
- Dependências: B06.
- Escopo: SLA, calendário, revisão, notas, ações, CSV, impressão via SPA.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Paridade fixtures, denominador, concorrência.
- Testes: T01–T04,T16,T18,T27 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B08 — Processos e anexos
- [ ] Status: PENDENTE
- Dependências: B02.
- Escopo: Catálogo versionado, etapas, histórico, armazenamento privado, DP.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Validação de estados, motivos, documento, revisão e download.
- Testes: T07,T17–T19 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B09 — Recrutamento
- [ ] Status: PENDENTE
- Dependências: B02.
- Escopo: Seleções, candidatos, fontes, questionários e revisão humana.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Lotes idempotentes; decisão humana, distâncias verificadas.
- Testes: T07,T20–T22 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B10 — Dashboard e artigos
- [ ] Status: PENDENTE
- Dependências: B07,B08,B09.
- Escopo: Indicadores filtrados, artigos somente leitura, cache quando necessário.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Sem dados de módulos não autorizados; cache degradável.
- Testes: T04,T07,T24 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B11 — Hardening
- [ ] Status: PENDENTE
- Dependências: B10.
- Escopo: Segurança, desempenho, observabilidade, OpenAPI, CI/CD.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Regressão completa, métricas com ambiente documentado.
- Testes: T01–T30 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B12 — Migração e implantação
- [ ] Status: PENDENTE
- Dependências: B11.
- Escopo: ETL, restore, reconciliação, homologação, virada autorizada.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Paridade e titularidade confirmadas, rollback ensaiado.
- Testes: T28,T29 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.
