# Contratos REST — proposta v1
Base /api/v1, mesma origem SPA. Todos os endpoints privados exigem sessão e permissão efetiva; tenant extraído no servidor. GET sem efeito de negócio. Listas: page=0,size=20 (máx. 100), sort permitido; resposta {items,page,size,total}. Erros application/problem+json {type,title,status,detail,code,correlationId,errors}. 400 validação, 401 sessão, 403 permissão, 404 inexistente/fora do tenant, 409 revisão ou conflito, 413 tamanho, 429 limite, 503 indisponível. 201 criação com Location; 202 job com status consultável; 204 logout. Mutação recebe CSRF e revision quando aplicável. Sem DELETE genérico; suspensão/arquivamento explícito. Retenção/expurgo separado.

| Método e caminho (após /api/v1) | Permissão | Entrada → saída |
|---|---|---|
| GET /auth/csrf | pública | → token CSRF |
| POST /auth/login | pública + CSRF | email,password → sessão cookies + perfil |
| GET /auth/me | sessão | → identidade,org,permissions |
| POST /auth/refresh | refresh + CSRF | → cookies rotacionados |
| POST /auth/logout | sessão/refresh + CSRF | → 204 |
| GET /admin/members | admin view | filtros → membros paginados |
| POST /admin/members | admin edit | nome,email,permissions → membro |
| PATCH /admin/members/{id} | admin edit | status,permissions,revision → membro |
| GET /admin/audit | admin view | intervalo → eventos |
| GET /customers | customers ou reports view | busca,active → página |
| POST /customers | customers edit | name,document,address,contact → cliente |
| PATCH /customers/{id} | customers edit | campos editáveis,revision → cliente |
| POST /customers/import | customers edit | source,customers[] ≤1000 → contagens |
| GET /integrations/auvo | integrations view | → status, testedAt, sem segredos |
| PUT /integrations/auvo/credentials | integrations edit | apiKey,apiToken → configured,testedAt |
| POST /integrations/auvo/customers/preview | integrations edit + customers edit | → prévia paginada/temporária |
| POST /integrations/auvo/sync-jobs | integrations edit (customers edit para clientes) | resource,period → jobId |
| GET /integrations/auvo/sync-jobs/{id} | integrations view | → status,counts,errorCode |
| GET /records | records ou reports view | customerId,kind,period → página |
| GET /records/{id} | records ou reports view | → ficha autorizada |
| POST /records/{id}/technical-detail | records ou reports edit | → ficha consultada/atualizada |
| PUT /reports/records/{id}/review | reports edit | review,revision → revisão |
| GET /reports/monthly | reports view | customerId,period → indicadores,cobertura,amostra |
| PUT /reports/notes | reports edit | customerId,startDate,endDate,notes,revision → notas |
| GET /reports/monthly/export | reports view | customerId,period,format=csv → arquivo |
| GET /processes/templates | processes view + DP quando aplicável | → modelos |
| GET /processes/members | processes view | → diretório mínimo |
| GET /processes | processes view | filtros → página filtrada DP |
| POST /processes | processes edit | templateId,title,reference → run |
| GET /processes/{id} | processes view + DP | → etapas,history,files |
| PATCH /processes/{id}/steps/{stepId} | processes edit + DP | status,assignee,due,notes,reason,hours,revision → run |
| POST /processes/{id}/steps/{stepId}/files | processes edit + DP | multipart file ≤10MiB → fileId |
| GET /processes/files/{id} | processes view + DP | → download privado |
| GET /recruitment/selections | recruitment view | → página |
| POST /recruitment/import | recruitment edit | selection,candidates,source → added,existing |
| GET /recruitment/candidates | recruitment view | selectionId,filters → página |
| PATCH /recruitment/candidates/{id} | recruitment edit | status,notes,distance,evidence,revision → candidato |
| GET /recruitment/questionnaires | recruitment view | → catálogo versionado |
| POST /recruitment/assessments/import | recruitment edit | responses[] ≤20 → added,existing,ids |
| GET /recruitment/assessments | recruitment view | → página |
| PATCH /recruitment/assessments/{id} | recruitment edit | reviewStatus,notes,revision → assessment |
| PUT /recruitment/settings | recruitment edit | Olinda,Paiva,revision → settings |
| GET /articles | articles view | busca → catálogo |
| GET /dashboard | home view | filtros → agregados autorizados |

Exemplo job: POST /api/v1/integrations/auvo/sync-jobs {"resource":"TASKS","period":"2026-11"} → 202 {"id":"uuid","status":"QUEUED"}. Idempotency-Key obrigatório para criação de job/import; mesma chave e corpo retorna resultado anterior, corpo diferente 409. Definir retenção das chaves em ADR. Exemplo revisão 409: {"status":409,"code":"REVISION_CONFLICT","title":"Registro alterado","correlationId":"uuid"}. Login não retorna tokens no JSON. Respostas de sessão no-store; exportações privadas e protegidas contra formula injection em CSV.

Mapeamento legado: /api/internal/access → auth/me; admin/users → admin/members; data → customers/records/reports/dashboard/jobs; auvo/configure → credentials; auvo/operations → sync-jobs; reports/review,notes → respectivas rotas; /api/processes/{create,step,upload,run,file,members} → processos; /api/recruitment/{import,candidate,settings,questionnaire-import,assessment-review} → recrutamento. /api/recruitment-service não é publicado. Sem prometer compatibilidade binária com frontend legado: adaptar cliente. Antes de implementar cada módulo, gerar OpenAPI com schemas completos, exemplos sintéticos, enum, limites e testes de contrato. Rotas e DTOs acima ainda não são implementação.
