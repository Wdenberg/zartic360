# Regras de negócio
Legenda: L = observada no legado; P = proposta para destino; D = documentada, fluxo não necessariamente implementado na API atual.

| ID | Regra | Fonte |
|---|---|---|
| RN01 L | Organização isola cada consulta e mutação | lib/access.ts, db/schema.ts |
| RN02 L | Permissões none/view/edit; home e articles somente leitura | lib/access.ts |
| RN03 L | DP e RH exige processes e peopleProcesses inclusive anexos | lib/processes.ts |
| RN04 D | Bruno é proprietário protegido; delegados não assumem propriedade | AGENTS.md |
| RN05 L | Cliente importado tem ID de origem e nome; CNPJ igual não une unidades | lib/auvo.ts |
| RN06 L | Lote clientes 1–1000, sem IDs repetidos; manual recebe UUID | internal/route.ts |
| RN07 L | Chamados e tarefas são tipos distintos; detalhe de OS consulta tasks/{id} | lib/auvo.ts |
| RN08 L | Competência válida YYYY-MM; tarefas status 4; tickets com searchTasks=true | lib/auvo.ts |
| RN09 L | Falha de um recurso não invalida outro; sucesso vazio difere de falha | QA.md, internal/route.ts |
| RN10 L | Reimportação preserva revisão humana; não inferir horários ausentes | lib/auvo.ts, report-review.ts |
| RN11 D | SLA normal 48h corridas; emergencial 4h úteis; seg-sex 08–18, sáb 09–17, dom/feriado 10–16 | TEST_AGENTS.md, tests/core.cjs |
| RN12 D | Check-in/out não encerra OS; fechamento por Supervisão é evolução, não integração de escrita | TEST_AGENTS.md |
| RN13 L | Indicador sem cobertura/mapeamento confirmado é desconhecido, não zero; denominador explícito | tests/reporting.cjs, report360.cjs |
| RN14 L | Revisão exige conferente; horários em ordem, confirmados não futuros; ação exige responsável/prazo | lib/report-review.ts |
| RN15 L | Revisão: até 20 ocorrências/checklist/materiais/evidências por lista; links HTTPS | lib/report-review.ts |
| RN16 L | Notas vinculadas ao cliente e intervalo válido início≤fim | lib/report-review.ts |
| RN17 L | Processo nasce de modelo, etapas não iniciadas, responsáveis em aberto | lib/processes.ts, process-catalog.json |
| RN18 L | Estados: Não iniciada, Em andamento, Bloqueada, Em validação, Concluída | lib/processes.ts |
| RN19 L | Concluir exige documento; bloquear, alterar prazo existente ou reabrir exige motivo | lib/processes.ts |
| RN20 L | Responsável ativo ou proprietário, ou vazio; horas 0–100000; revisão concorrente 409 | lib/processes.ts |
| RN21 L | Arquivo 1–10 MiB, PDF/imagem com assinatura validada, download privado | lib/processes.ts |
| RN22 L | Importação recrutamento até 250 candidatos e limite legado 4 MB; reimportação não sobrescreve decisão | lib/recruitment.ts |
| RN23 L | Questionários até 20 por lote, validar todos antes de gravar; dedup por hash de resposta | lib/questionnaires.ts, recruitment.ts |
| RN24 L | Revisão de questionário A revisar/Revisado; revisado exige notas | lib/recruitment.ts |
| RN25 L | Distância Olinda/Paiva independente, exige fonte/rota/data; desconhecida não é zero | recruitment-workflow.md |
| RN26 D | Triagem documental: grupos ≤10 km, pendente, >10 km; permanência até40, operações45, superior15; decisão humana | recruitment-workflow.md |
| RN27 L | Contratado/Não avançar exige justificativa; revisão concorrente | lib/recruitment.ts |
| RN28 L | Artigos somente leitura; dashboard respeita permissões | lib/access.ts, internal/route.ts |
| RN29 P | Identidade real, refresh rotativo, revogação imediata, CSRF; sem confiar em cabeçalho legado | ADR identidade |
| RN30 P | Sem escrita externa Auvo, exceto login; serviço de recrutamento legado desativado até autenticação própria | ADR identidade |

Critérios de recrutamento não usam idade, foto, gênero, raça, estado civil ou saúde. Pontuação é apoio documental, não decisão automática; submeter a revisão de equidade e LGPD antes de habilitar classificação. Dados incompletos permanecem pendentes. Catálogos originais em docs/legacy; preservar versões e conteúdo, não inventar modelos ou respostas. Feriados locais e regras exatas de SLA devem ser homologados com fixtures e proprietário.
