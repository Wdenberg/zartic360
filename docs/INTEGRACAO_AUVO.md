# Integração Auvo — somente leitura
Fonte: lib/auvo.ts, lib/secret-vault.ts, app/api/internal/[...path]/route.ts, tests/auvo.mjs e QA.md. Contrato observado no código, não confirmação atual da API externa.

## Endpoints observados
Base https://api.auvo.com.br/v2. POST /login {apiKey,apiToken} → result.accessToken, result.expiration; GET /customers, /tickets, /tasks, /tasks/{id numérico}. Bearer token somente para host permitido; negar redirects externos. Probe de configuração GET /customers?page=1&pageSize=1, conferir result.entityList antes de selar credencial. Não devolver segredos. Cache token por org e versão da credencial; margem legado 120s, fallback de expiração 30min a homologar; single-flight; em 401 renovar uma vez e repetir uma vez. Timeout legado 15s.

Paginação: page inicia 1, pageSize legado 10 tickets/100 demais, order=asc. result.entityList; metadados pageInformation ou pagedSearchReturnData, totalPages ou totalItems/pageSize. 204 encerra; página curta sem metadata encerra; página repetida, vazia antes do total ou limite 100 páginas = falha/incompleto, nunca sucesso. Validar parâmetros e limite real antes da produção. Filtro tickets: startDate=primeiro dia T00:00:00, endDate=último T23:59:59, searchTasks=true, searchInteractions/searchModifications/searchCustomFields/searchStatusChanges=false. Tarefas: startDate/endDate YYYY-MM-DD, status=4. Clientes sem recorte temporal; competência identifica job.

| Recurso | Mapeamento |
|---|---|
| customers | id→externalId, name/description→name, cpfCnpj→document, active!=false, manager→contact; não dedup por CNPJ |
| tickets | id, customerId, title/description, creationDate, responsableUserName, status, tasks[].taskID/id |
| tasks | taskID, customerId, orientation, creationDate, taskDate, userToName, finished boolean, taskStatus, taskTypeDescription, ticketId |
| detalhe | validar taskID/customerId contra registro; extrair respostas, report, check-in/out sem inferir encerramento |

## Execução proposta
Job por organização/recurso/competência: QUEUED→RUNNING→SUCCEEDED ou PARTIAL/FAILED; cancelamento administrativo a definir. Bloqueio de execução concorrente no banco; outbox e pedido atômicos. Cada página confirmada faz upsert de dados e checkpoint na mesma transação; revisão humana em tabela separada. Retomar só se contrato de paginação suportar estabilidade; caso contrário reiniciar idempotente e reconciliar. Não apagar registros que sumiram de página. Contagem recebida, válida, gravada, rejeitada e cobertura por recurso. Falha tickets não bloqueia tasks. Indicador usa cobertura e mapeamento. Payload incompatível/quarentena sem PII em logs.

Retry proposto: 401 uma renovação; 429 e 403 somente quando evidência de rate limit, respeitar Retry-After; 403 de autorização é permanente; 400/404 de contrato/credencial não repetir cegamente; timeout/5xx até 3 tentativas totais com backoff exponencial e jitter, orçamento total configurado. DLQ para falha permanente; replay autorizado com mesmo eventId. Ack após commit, confirm no publisher, dedup consumidor. Circuit breaker por escopo evitando que tenant afete outro.

Testes WireMock: login inválido, token ausente, concorrência de refresh, 401 persistente, 403/429, timeout, 5xx, fevereiro bissexto, 204, página repetida, ID ausente, metadata inconsistente, detalhe cliente divergente, replay, falha parcial, preservação revisão, credenciais isoladas. QA legado relata 205 clientes importados em revisão anterior, não verificado aqui. Homologação real apenas com autorização, credenciais não exportadas, volume pequeno e relatório de mapeamento.
