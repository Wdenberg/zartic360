# Plano FRONTEND — backlog v1.0
Todas as tarefas estão PENDENTES. Dependências devem estar aceitas; não avançar automaticamente. Cada tarefa inclui implementação, documentação, teste e revisão.

## F00 — Fundação e design
- [ ] Status: PENDENTE
- Dependências: B00.
- Escopo: Vite React TS, rotas, tokens, lint/test.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Build, marca e navegação base.
- Testes: T29,T30 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## F01 — Sessão e shell
- [ ] Status: PENDENTE
- Dependências: B02,F00.
- Escopo: CSRF, cookies, refresh single-flight, rotas, cache privado.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: 401/403 distintos, logout e troca org.
- Testes: T05–T10,T26 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## F02 — Administração
- [ ] Status: PENDENTE
- Dependências: F01.
- Escopo: Membros, permissões, suspensão, auditoria.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Owner protegido, leitura/edição coerente.
- Testes: T07,T08 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## F03 — Clientes
- [ ] Status: PENDENTE
- Dependências: B03,F01.
- Escopo: Tabela paginada, filtros, formulário, importação.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Validação, vazio, erro e IDs distintos.
- Testes: T11,T12,T30 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## F04 — Integrações
- [ ] Status: PENDENTE
- Dependências: B05,F03.
- Escopo: Configuração segura, preview, job e progresso por recurso.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Sem segredos exibidos, falhas independentes.
- Testes: T13,T14 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## F05 — Atendimentos
- [ ] Status: PENDENTE
- Dependências: B06,F04.
- Escopo: Filtros TASK/TICKET, ficha técnica.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Dados faltantes explícitos.
- Testes: T04,T15 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## F06 — Relatórios
- [ ] Status: PENDENTE
- Dependências: B07,F05.
- Escopo: Competência, indicadores, fichas, notas, CSV e impressão.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Paridade visual/numérica, conflito 409.
- Testes: T04,T16,T18,T27 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## F07 — Processos
- [ ] Status: PENDENTE
- Dependências: B08,F01.
- Escopo: Modelos, etapas, responsáveis, arquivos, DP.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Restrição DP e upload/concorrência.
- Testes: T07,T17–T19 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## F08 — Recrutamento
- [ ] Status: PENDENTE
- Dependências: B09,F01.
- Escopo: Seleções, candidatos, questionários, revisão, fonte.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Sem automação de contratação; revisão e erro.
- Testes: T20–T22 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## F09 — Dashboard e artigos
- [ ] Status: PENDENTE
- Dependências: B10,F06,F07,F08.
- Escopo: Agregados e artigos autorizados.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Nove abas e permissões.
- Testes: T07,T24 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.

## F10 — E2E e homologação
- [ ] Status: PENDENTE
- Dependências: B11,F09.
- Escopo: Playwright, acessibilidade, TLS, responsividade.
- Entregáveis: código e/ou artefatos versionados do escopo, contratos e evidências.
- Critério de aceite: Regressão e aceite do proprietário.
- Testes: T01–T30 em TEST_PLAN.md.
- Encerramento: registrar arquivos, comandos, resultado, pendências e reversão.
