# Modelo de dados — desenho lógico PostgreSQL
Proposta, não DDL final. IDs internos UUID; preservar IDs legados em mapa único por organização/tipo. Todos os registros privados incluem organization_id. PK id e UNIQUE(organization_id,id) permitem FK composta; FK de filho deve incluir organização. Instantes timestamptz, datas date, competência date (primeiro dia do mês), revision bigint para escrita otimista, JSONB apenas para payload externo, snapshot versionado e campos flexíveis. Índices iniciam pelo tenant onde aplicável.

| Entidade | Campos essenciais e restrições |
|---|---|
| organizations | id, legacy_owner_id unique, name, owner_user_id |
| users | id, email_normalized unique, password_hash, status |
| memberships | organization_id,user_id, status, revision; unique(org,user) |
| module_permissions | membership_id,module,level; unique(org,membership,module) |
| auth_sessions | user_id,org,family_id,refresh_hash unique,expires_at,revoked_at,replaced_by |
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

Migrações propostas por fase: V1 identidade, V2 clientes, V3 integração/outbox, V4 atendimentos, V5 relatórios, V6 processos, V7 recrutamento; ajustar sequência real antes de aplicar. Flyway validate, schema vazio/upgrade, testes de FK cruzada e concorrência. Decisões de retenção e formato de anexos pendentes; não executar DDL de produção a partir desta tabela.
