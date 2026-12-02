# Contratos REST — proposta v1
Base /api/v1, mesma origem SPA. Cada operação privada exige sessão ativa no PostgreSQL, usuário e membro ativos, permissão efetiva, organização da sessão e vínculo autorizado com o recurso. Aplicar deny-by-default, inclusive nas listagens, exportações, arquivos e jobs. GET sem efeito de negócio. Listas: page=0,size=20 (máx. 100), sort permitido; resposta {items,page,size,total}. Erros application/problem+json {type,title,status,detail,code,correlationId,errors}. 400 validação, 401 sessão, 403 permissão, 404 inexistente/fora do tenant, 409 revisão ou conflito, 413 tamanho, 429 limite, 503 indisponível. 201 criação com Location; 202 job com status consultável; 204 logout. Mutação recebe CSRF e revision quando aplicável. Sem DELETE genérico; suspensão/arquivamento explícito. Retenção/expurgo separado.

| Método e caminho (após /api/v1) | Permissão | Entrada → saída |
|---|---|---|
| GET /auth/csrf | pública, mesma origem | 200 com prova CSRF e indicação do cabeçalho para a SPA |
| POST /auth/login | pública + CSRF | email,password → 200 com perfil e dois cookies de autenticação após criar a família |
| GET /auth/me | JWT e sessão ativa | 200 com identidade, organização e permissões atuais |
| POST /auth/refresh | cookie de refresh + CSRF | 204, sem corpo, com ambos os cookies reemitidos após commit |
| POST /auth/logout | origem e CSRF válidos, inclusive na repetição | access válido ou refresh válido identifica a sessão a revogar. Logout idempotente, 204 e expiração dos dois cookies. |
| GET /admin/members | admin view | filtros → membros paginados |
| POST /admin/members | admin edit | nome,email,permissions → membro |
| PATCH /admin/members/{id} | admin edit | status,permissions,revision → membro |
| GET /admin/audit | admin view | intervalo → eventos |
| POST /admin/sessions/{sessionId}/revoke | admin edit + autorização sobre o alvo na organização + CSRF | revogar a sessão identificada e seus sucessores, auditar e retornar 204 após commit |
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

### Contrato de autenticação e revogação

As cinco rotas de autenticação usam `/api/v1/auth` e `Cache-Control: no-store`, inclusive nas falhas. JWT e refresh são entregues exclusivamente via `Set-Cookie` em HTTPS. Ambos são host-only, HttpOnly, Secure e SameSite=Lax. O access usa `Path=/` e o refresh usa `Path=/api/v1/auth`. O corpo de sucesso ou Problem Details nunca contém credenciais de autenticação. A prova retornada por `GET /auth/csrf` tem finalidade exclusiva de CSRF. Obter prova atual após mudança de sessão e enviá-la no cabeçalho em login, refresh, logout e demais mutações. [ADR-005](ADR/ADR-005.md)

- **Login e consulta.** Login válido inicia o prazo absoluto de 168 horas. O JWT dura até 15 minutos, limitado ao prazo restante. `GET /auth/me` e demais operações privadas consultam sessão e autorizações atuais mesmo com JWT válido.
- **Refresh.** Aceita o refresh válido quando o access já expirou. Cada sucesso consome o predecessor e produz um único sucessor. Manter o limite original e truncar `exp`, o vencimento do refresh e a validade dos cookies ao tempo restante. No instante do limite ou depois dele, responder 401 e exigir novo login. Reuso de token consumido revoga a família e responde 401 após commit. Refresh desconhecido responde 401 sem revogar famílias alheias.
- **Logout idempotente.** Com origem e CSRF válidos, aceitar o refresh válido mesmo se o JWT expirou. Identificar a sessão pela credencial validada e revogá-la sem consumir o refresh para emitir sucessor. Após commit, devolver 204, corpo vazio e dois `Set-Cookie` com `Max-Age=0`, nomes e paths originais, sem Domain, HttpOnly, Secure e SameSite=Lax. Repetir sobre sessão já encerrada ou sem credencial que identifique a sessão retorna o mesmo 204 e a mesma limpeza, sem afetar outras famílias nem duplicar a revogação. Se a prova CSRF venceu, a SPA pode obter outra em `GET /auth/csrf`. CSRF ausente ou inválido recebe 403, sem revogar ou limpar cookies. Se a revogação necessária não puder ser confirmada no banco, responder 503, sem sinalizar logout concluído.
- **Administração.** Depois do commit de uma revogação autorizada, tanto a próxima chamada privada com JWT ainda em prazo quanto o refresh da família recebem 401. A ação administrativa está sujeita à delegação e às proteções do proprietário da v13. O servidor determina o escopo pelo operador autenticado e pela sessão alvo.
- **Erros.** Nas operações que exigem autenticação ativa, credenciais inválidas, expiração, suspensão ou revogação produzem 401 com CSRF e origem válidos. Para logout, vale o contrato idempotente acima. CSRF ausente/inválido ou ação vedada sobre recurso visível produz 403. Recurso inexistente ou fora do escopo visível, inclusive por vínculo na mesma organização, produz 404. Indisponibilidade da fonte de autorização produz 503, sem liberar a operação. Logs e traces redigem os cabeçalhos de credenciais e os valores de tokens.

Exemplo job: POST /api/v1/integrations/auvo/sync-jobs {"resource":"TASKS","period":"2026-11"} → 202 {"id":"uuid","status":"QUEUED"}. Idempotency-Key obrigatório para criação de job/import; mesma chave e corpo retorna resultado anterior, corpo diferente 409. Definir retenção das chaves em ADR. Exemplo revisão 409: {"status":409,"code":"REVISION_CONFLICT","title":"Registro alterado","correlationId":"uuid"}. Exportações privadas e protegidas contra formula injection em CSV.

Mapeamento legado: /api/internal/access → auth/me; admin/users → admin/members; data → customers/records/reports/dashboard/jobs; auvo/configure → credentials; auvo/operations → sync-jobs; reports/review,notes → respectivas rotas; /api/processes/{create,step,upload,run,file,members} → processos; /api/recruitment/{import,candidate,settings,questionnaire-import,assessment-review} → recrutamento. /api/recruitment-service não é publicado. Sem prometer compatibilidade binária com frontend legado: adaptar cliente. Antes de implementar cada módulo, gerar OpenAPI com schemas completos, exemplos sintéticos, enum, limites e testes de contrato. Rotas e DTOs acima ainda não são implementação.
