# SPEC DRIVER — ZARTIC 360°
**Status:** proposta v1.0. Escopo: reconstrução backend independente com paridade funcional v13.

## 1. Autoridade
Regras aprovadas pelo proprietário e ADRs aceitos prevalecem; esta especificação orienta o destino. O legado e suas fixtures são evidência de comportamento, não autoridade para perpetuar falhas. Divergências devem virar decisão registrada, não mudança silenciosa. Bruno Silveira mantém titularidade da ZARTIC e aprova alterações em controle, dados e produção.

## 2. Escopo
Nove abas: visão geral, recrutamento, processos e prazos, clientes, atendimentos, relatórios mensais, artigos 360, integrações e administração. DP tem permissão adicional. Auvo é somente leitura, exceto POST de autenticação. Não implementar fechamento de OS na origem, contratação automática, integração Gmail autônoma nem portal de clientes sem novo requisito aprovado.

## 3. Stack proposta
Java 25 LTS; Spring Boot 4.2.0 conforme ADR legado, sujeito a resolução real do BOM (não assumir disponibilidade); Maven Wrapper; Spring Security, JPA, Flyway, PostgreSQL; Spring Modulith/ArchUnit conforme compatibilidade. Redis para cache reconstruível; RabbitMQ para sincronização assíncrona após fundação. RestClient e resiliência com limites. React/TS/Vite, React Router, TanStack Query, Zod, RHF; Nginx e Docker Compose. JUnit Jupiter conforme BOM, Mockito, Testcontainers, WireMock, Vitest, Testing Library, Playwright. Fixar versões e digests em B00/B01; não substituir versões sem ADR.

## 4. Arquitetura
```mermaid
flowchart TD
 U[SPA React] --> N[Nginx TLS]
 N --> A[API Spring Boot]
 A --> P[(PostgreSQL)]
 A --> O[Armazenamento privado]
 A --> C[(Redis)]
 A --> Q[RabbitMQ]
 Q --> A
 A --> V[Auvo API leitura]
```
Monólito modular; pacote br.com.zartic360; módulos identity, administration, customer, serviceorder, reporting, recruitment, workflow, integration, article, dashboard, shared. Dentro de cada módulo: domain (modelo e invariantes), application (casos de uso/portas), infrastructure (web, persistência, clientes). Domínio não depende de adaptadores. Comunicação por contratos públicos, não repositories de outro módulo; shared pequeno. Transação na aplicação; DTOs explícitos; eventos internos sem ciclo. PostgreSQL fonte de verdade. Não introduzir microserviços.

## 5. Contratos transversais
API /api/v1, JSON UTF-8, datas ISO 8601, instantes UTC, competência no fuso America/Recife (confirmar calendário por contrato); dinheiro se surgir em decimal. Paginação server-side, ordenação estável, erros Problem Details com código e correlationId. Escopo de organização resolvido da sessão; nunca confiar no tenant do body. Regras de permissão verificadas na API inclusive downloads, exportações e jobs. Revisão otimista em escrita concorrente. Operações externas idempotentes. Campos ausentes de SLA continuam desconhecidos, não zero. Sem exclusão física por padrão; retenção e expurgo sob política aprovada.

## 6. Qualidade e entrega
Cada tarefa tem teste, contrato, revisão e documentação. Logs estruturados sem dados privados; health/readiness privados, métricas de latência, falhas, backlog, cobertura de sincronização. CI executa testes e build; sem chamada à origem real. Migrations Flyway imutáveis, ddl-auto=validate. Segredos runtime, sem valores no Git. Backup restaurado antes de produção. Ver docs específicos; critérios mínimos em TEST_AGENTS.md. Bloqueios em DECISOES_PENDENTES.md.
