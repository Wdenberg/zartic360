# B00.1 — Consolidação e encerramento da B00

**B00 concluída em 02/12/2026.** As seções de sondagem e inspeção abaixo preservam as evidências da B00.1.

## Deliberação de entrada na B01

Em 02/12/2026 o solicitante, no pedido “ZARTIC 360° — B01: Fundação do Backend Java”, §§ 3–6, autorizou D01, D02, ADR-001/002/003/010/014 e a execução inicial de T29 em B01, regressão em B11 e validação final em B12. Concedeu aceite técnico ao ADR-005 após sincronização dos contratos. A documentação registra 401 para suspensão, 403 para CSRF ou permissão insuficiente, 404 por invisibilidade, 503 por indisponibilidade e 204 para logout idempotente com CSRF válido, inclusive com access expirado. As regras de prazos, concorrência e coordenação da SPA constam do ADR, modelo, contrato e plano de testes. D03/D04 continuam abertas nos itens operacionais. D10 é uma baseline provisória até B11. O aceite é do solicitante nesta conversa, sem atribuição a terceiros ou autorização de produção.

Na mesma sessão, o solicitante autorizou usar o inventário e este encerramento como evidência equivalente ao relatório de entrega B00 ausente e confirmou a distribuição oficial dos 193 arquivos. Na revisão de entrada `f5d85de3ca4eb2c534b607bd8e127e6eff3cb91f`, reproduzimos o SHA-256 do inventário com 184 arquivos em `legacy/` e nove em `docs/legacy/`. A SPEC normativa é a da raiz. O pedido também autoriza iniciar exclusivamente B01.

## Stack e compatibilidade

| Componente | Baseline candidata e evidência |
|---|---|
| Java e build | Java 25 LTS. A sondagem usou JDK 25.0.5.1 e Maven 3.9.16. Maven Wrapper 3.3.4 é a versão publicada do plugin consultado para fixar essa distribuição em B01. O Boot 4.2.0 declara Java 17–27 e Maven ≥3.6.3. [Spring Boot](https://docs.spring.io/spring-boot/system-requirements.html) · [Maven Wrapper](https://maven.apache.org/wrapper/) · [Plugin 3.3.4](https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-wrapper-plugin/3.3.4/) |
| BOM e módulos | Spring Boot 4.2.0 e Spring Modulith 2.2.0. O POM de Modulith declara Boot Autoconfigure 4.2.0 e ArchUnit 1.5.1. O SHA-256 do POM do Boot e o comando de importação estão no inventário. [BOM do Boot](https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.0/spring-boot-dependencies-4.2.0.pom) · [POM do Modulith](https://repo.maven.apache.org/maven2/org/springframework/modulith/spring-modulith-core/2.2.0/spring-modulith-core-2.2.0.pom) |
| Persistência e segurança | PostgreSQL 16.16, Spring Data JPA 4.2.0, Hibernate ORM 7.4.15.Final, JDBC PostgreSQL 42.7.14, Flyway 12.11.0 com módulo PostgreSQL e Spring Security 7.2.0. O dialeto PostgreSQL do Hibernate 7.4 especifica mínimo 14. A primeira migração e o teste com o banco real cabem à B01. [Versões PostgreSQL](https://www.postgresql.org/support/versioning/) · [Dialetos do Hibernate](https://docs.hibernate.org/orm/7.4/dialect/dialect.html) · [Flyway para PostgreSQL](https://documentation.red-gate.com/flyway/reference/database-driver-reference/postgresql-database) |
| Cache e broker | Redis 7.4.12 e RabbitMQ 4.4.1. O BOM resolveu Spring Data Redis 4.2.0, Lettuce 7.8.0.RELEASE, Spring AMQP 4.2.0 e ProtonJ2 Client 1.4.0. RabbitMQ 4.4 documenta suporte a AMQP 1.0. Entrega, confirmação e replay serão exercitados em B05. O fallback do cache será exercitado em B10. [Driver Redis](https://docs.spring.io/spring-data/redis/reference/redis/drivers.html) · [Protocolos RabbitMQ](https://www.rabbitmq.com/docs/specification) |
| Testes | JUnit Jupiter **6.1.3**, engine 6.1.3, Mockito 5.24.0 e Testcontainers PostgreSQL 2.0.5 seguem o BOM do Boot. WireMock Standalone 3.13.2 é a escolha explícita fora desse gerenciamento. A versão de ArchUnit acompanha Modulith. [Sondagem B00](B00_INVENTARIO.md#versões-resolvidas-e-decisões-em-aberto) · [ADR-010](ADR/ADR-010.md) |

**JUnit 5/6.** O guia histórico pede a linha 5 e solicita conferir o BOM. O POM publicado e o runner testado sustentam Jupiter 6.1.3 para a candidata do destino. O teste de ambiente da B00 passou em Java 25 (1/1). A SPEC, o guia de testes do destino e os ADRs 002/010 passam a indicar a mesma escolha. As fixtures e o guia histórico continuam como evidência da v13.

**Sondagem complementar.** Em TEMP, ao POM de sondagem da B00 foram acrescentados os starters Boot `data-jpa`, `data-redis`, `amqp`, `security` e `flyway` (prefixo `spring-boot-starter-`), todos sem versão individual. Usar os dois BOMs e dependências listados no inventário e executar o comando abaixo com Maven 3.9.16 e um cache temporário. Resultado observado em B00.1: `BUILD SUCCESS`, saída 0. A consulta resolveu dependências e não compilou código Java. [POM e dependências de partida](B00_INVENTARIO.md#versões-resolvidas-e-decisões-em-aberto)

```text
mvn -B -ntp -f sondagem.xml -Dmaven.repo.local=<cache-temporario> org.apache.maven.plugins:maven-dependency-plugin:3.8.1:resolve -DoutputFile=resolucao.txt
```

### Imagens

Tags de versão e **digests do índice multiarquitetura** conferidos em 02/12/2026. PostgreSQL 16 e Redis 7 tiveram consultas novas. As outras três tags exatas retornaram os mesmos digests da B00. As cinco referências completas podem ser formadas como `imagem:tag@digest`. Não houve download de camadas nem teste de processo em contêiner nesta etapa.

| Imagem e tag | Digest do índice | Registro oficial |
|---|---|---|
| `postgres:16.16-bookworm` | `sha256:cd0e9518bda5f2ea667ff84d22795d089720c883f288e215d97ce57437e8ef37` | [Docker Hub](https://hub.docker.com/v2/namespaces/library/repositories/postgres/tags/16.16-bookworm) |
| `redis:7.4.12-alpine3.22` | `sha256:7f7d30b7fdd09467bac58198a1f166dd69789d348d4fe859cccb20e0cf287fbe` | [Docker Hub](https://hub.docker.com/v2/namespaces/library/repositories/redis/tags/7.4.12-alpine3.22) |
| `rabbitmq:4.4.1-management` | `sha256:d74949457982b2e9d353f8c983f6b490b3b19b83c75209761c338df4c886fc52` | [Docker Hub](https://hub.docker.com/v2/namespaces/library/repositories/rabbitmq/tags/4.4.1-management) |
| `eclipse-temurin:25.0.5.1_2-jre-noble` | `sha256:04c0a4b8142d7076cdf29a1620086935887ecb45568a24fb881234863a94ef7a` | [Docker Hub](https://hub.docker.com/v2/namespaces/library/repositories/eclipse-temurin/tags/25.0.5.1_2-jre-noble) |
| `nginx:1.30.8-alpine3.24` | `sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3` | [Docker Hub](https://hub.docker.com/v2/namespaces/library/repositories/nginx/tags/1.30.8-alpine3.24) |

Os campos `digest` das tags `16-bookworm` e `7-alpine` coincidiram com os das tags exatas acima. Ambos os índices incluíam uma variante `linux/amd64`. As sondagens anteriores de PostgreSQL 18 e Redis 8 estão datadas no inventário para rastrear a troca de linha solicitada na B00.1.

## Arquitetura, D10 e T29

**D02.** O backend independente da SPA é um monólito hexagonal sob `br.com.zartic360`. Os módulos de negócio têm contratos públicos e controlam seus repositórios. Modulith verifica ciclos e acesso a tipos internos. ArchUnit verifica a direção das dependências do domínio. PostgreSQL é a fonte de verdade, a organização vem da sessão e o escopo alcança consultas, mutações, anexos e jobs. A integração Auvo consulta dados e usa POST para autenticar. A base REST `/api/v1` coincide com os caminhos relativos do contrato, por exemplo `GET /api/v1/auth/me`. Servir SPA e API na mesma origem por Nginx é compatível com builds independentes. O pacote e os nomes de rotas dos guias v13 permanecem históricos. [Arquitetura](ADR/ADR-003.md) · [API](ADR/ADR-014.md) · [Contratos conferidos](API_CONTRACTS.md)

**D10.** Para confirmação por Bruno e infraestrutura: 4 núcleos, 16 GB de RAM, SSD de 256 GB, 100 usuários cadastrados, 30 simultâneos, 5.000 clientes e 500.000 atendimentos. Metas propostas: p95 de consultas simples ≤ 300 ms e de escritas ≤ 500 ms, relatórios consolidados em até 3 segundos, disponibilidade mensal de 99,5%, RPO de 24 horas, RTO de 4 horas, backup diário com retenção por 30 dias. A homologação definitiva cabe à B11 após confirmação dos responsáveis. Esta execução não produziu medições de capacidade, disponibilidade ou recuperação. [Procedimento proposto para B11](INFRA_DEPLOY.md#metas-provisórias-de-d10)

**T29.** B00 produz a estratégia, as ferramentas e os critérios verificáveis. B01 implementa e executa build, regras de arquitetura e verificação do UID efetivo do processo Java na imagem. B11 repete a regressão completa. B12 valida revisão, digest e imagem efetivamente promovida. A distribuição foi registrada como proposta nos dois planos. O teste do destino continua **não executado**. A deliberação posterior está registrada na ata acima. [Plano de testes](TEST_PLAN.md#distribuição-proposta-de-t29) · [Plano backend](PLANO_BACKEND.md)

## Repositório e preservação

| Local | Constatação na B00.1 |
|---|---|
| Raiz | Git ativo em `main`, remoto `origin`, HEAD `a104eb35865cb4ab5ca2310a5c68d182833707e9`. A única revisão local alcançável em branches e reflogs tem data de 02/12/2026 às 13h34 (UTC−03). Sem alterações no índice na inspeção inicial. O Git do destino não autentica o commit histórico declarado da v13. |
| `backend/` | Diretório presente e vazio, inclusive em listagem com arquivos ocultos. Ausentes Wrapper, POM do backend, módulos e imagem de aplicação. |
| `frontend/` | Diretório comum, vazio, sem alvo de link informado. O índice, a árvore de HEAD e o histórico local de todas as referências/reflogs não contêm caminhos em `frontend/`. A última gravação indicada pelo diretório foi às 12h51, antes do primeiro commit. A sequência 190 → 0 da B00 está documentada, mas o Git disponível não permite atribuir causa ou autoria. |
| `legacy/` | O estado local já continha nove exclusões rastreadas e modificação de `package-lock.json` antes da B00.1. O lockfile npm é adicional aos 193 originais. Existem dependências instaladas e diretórios gerados, incluindo `node_modules/`, `.next/`, `.vinext/`, `.wrangler/` e `.sites-runtime/`. Eles não integram o manifesto de origem. |
| `docs/` e configurações | Planos, contratos, índice e 16 ADRs do destino, mais o acervo `docs/legacy/`. Na v13 há `.gitignore`, `.npmrc`, lockfile pnpm, TSConfig e configuração Vite/Vinext. A raiz ainda carece de regras próprias de exclusão. |

**Conferência dos 193 originais.** A lista de HEAD contém 194 caminhos em `legacy/`. Excluindo dela apenas `package-lock.json`, obtêm-se os 193 nomes da referência. Na cópia temporária da B00, seu SHA-256 conjunto reproduziu `b5c533704dda458c019a3b5c07b5fb36be57f890038f17f3c688a3f37e3908bb`. Dos 193, **184** existem na árvore local do legado e **184/184** coincidem byte a byte. Os **nove** restantes coincidem byte a byte com os arquivos de mesmo caminho relativo em `docs/legacy/`: `AGENTS.md`, `QA.md`, `SPACK_DRIVER_DEVELOPER.md`, `docs/README.md`, os quatro `docs/adr/0001–0004` e `docs/recruitment-workflow.md`. É possível recuperar o mesmo hash lógico usando apenas os arquivos presentes no repositório. A exigência de encontrar os 193 nos caminhos originais não está satisfeita na árvore de trabalho.

Para reproduzir, listar `git ls-tree -r --name-only a104eb3 -- legacy`, retirar o prefixo e o lockfile npm adicional, e ordenar os caminhos em ordem ordinal. Para cada caminho usar `legacy/<caminho>` ou, na ausência, `docs/legacy/<caminho>`. Aplicar o algoritmo de SHA-256 descrito no [inventário original](B00_INVENTARIO.md#origem-e-estrutura). A B00.1 preservou o estado encontrado. A disposição pretendida para esses documentos cabe ao responsável pelo acervo.

**Versionamento.** A raiz já é um repositório. A proposta é adotar um `.gitignore` de raiz para cobrir `backend/`, `frontend/` e `infra/`. A verificação usou regras temporárias com `git -c core.excludesFile=<proposta> check-ignore -q --no-index -- <caminho>`. Nas regras atuais, dez exemplos sensíveis ou gerados retornaram 1 (fora das exclusões). Com a proposta, os dez retornaram 0 (ignorados). Os três controles legítimos — `infra/env/.env.example`, propriedades do Maven Wrapper e uma migração Flyway — continuaram elegíveis nos dois ensaios.

| Regras avaliadas para a raiz | Finalidade |
|---|---|
| `.env`, `.env.*`, `!.env.example`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `.aws/` | Configuração local, credenciais e chaves. Manter o modelo público de ambiente. |
| `node_modules/`, `target/`, `dist/`, `coverage/`, `.wrangler/`, `.sites-runtime/` | Dependências e saídas de ferramentas. |
| `backups/`, `private-data/`, `uploads/`, `*.dump`, `*.sqlite` | Cópias operacionais, anexos e bases locais. |

## Evidências e limites da execução

| Verificação | Resultado |
|---|---|
| Baseline oficial B00, reutilizado | 12/13 suítes passaram. `report-view.cjs` falhou com saída 1. Diagnóstico complementar em VM ajustada passou com saída 0. Lint saiu com 105 erros e 9 avisos. Checagem TypeScript, build Vinext e T01–T04 passaram. [Resultados por suíte](B00_INVENTARIO.md#baseline-reproduzível) |
| Maven desta etapa | Resolução do conjunto ampliado, saída 0. O escopo foi uma sondagem de metadados e artefatos em TEMP. |
| Imagens desta etapa | Cinco referências exatas verificadas no Docker Hub. Imagens de PostgreSQL e Redis também conferidas contra a tag da respectiva linha. |
| Git, frontend e integridade | `git status --short --branch`, `git ls-tree`, `git ls-files`, `git log --all --reflog -- frontend`, listagem com ocultos e conferência SHA-256. Resultado por pasta acima. |
| Verificações documentais | Validador documental e `git diff --check` terminaram com saída 0. Foram conferidos os links locais, cinco ADRs em proposta, metas D10, imagens, marcos de T29 e status B00/B01. O hash conjunto dos 193 originais e o hash do diff Git de `legacy/` coincidiram nas inspeções inicial e final. |
| Testes sem execução nova | Suítes e build v13 reutilizados da B00. T29 real, integração com serviços, benchmark D10, restauração e implantação permanecem pendentes nas etapas indicadas. |

## Aceite e condições de entrada na B01

- [x] Matriz de paridade, baseline oficial e falhas preservados.
- [x] D01 e D02 consolidadas tecnicamente, com cinco ADRs preparados para decisão. A escolha de Jupiter está documentada em todos os guias do destino afetados.
- [x] D10 documentada como proposta, com responsáveis indicados e validação em B11.
- [x] T29 tem ferramentas, critérios, evidências exigidas e etapas de execução propostas.
- [x] Conteúdo dos 193 originais conferido por hash, incluindo as nove cópias no acervo.
- [x] Distribuição do acervo confirmada pelo solicitante.
- [x] Decisões técnicas e ADRs autorizados registrados na ata acima.
- [x] Reprogramação de T29 aceita. D10 provisória.
- [x] Critérios de B00 atendidos ou reprogramados pelo solicitante. Entrada em B01 autorizada.

**Arquivos e reversão.** Esta etapa cria este relatório. Revisa os três guias `SPEC_DRIVER_DEVELOPER.md`, `SPACK_DRIVER_DEVELOPER.md` e `TEST_AGENTS.md`, os documentos `B00_INVENTARIO`, `DECISOES_PENDENTES`, `PLANO_BACKEND`, `TEST_PLAN`, `RASTREABILIDADE` e `INFRA_DEPLOY`, e os cinco ADRs indicados. Os demais ADRs e `API_CONTRACTS.md` foram consultados. Para reverter a proposta documental, retirar apenas esses acréscimos e restaurar os trechos correspondentes da revisão anterior. Manter o inventário histórico e as alterações locais do usuário. A reversão não envolve banco, serviço ou implantação.
