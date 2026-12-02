# Rastreabilidade v13
Fonte: ZIP original. Caminhos abaixo relativos a projeto/. Revisão declarada em docs/README.md; não foi validado hash Git. Inspeção estática do schema, rotas, módulos e documentação. 13 tabelas declaradas, sete migrações, 13 suítes. Não confundir QA histórico com execução atual.

| Módulo | Fonte principal | Testes referência |
|---|---|---|
| identidade | app/chatgpt-auth.ts, lib/access.ts | api.mjs |
| clientes/Auvo | lib/auvo.ts, lib/secret-vault.ts, app/api/internal/[...path]/route.ts | auvo.mjs, api.mjs |
| SLA/atendimentos | public/core.js, public/reporting.js | core.cjs, reporting.cjs |
| relatório técnico | public/report360.js, report360-ui.js, report360-forms.js, lib/report-review.ts | report360.cjs, report-cases.cjs, report-view.cjs |
| processos | lib/processes.ts, lib/process-catalog.json, public/processes.js | processes.mjs, process-members-ui.mjs, process-render-ui.mjs |
| recrutamento | lib/recruitment.ts, lib/questionnaires.ts, catálogos JSON, public/recruitment.js | questionnaires.mjs, questionnaires-ui.mjs |
| dashboard/artigos | lib/articles.ts, public/internal.js | data-mode.mjs, api.mjs |
| persistência | db/schema.ts, drizzle/0000–0006 | api.mjs, processes.mjs |

## Identidade e autorização na migração

| Comportamento | Evidência ou decisão | Verificação prevista |
|---|---|---|
| Identidade v13 | `legacy/app/chatgpt-auth.ts` e `legacy/lib/access.ts` usam identidade da hospedagem. `legacy/tests/api.mjs` cobre vínculo, suspensão e autorização da carteira. | T05/T06 distinguem autenticação e permissão no destino. |
| Permissão e escopo v13 | `legacy/lib/access.ts` mantém dez chaves e proteção do proprietário. `legacy/lib/processes.ts` verifica também a permissão de DP. Clientes, fichas e arquivos dependem do escopo da operação. | T06/T07/T08 verificam permissões atuais, isolamento e Resource Ownership, inclusive no mesmo tenant. |
| Sessão própria do destino | O ADR-005 define JWT de 15 minutos, família em PostgreSQL com limite de 168 horas desde o login, rotação por uso único, revogação e CSRF. O modelo distingue sessão e histórico de refresh. | T05/T09/T10/T26 e seus subcenários são planejados para B02/F01 e regressão B11. O baseline legado mede a v13. |

Revisão documental de 02/12/2026, com aceite técnico registrado na [ata da B01](B00_ENCERRAMENTO.md#deliberação-de-entrada-na-b01). [ADR-005](ADR/ADR-005.md) · [Modelo lógico](MODELO_DE_DADOS.md#sessões-e-histórico-de-refresh) · [Subcenários planejados](TEST_PLAN.md#subcenários-do-adr-005)

A conferência documental preservou os 30 IDs originais e relacionou 19 subcenários aos testes-pai. As verificações desta revisão cobrem arquivos, vínculos e consistência da proposta. A execução funcional de autenticação permanece pendente.

## Baseline oficial da B00 (Node 26.14.0)

Na cópia com lockfile congelado e dependências instaladas, passaram 12 das 13 suítes. A suíte original `report-view.cjs` saiu com código 1 antes da primeira asserção. O diagnóstico complementar com carregamento ajustado passou com código 0. O lint registrou 105 erros e 9 avisos. A checagem TypeScript, o build Vinext e T01–T04 passaram. A B00.1 reutilizou essas medições. [Comandos e resultados por suíte](B00_INVENTARIO.md#baseline-reproduzível) · [Integridade atual](B00_ENCERRAMENTO.md#repositório-e-preservação)

## Execução histórica anterior à B00 (Node v22.16.0)
| Suíte | Resultado observado |
|---|---|
| core.cjs | mensagem de aprovação |
| report-cases.cjs | mensagem de aprovação |
| report360.cjs | mensagem de aprovação |
| reporting.cjs | mensagem de aprovação |
| data-mode.mjs | mensagem de aprovação |
| process-members-ui.mjs | mensagem de aprovação |
| process-render-ui.mjs | mensagem de aprovação |
| questionnaires-ui.mjs | mensagem de aprovação |
| report-view.cjs | TypeError window.ZarticRecruitment undefined ao chamar create; investigar harness/script load |
| api.mjs | bloqueado: pacote typescript ausente |
| auvo.mjs | bloqueado: pacote typescript ausente |
| processes.mjs | bloqueado: pacote typescript ausente |
| questionnaires.mjs | bloqueado: pacote typescript ausente |

A inspeção anterior registrou oito mensagens de aprovação, um erro e quatro bloqueios por dependência. Naquela ocasião não houve instalação, build completo, testes de navegador, PostgreSQL, Docker ou Auvo real. O baseline oficial acima registra a execução posterior com dependências.
