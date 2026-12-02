# Modelo de dados — desenho lógico PostgreSQL
Proposta, não DDL final. IDs internos UUID; preservar IDs legados em mapa único por organização/tipo. Registros privados carregam o identificador da organização. A convenção geral é `organization_id`. Nas duas tabelas de autenticação o campo se chama `org_id` e referencia a mesma organização. PK id e UNIQUE(organization_id,id) permitem FK composta; FK de filho deve incluir organização. Instantes timestamptz, datas date, competência date (primeiro dia do mês), revision bigint para escrita otimista, JSONB apenas para payload externo, snapshot versionado e campos flexíveis. Índices iniciam pelo tenant onde aplicável.

| Entidade | Campos essenciais e restrições |
|---|---|
| organizations | id, legacy_owner_id unique, name, owner_user_id |
| users | id, email_normalized unique, password_hash, status |
| memberships | organization_id,user_id, status, revision; unique(org,user) |
| module_permissions | membership_id,module,level; unique(org,membership,module) |
| auth_sessions | Uma sessão e uma família por login. Campos, tipos e chaves no [modelo de autenticação](#sessões-e-histórico-de-refresh). |
| auth_refresh_tokens | Uma geração por emissão, com vínculo obrigatório à sessão e à organização. [Campos e integridade da rotação](#sessões-e-histórico-de-refresh). |
| audit_events | actor_id, action,target_type,target_id, correlation_id, timestamp, detalhes sanitizados |
| customers | source,source_id,legacy_id,name,document,active,address,city,contact,email,phone; unique(org,source,source_id) para importados |
| service_records | kind TASK/TICKET,provider,external_id,customer_id nullable, opened_at,scheduled_at,closed_at nullable,priority nullable,source_status,needs_mapping,payload JSONB; unique(org,provider,kind,external_id) |
| service_record_links | ticket_id,task_id; unique(org,ticket,task) |
| record_reviews | record_id,reviewer_id, verified times,type,priority,revision; unique(org,record_id) |
| review_items | review_id,kind,position,payload versionado; itens de ocorrência/checklist/material/evidência |
| action_plans | review_id, description,reason,owner,due_at,status,priority |
| report_notes | customer_id,start_date,end_date,scope,summary,conclusion,reviewer_id,revision; unique(org,customer,start,end) |
| integration_credentials | provider,ciphertext,nonce,key_version,updated_at; unique(org,provider) |
| sync_jobs | provider,resource,period,status,checkpoint,counts,error_code,started_at,finished_at |
| import_history | resource,job_id,count,created_at |
| process_templates | code,version,sector,snapshot; unique(org,code,version) |
| process_runs | template_id,title,reference,sector,revision,created_at,updated_at |
| process_steps | run_id,template_step_id,status,assignee_id,due_at,original_due_at,notes,hours,blocked_ms,started_at,completed_at |
| process_files | run_id,step_id,object_key,size,mime,sha256,actor_id,state; FK step pertence ao run |
| process_history | run_id,step_id,actor_id,before,after,reason,at |
| selections | legacy_id,title,since,notes,revision |
| candidates | selection_id,external_id,name,email,location,summary,criteria,review_status,revision; unique(org,selection,external_id) |
| candidate_sources | candidate_id,url,received_at,document_reference |
| candidate_distances | candidate_id,base,distance_km nullable,evidence,verified_at; unique(org,candidate,base) |
| candidate_reviews | candidate_id,actor_id,status,notes,at |
| questionnaire_templates | code,version,snapshot |
| assessments | template_id,response_hash,response,analysis,review_status,revision; unique(org,response_hash) |
| recruitment_settings | base addresses,radius,revision |
| outbox_events | event_id unique, type,payload,created_at,published_at,attempts |
| processed_events | consumer,event_id,processed_at; unique(org,consumer,event_id) |
| legacy_id_map | source_table,legacy_key,target_id; unique(org,source_table,legacy_key) |

Artigos são catálogo versionado somente leitura inicialmente. Índices: records(org,customer,opened_at), records(org,kind,scheduled_at), jobs(org,resource,period,status), steps(org,assignee,due_at), audit(org,at), outbox por pendência. CHECK intervalo válido, horas não negativas, enums e tamanhos. Não usar UNIQUE CNPJ. Sem cascade destrutivo em auditoria ou documentos. Cliente ausente não autoriza vínculo inventado; quarentena e reconciliação.

## Sessões e histórico de refresh

Modelo lógico para a futura migration da B02. Cada login cria uma sessão com `id` (o `sid` do JWT) e um `family_id` único e estável. A sessão contém **1:N** registros de refresh. A família de uma geração é determinada pela sessão à qual ela pertence. Os instantes são registrados em UTC. [ADR-005](ADR/ADR-005.md)

### auth_sessions

| Campo | Tipo | Integridade e finalidade |
|---|---|---|
| `id` | UUID | PK da sessão. |
| `user_id` | UUID | Obrigatório, FK para `users.id`. |
| `org_id` | UUID | Obrigatório, FK para `organizations.id`. O par `(org_id, user_id)` referencia `memberships(organization_id, user_id)`. |
| `family_id` | UUID | Obrigatório e único, criado no login e preservado em cada rotação. |
| `authenticated_at` | TIMESTAMPTZ | Obrigatório e imutável, instante do login. |
| `absolute_expires_at` | TIMESTAMPTZ | Obrigatório e imutável, fim exclusivo da sessão. |
| `revoked_at` | TIMESTAMPTZ | Nulo até a revogação. |
| `revoked_by` | UUID | FK opcional para `users.id`. Identifica o ator humano quando aplicável. Revogações automáticas podem ter ator nulo. |
| `revocation_reason` | VARCHAR | Motivo registrado junto com o instante da revogação. |
| `created_at`, `updated_at` | TIMESTAMPTZ | Obrigatórios, identificam a criação e a última alteração da linha. |
| `version` | BIGINT | **Proposta opcional para B02**, caso se adote controle otimista. Nesse caso, comparar e incrementar a versão na escrita. |

Especificar na migration a chave candidata `UNIQUE (org_id, id)` e a restrição `CHECK (absolute_expires_at = authenticated_at + INTERVAL '168 hours')`. O backend define os dois instantes ao criar a linha e impede a alteração de **qualquer um deles** depois do login, inclusive se uma escrita tentar deslocar ambos preservando a igualdade. A sessão só autoriza enquanto estiver dentro do prazo, sem revogação e com usuário e vínculo ativos.

### auth_refresh_tokens

| Campo | Tipo | Integridade e finalidade |
|---|---|---|
| `id` | UUID | PK da geração. |
| `session_id` | UUID | Obrigatório, vinculado à sessão pela FK composta abaixo. |
| `org_id` | UUID | Obrigatório, FK para `organizations.id` e parte da FK da sessão. |
| `token_hash` | CHAR(64) | Obrigatório e globalmente único. Digest do segredo em 64 caracteres hexadecimais. O valor bruto nunca é persistido. |
| `issued_at`, `expires_at` | TIMESTAMPTZ | Obrigatórios. A linha exige `issued_at < expires_at`. |
| `consumed_at` | TIMESTAMPTZ | Nulo até o consumo definitivo da geração. |
| `replaced_by` | UUID | FK opcional para o **id do registro sucessor**, preenchida junto com `consumed_at` na rotação. |
| `revoked_at` | TIMESTAMPTZ | Instante de eventual revogação individual. A revogação da sessão invalida todos os tokens da família mesmo com este campo nulo. |
| `revoked_by` | UUID | FK opcional para `users.id`. Pode ser nulo em revogações automáticas. |

**Chaves e índices a formalizar na B02**

- A FK `(org_id, session_id) → auth_sessions(org_id, id)` exige que cada emissão pertença a uma sessão da mesma organização.
- A chave candidata `UNIQUE (org_id, session_id, id)` sustenta a FK autorreferente `(org_id, session_id, replaced_by) → auth_refresh_tokens(org_id, session_id, id)`. Exigir sucessor diferente do predecessor, `UNIQUE (replaced_by)` quando preenchido e preenchimento conjunto de `consumed_at` e `replaced_by`. Cada rotação cria uma geração nova.
- Índice parcial único em `(org_id, session_id)` para linhas com `consumed_at IS NULL AND revoked_at IS NULL`. A autorreferência pode ser `DEFERRABLE INITIALLY DEFERRED`: na mesma transação, consumir o predecessor apontando para o UUID reservado e inserir o sucessor antes do commit. Assim a unicidade da geração corrente vale durante a troca.
- Índices em `auth_sessions(org_id, user_id)`, `auth_sessions(absolute_expires_at)` e `auth_refresh_tokens(org_id, session_id, issued_at)` apoiam revogação, expiração e reconstrução do histórico. Conservar os hashes consumidos ao menos até a expiração absoluta.

**Integridade entre tabelas.** No login e em toda rotação, a aplicação valida `authenticated_at ≤ issued_at < expires_at ≤ absolute_expires_at` na transação que grava o refresh, usando os instantes da sessão correspondente. Na rotação, serializar com a revogação da família e reler seu estado e prazo antes de emitir. Um `CHECK` convencional verifica somente a linha da própria tabela. A imutabilidade dos instantes do login preserva o limite das gerações já emitidas. [Constraints do PostgreSQL 16](https://www.postgresql.org/docs/16/ddl-constraints.html)

**Resultado da transação.** Uma emissão bem-sucedida entrega cookies após commit. No reuso de um token consumido, gravar revogação e auditoria e concluir a transação normalmente com o resultado de reuso. A camada HTTP converte esse resultado em 401 **após o commit**. Uma falha de persistência segue o caminho de indisponibilidade. Um hash desconhecido não identifica família para revogar.

Migrações propostas por fase: V1 identidade, V2 clientes, V3 integração/outbox, V4 atendimentos, V5 relatórios, V6 processos, V7 recrutamento; ajustar sequência real antes de aplicar. Flyway validate, schema vazio/upgrade, testes de FK cruzada e concorrência. Decisões de retenção e formato de anexos pendentes; não executar DDL de produção a partir desta tabela.
