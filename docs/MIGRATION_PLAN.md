# Migração v13 → backend independente
ZIP contém código, schema e catálogos, não exportação operacional D1/R2. Sem dados reais não se afirma migração realizada. Autorizar janela e acesso; export consistente D1 e inventário R2, hashes, versões e contagens por tenant; proteger arquivos e chave de decriptação. Ensaio com dados sintéticos antes de real. Preservar timezone e IDs; mapear subject para novo usuário verificado, não importar senha inexistente. Bruno valida propriedade. Segredos preferencialmente reconectar por administrador, não copiar chave global sem aprovação.

| Origem D1 | Destino |
|---|---|
| system_workspaces | organizations |
| system_members | users/memberships/module_permissions |
| system_access_audit | audit_events |
| customers | customers + legacy_id_map |
| integration_records | service_records + links |
| import_history | import_history |
| connection_secrets | reconexão/credenciais migradas autorizadas |
| sync_state | sync_jobs/status legado |
| record_reviews | record_reviews/review_items/action_plans |
| report_notes | report_notes |
| process_runs | templates/runs/steps/history |
| process_files + R2 | process_files + objeto privado |
| recruitment_items | selections/candidates/sources/reviews/settings/assessments conforme kind |

ETL versionado: staging protegido, validação tipos/IDs/JSON/datas, mapa determinístico, import transacional por lote idempotente, rejeições em quarentena, sem truncamento silencioso. Não fundir clientes CNPJ igual, não inventar vínculos ausentes, preservar revisão e status desconhecido. Comparar contagem por organização/tabela/kind, chaves órfãs, hashes anexos, permissões, relatórios/amostras SLA, decisões humanas e histórico. Reconciliação assinada por responsável. Cutover: congelar escritas legado, export final/delta, aplicar, validar, mudar rota, smoke, observar; manter legado read-only. Rollback: parar novas escritas, avaliar delta reversível e restaurar rota apenas com decisão autorizada; sem perder novas alterações. Retenção do backup e descarte conforme política aprovada.
