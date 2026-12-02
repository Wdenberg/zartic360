# SPEC DRIVER — ZARTIC 360°
**Status:** proposta v1.0. Escopo: reconstrução backend independente com paridade funcional v13.

## 1. Autoridade
Regras aprovadas pelo proprietário e ADRs aceitos prevalecem; esta especificação orienta o destino. O legado e suas fixtures são evidência de comportamento, não autoridade para perpetuar falhas. Divergências devem virar decisão registrada, não mudança silenciosa. Bruno Silveira mantém titularidade da ZARTIC e aprova alterações em controle, dados e produção.

## 2. Escopo
Nove abas: visão geral, recrutamento, processos e prazos, clientes, atendimentos, relatórios mensais, artigos 360, integrações e administração. DP tem permissão adicional. Auvo é somente leitura, exceto POST de autenticação. Não implementar fechamento de OS na origem, contratação automática, integração Gmail autônoma nem portal de clientes sem novo requisito aprovado.

## 3. Stack do backend
A baseline aprovada em D01 reúne Java 25 LTS, Spring Boot 4.2.0, Spring Modulith 2.2.0 e Maven Wrapper com Maven 3.9.16. Spring Data JPA, Flyway e Spring Security seguem o BOM do Boot. O mesmo BOM seleciona JUnit Jupiter 6.1.3, Mockito e Testcontainers. A estratégia inclui ArchUnit e WireMock. PostgreSQL 16 mantém os dados de negócio, Redis 7 atende cache reconstruível e RabbitMQ 4.x entra na fase assíncrona. [Versões e digests verificados](docs/B00_ENCERRAMENTO.md)

A proposta de interface usa React/TS/Vite, React Router, TanStack Query, Zod e RHF, com Vitest, Testing Library e Playwright. Nginx e Docker Compose integram a proposta de implantação. RestClient com limites de resiliência atende a porta de integração. Substituições de versão seguem o processo de ADR.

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
D02 define um monólito modular de arquitetura hexagonal, com build e ciclo de vida do backend independentes da SPA. O pacote raiz é `br.com.zartic360`. Os módulos são identity, administration, customer, serviceorder, reporting, recruitment, workflow, integration, article, dashboard e shared. Cada módulo expõe contratos públicos ou eventos explícitos. Modelo e invariantes ficam em domain, casos de uso e portas em application, adaptadores em infrastructure. Cada módulo controla seus repositórios. PostgreSQL é a fonte de verdade e shared se limita a conceitos comuns. As transações envolvem o caso de uso e os controllers retornam DTOs. Spring Modulith verifica ciclos e acesso às interfaces públicas. ArchUnit verifica a independência do domínio em relação aos adaptadores. [ADR-003](docs/ADR/ADR-003.md) · [ADR-014](docs/ADR/ADR-014.md)

## 5. Contratos transversais
API /api/v1, JSON UTF-8, datas ISO 8601, instantes UTC, competência no fuso America/Recife (confirmar calendário por contrato); dinheiro se surgir em decimal. Paginação server-side, ordenação estável, erros Problem Details com código e correlationId. Escopo de organização resolvido da sessão; nunca confiar no tenant do body. Regras de permissão verificadas na API inclusive downloads, exportações e jobs. Revisão otimista em escrita concorrente. Operações externas idempotentes. Campos ausentes de SLA continuam desconhecidos, não zero. Sem exclusão física por padrão; retenção e expurgo sob política aprovada.

### Identidade e autorização

O ADR-005 define JWT de acesso por até 15 minutos e refresh opaco de uso único, com rotação em PostgreSQL. A sessão termina no máximo 168 horas após o login. Após a criação, os instantes do login e do vencimento são imutáveis. JWT, refresh e cookies vencem até esse limite. A suspensão produz 401 nas operações que exigem sessão ativa. Os demais códigos e a exceção idempotente do logout seguem o contrato de autenticação. Cookies seguros transportam as credenciais e o servidor exige CSRF nas mutações. Em toda operação privada verifica a sessão ativa, as permissões atuais, a organização e o vínculo permitido com o recurso (Resource Ownership), com negação por padrão. O ADR-005 rege esse ciclo. [ADR-005](docs/ADR/ADR-005.md) · [Política de segurança](docs/SEGURANCA.md)

## 6. Qualidade e entrega
Cada tarefa tem teste, contrato, revisão e documentação. Logs estruturados sem dados privados; health/readiness privados, métricas de latência, falhas, backlog, cobertura de sincronização. CI executa testes e build; sem chamada à origem real. Migrations Flyway imutáveis, ddl-auto=validate. Segredos runtime, sem valores no Git. Backup restaurado antes de produção. Ver docs específicos; critérios mínimos em TEST_AGENTS.md. Bloqueios em DECISOES_PENDENTES.md.
