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

## Execução realizada nesta análise (Node v22.16.0)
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

8 mensagens de aprovação, 1 erro, 4 bloqueios por dependência. Comandos executados individualmente com saída inspecionada; não houve instalação, build completo, testes de navegador, PostgreSQL, Docker ou Auvo real. B00 deve executar pnpm install --frozen-lockfile em ambiente autorizado, conferir exit codes e corrigir/reproduzir report-view sem modificar expectativas para ocultar regressão.
