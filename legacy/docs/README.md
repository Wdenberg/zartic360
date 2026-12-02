# Guia do repositório | ZARTIC 360° Gestão interna

## O que está entregue

Referência inspecionada: versão 13, commit `8533c01ed6bef9b3ad743a3ece6af53ce75e7433`. No ZIP, o código dessa revisão e os documentos estão na mesma raiz de projeto. O README original, QA.md e docs/recruitment-workflow.md continuam sendo referências da versão atual.

| Camada | Evidência na v13 | Arquitetura solicitada ao colaborador |
|---|---|---|
| Aplicação | app/, worker/index.ts, public/internal.js, package.json. React, TypeScript, Vinext, Worker e módulos de interface em JavaScript | Front-end React/TS com React Router, TanStack Query e Zod. API Java 25/Spring Boot 4.2.0 |
| Identidade | app/chatgpt-auth.ts e lib/access.ts. Identidade fornecida pela hospedagem e matriz por módulo | Spring Security, sessão com JWT em cookie, refresh e RBAC com permissões de módulo |
| Dados e arquivos | db/schema.ts, drizzle/, .openai/hosting.json. Bindings D1 e R2 | PostgreSQL/JPA/Flyway, Redis, RabbitMQ. Definir o destino privado dos anexos |
| Entrega e testes | pnpm-lock.yaml, scripts/, tests/, QA.md | Docker, Nginx, JUnit/Mockito, Testcontainers, Vitest/Testing Library e testes de navegador |

A stack solicitada é o desenho de destino deste pacote. A comprovação de outra implementação depende de seu próprio repositório. As decisões de projeto sugeridas nos ADRs precisam de aceite e implementação antes de servirem como descrição de produção.

## Inventário funcional para homologação

| Aba | Fluxo que precisa atravessar a migração |
|---|---|
| Visão geral | Indicadores filtrados conforme as permissões |
| Recrutamento | Seleções, currículos, questionários e revisão acessíveis ao perfil autorizado |
| Processos e prazos | Modelos, etapas, responsáveis, prazos e documentos. Processos de DP têm restrição adicional |
| Clientes | Cadastro/importação por ID Auvo, preservando unidades com CNPJ igual |
| Atendimentos | Distinção entre chamado, tarefa e ficha técnica. Consultas externas de leitura |
| Relatórios mensais | Competência, amostra de SLA, revisão humana, impressão e CSV |
| Artigos 360 | Leitura autorizada da base interna |
| Integrações | Conexão Auvo, sincronização e tratamento independente de falhas por recurso |
| Administração | Usuários, suspensão, permissões por módulo e auditoria. Preservar Bruno como proprietário |

## Onde começar

- [AGENTS.md](../AGENTS.md) define papéis, titularidade e fluxo de mudança.
- [Guia de drivers](../SPACK_DRIVER_DEVELOPER.md) define contratos de provisionamento e de integração com serviços.
- [Agentes de teste](../TEST_AGENTS.md) define os critérios verificáveis da migração.
- [Design system](../design.md) contém identidade, tokens e comportamento visual.
- [ADR-0001](adr/0001-registro.md) documenta o processo de decisão.
- [ADR-0002](adr/0002-identidade.md) especifica sessão, RBAC e identidade do proprietário.
- [ADR-0003](adr/0003-dados.md) organiza persistência, cache e filas.
- [ADR-0004](adr/0004-deploy.md) descreve build, publicação e recuperação.

## Sequência de entrega à ZARTIC

Conferir as nove abas com dados sintéticos. Homologar identidade, importações e anexos. Em migração de dados reais, obter janela autorizada, exportar D1 e inventariar R2, ensaiar a restauração e reconciliar contagens, vínculos e permissões. Fazer a virada só após Bruno validar acesso administrativo e recuperação das contas. O pacote de código não contém uma exportação operacional de D1/R2.
