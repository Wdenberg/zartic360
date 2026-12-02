# B01 — Registro de pausa

**02/12/2026, 17h13 (UTC−03).** Execução pausada a pedido do solicitante após a formalização das decisões de entrada e antes da implementação. O diretório `backend/` estava vazio na pausa. A revisão de entrada foi `f5d85de3ca4eb2c534b607bd8e127e6eff3cb91f`, na branch `main`. As edições documentais estão na árvore de trabalho, sem commit ou push.

## Encerramento da B00 e decisões registradas

- B00 concluída com base no inventário e no encerramento. O solicitante autorizou expressamente o uso conjunto dos dois documentos como equivalente ao relatório B00 ausente e confirmou a distribuição de 184 arquivos em `legacy/` e nove em `docs/legacy/`. O baseline histórico registra 12/13 suítes aprovadas, falha em `report-view.cjs`, diagnóstico complementar aprovado, 105 erros e nove avisos de lint, tipos e build Vinext aprovados. [Ata de entrada](B00_ENCERRAMENTO.md#deliberação-de-entrada-na-b01) · [Inventário](B00_INVENTARIO.md)
- D01, D02 e ADR-001/002/003/010/014 aceitos pelo solicitante. T29 tem primeira execução programada em B01, regressão em B11 e validação final em B12. D10 permanece provisória até homologação em B11.
- ADR-005 aceito tecnicamente para B02. O modelo e os contratos contemplam organização explícita, FKs compostas, sucessor UUID, prazo imutável de 168 horas, vencimento limitado das duas credenciais, revogação confirmada antes do 401, refresh coordenado entre abas e logout idempotente com CSRF. Suspensão recebe 401 nas operações que exigem sessão ativa. D03 e D04 preservam as pendências de provisionamento, recuperação, MFA, matriz e delegação. [ADR-005](ADR/ADR-005.md) · [Contrato HTTP](API_CONTRACTS.md) · [Modelo lógico](MODELO_DE_DADOS.md)
- A leitura abrangeu os guias da raiz, os 16 ADRs e seu índice, a documentação listada no pedido que estava disponível, o README e os guias históricos de titularidade e qualidade. A SPEC normativa encontrada é `SPEC_DRIVER_DEVELOPER.md` na raiz.

## Evidências desta execução

| Verificação | Resultado |
|---|---|
| `git status --short --branch` e `git rev-parse HEAD` na entrada | Árvore limpa em `main`, revisão registrada acima. |
| SHA-256 dos 193 originais na entrada | `b5c533704dda458c019a3b5c07b5fb36be57f890038f17f3c688a3f37e3908bb`, igual ao inventário. |
| Conferência de integridade na pausa | SHA-256 conjunto `9efc28cf99a4de7a0740c064e4e9dc1233089091f058c61e95a1b22204a45971`. A comparação por arquivo contra a cópia preservada da B00 apontou uma diferença em `legacy/app/api/internal/[...path]/route.ts`. O Git também sinalizou o arquivo como modificado. A tarefa não escreveu nesse caminho. A causa e a autoria são desconhecidas. |
| Inspeção de sensíveis | Nos 237 caminhos examinados na entrada, zero correspondências nos padrões pesquisados de nomes sensíveis, chaves privadas e formatos de credenciais. A inspeção teve escopo limitado a esses padrões. |
| `java -version`, `docker compose version` e `docker version` | Java 25.0.5.1 LTS, Compose 5.8.1, daemon 29.10.1. A consulta ao daemon exigiu acesso autorizado fora do sandbox. |
| Docker Hub oficial, consulta de tags | Índices verificados: `eclipse-temurin:25.0.5.1_2-jdk-noble` → `sha256:847485bed395e7159821278f62e75615f5ecb3b963d81f39c0cb768af7d96215`, `eclipse-temurin:25.0.5.1_2-jre-noble` → `sha256:04c0a4b8142d7076cdf29a1620086935887ecb45568a24fb881234863a94ef7a`, `postgres:16.16-bookworm` → `sha256:cd0e9518bda5f2ea667ff84d22795d089720c883f288e215d97ce57437e8ef37`. |
| Resolução Maven e validação do destino | As versões registradas na B00.1 vêm de uma sondagem anterior. O projeto B01 ainda não executou `clean verify`, `dependency:tree`, T25, T29, build Docker, Compose ou health check. Nenhum contêiner foi criado pela tarefa. Os cenários de autenticação permanecem para B02/F01. |

## Arquivos da entrega parcial

| Arquivos | Registro |
|---|---|
| `SPEC_DRIVER_DEVELOPER.md`, `SPACK_DRIVER_DEVELOPER.md`, `TEST_AGENTS.md` | Baselines aprovadas, contratos da sessão e reserva de V1 à B02. |
| `docs/ADR/README.md`, ADR-001, 002, 003, 005, 010 e 014 | Índice, estados e vínculo com a ata do solicitante. |
| `docs/API_CONTRACTS.md`, `docs/SEGURANCA.md`, `docs/DECISOES_PENDENTES.md` | Prazos, suspensão e decisões operacionais pendentes. |
| `docs/B00_ENCERRAMENTO.md`, `docs/PLANO_BACKEND.md`, `docs/TEST_PLAN.md`, `docs/RASTREABILIDADE.md` | Evidências de entrada, marcos aceitos e status. |
| `docs/B01_RELATORIO_ENTREGA.md` | Novo registro de pausa e condições de retomada. |

## Ponto de retomada

1. Repetir `git status` e a conferência por arquivo do inventário. Esclarecer com o solicitante a divergência superveniente no legado se persistir. Preservar o arquivo e as edições locais. O aceite histórico da B00 corresponde ao estado medido na entrada.
2. Implementar os testes de fundação e criar `backend/` com Wrapper Windows/Linux, POM, módulos, configuração e segurança restritiva. Criar o `.gitignore`, o modelo de ambiente, a imagem, o Compose e a CI. V1 de identidade fica para B02.
3. Executar as validações Maven, PostgreSQL/Flyway, arquitetura, imagem, UID efetivo, Compose e health. Registrar as limitações das regras de domínio enquanto faltarem tipos reais.
4. Completar README, documentação operacional, planos e relatório com as evidências reais. O aceite de B01 e a entrada em B02 permanecem pendentes.
