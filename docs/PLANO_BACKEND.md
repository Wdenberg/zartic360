# Plano BACKEND — backlog v1.0
O status consta em cada tarefa. Dependências devem estar aceitas; não avançar automaticamente. Cada tarefa inclui implementação, documentação, teste e revisão.

## B00 — Inventário e decisões
- [x] Status: CONCLUÍDA em 02/12/2026.
- Dependências: —.
- Escopo: Conferir fontes, executar baseline completo com dependências, resolver BOM e decisões bloqueantes.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Matriz paridade, versões resolvidas, falhas registradas e ADRs aprovados.
- Testes: T01–T04 executados na v13. T29 tem estratégia aceita em B00 e execução distribuída entre B01, B11 e B12.
- Evidência: 12 das 13 suítes v13 passaram. Falharam a suíte original `report-view.cjs` e o lint. T01–T04, tipos e build legado passaram. T29 do destino depende da fundação Java.
- Aceite de D01/D02, ADRs, disposição do acervo e reprogramação de T29 registrado pelo solicitante. D10 segue provisória. [Inventário](B00_INVENTARIO.md) · [Encerramento e condições de entrada na B01](B00_ENCERRAMENTO.md)
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B01 — Fundação Java
- [ ] Status: PAUSADA a pedido do solicitante em 02/12/2026. Aceites de entrada registrados. A implementação Java e os testes continuam pendentes. Antes da retomada, conferir a divergência superveniente no legado documentada no [relatório de entrega parcial](B01_RELATORIO_ENTREGA.md).
- Dependências: B00.
- Escopo: Maven wrapper, módulos, configuração, Compose PostgreSQL, Flyway, health, CI.
- Identidade em B01: prever fundação restritiva por padrão e manter os endpoints operacionais privados conforme a SPEC. Login, emissão de tokens, persistência de sessões e migrations de identidade pertencem à B02. [ADR-005](ADR/ADR-005.md)
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Build reproduzível, schema vazio, ArchUnit sem ciclos.
- Testes: T25 e, conforme reprogramação autorizada, primeira implementação e execução real de T29 pelo Wrapper, regras Modulith/ArchUnit e imagem Java com UID efetivo não-root. Registrar resultados e digest.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B02 — Identidade e administração
- [ ] Status: PENDENTE
- Dependências: B01.
- Escopo: usuários, organizações, proprietário e RBAC. Implementar o ciclo do ADR-005, persistência de sessões e gerações de refresh em PostgreSQL, autorização por organização e Resource Ownership, revogação e auditoria sanitizada.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: 15 minutos de access e teto absoluto de 168 horas desde o login, rotação atômica de uso único, revogação efetiva após commit e CSRF nas mutações. Validar sessão e permissões atuais, escopo do recurso, dupla permissão DP e proteção do proprietário. A migration de B02 formalizará FKs compostas de sessão e sucessor e o CHECK de 168 horas. Verificar a revogação por reuso em transação confirmada e o logout idempotente com access expirado. [Modelo lógico](MODELO_DE_DADOS.md#sessões-e-histórico-de-refresh)
- Testes: T05–T10 e respectivos subcenários do ADR-005 com Clock controlável, cadeia Security real e PostgreSQL/Testcontainers. T26 acompanha a integração da SPA em F01. [Plano de testes](TEST_PLAN.md#subcenários-do-adr-005)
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
- Testes: T01–T30, incluindo os subcenários do ADR-005 e a regressão completa de T29. Em B11, validar as metas provisórias de D10 após confirmação dos responsáveis e registrar medições e ensaio de recuperação.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## B12 — Migração e implantação
- [ ] Status: PENDENTE
- Dependências: B11.
- Escopo: ETL, restore, reconciliação, homologação, virada autorizada.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Paridade e titularidade confirmadas, rollback ensaiado.
- Testes: T28 e T29. Conferir a evidência de arquitetura da mesma revisão e verificar build, digest promovido e usuário efetivo na imagem final de implantação.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.
