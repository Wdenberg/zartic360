# B00 — Inventário e decisões do backend

**02/12/2026 · Bloqueada para aceite · Sem dependências anteriores.** A v13 está disponível. As 13 suítes originais foram executadas com dependências instaladas. Doze passaram e uma falhou. O build do legado passou. As decisões D01, D02 e a parte de D10 prevista para B00 aguardam aceite. [Plano backend](PLANO_BACKEND.md) · [Decisões pendentes](DECISOES_PENDENTES.md)

**Leitura histórica.** As contagens, o estado do Git, as imagens PostgreSQL 18/Redis 8 e as pendências abaixo descrevem a primeira execução da B00. A B00.1 consolidou PostgreSQL 16/Redis 7, D02, as metas provisórias de D10 e a distribuição proposta de T29. O estado atual da árvore e os critérios ainda abertos estão no [encerramento B00.1](B00_ENCERRAMENTO.md).

## Origem e estrutura

| Local | Evidência desta execução |
|---|---|
| Raiz `zartic360/` | Diretório de destino da migração. `git status --short --branch` e `git rev-parse --show-toplevel` falharam por ausência de repositório Git. A revisão `8533c01ed6bef9b3ad743a3ece6af53ce75e7433` vem do guia v13. A cópia permite conferir conteúdo, mas falta o histórico para autenticar o commit. |
| `legacy/` | Fonte executável. 193 arquivos, com React/Next, Vinext/Vite, Worker, quatro handlers em `app/api/`, módulos em `lib/`, scripts de interface em `public/`, schema Drizzle, sete migrações SQL e 13 suítes Node. Os bindings declarados são D1 e R2. |
| `docs/` e `docs/legacy/` | Especificações do destino, 16 ADRs propostos e acervo documental v13. Os três catálogos preservados de processos, questionários e bancos financeiros coincidem por SHA-256 com `legacy/lib/`. |
| `backend/` | Zero arquivos na inspeção. Os módulos, migrations e imagem Java pertencem a etapas futuras do plano. |
| `frontend/` | A primeira listagem encontrou 190 arquivos. A segunda encontrou zero. A B00 apenas leu essa pasta. A origem usada para todas as verificações foi `legacy/`. |

A cópia de trabalho da v13 foi feita em diretório temporário exclusivo antes da instalação. Após o build, os 193 arquivos de origem da cópia ainda coincidiam byte a byte com `legacy/`. SHA-256 da árvore de origem: `b5c533704dda458c019a3b5c07b5fb36be57f890038f17f3c688a3f37e3908bb`. Para recalcular, ordenar os caminhos relativos com separador `/` por ordem ordinal, concatenar em UTF-8 uma linha `<sha256 minúsculo>  <caminho>\n` por arquivo e calcular SHA-256. SHA-256 de `pnpm-lock.yaml`: `095ba6f301ba3997da2c251dfc4b805c220624bdf0921d905eaceee0d1fb29c9`.

## Matriz de paridade funcional

Os caminhos abaixo partem de `legacy/`. A coluna de destino referencia contratos propostos. As suítes exercitam a v13 com fixtures. A paridade de uma futura implementação Java ainda terá de ser medida contra esses comportamentos. [Regras RN01–RN30](REGRAS_DE_NEGOCIO.md) · [Contratos REST](API_CONTRACTS.md) · [Rastreabilidade anterior](RASTREABILIDADE.md)

| Aba e regras | Entrada e comportamento observado | Destino proposto e evidência v13 |
|---|---|---|
| Visão geral · RN01/02/13/28 | `GET /api/internal/data` e `public/internal.js`. O perfil com acesso apenas ao resumo recebe agregados da carteira, sem listas de clientes, fichas ou notas. Ausência de cobertura afeta o indicador. | `GET /api/v1/dashboard`. `api.mjs` confere permissões, `data-mode.mjs` confere seleção de modo e falha de carga. B10. |
| Recrutamento · RN22–27/30 | `/api/recruitment` e ações `import`, `candidate`, `settings`, `questionnaire-import`, `assessment-review` em `lib/recruitment.ts` e `lib/questionnaires.ts`. O lote de até 20 questionários é validado antes da gravação. Hash da resposta, revisão do candidato e justificativa preservam decisões humanas. `/api/recruitment-service` depende da borda privada original. | `/api/v1/recruitment/*`. `questionnaires.mjs` e `questionnaires-ui.mjs` cobrem lote e interface. Critérios documentais de triagem e distâncias exigem homologação. Serviço legado excluído do contrato público. B09. |
| Processos e prazos · RN03/17–21 | `/api/processes`, `members`, `create`, `run/{id}`, `step`, `upload` e `file/{id}`. `lib/processes.ts` exige arquivo para concluir, motivo para bloquear/reabrir/alterar prazo existente, revisão para editar e dupla permissão em DP, inclusive no download. | `/api/v1/processes/*`. `processes.mjs`, `process-members-ui.mjs` e `process-render-ui.mjs` cobrem persistência, anexo, conflito, responsáveis e renderização. B08. |
| Clientes · RN05/06 | `POST /api/internal/customers` e `auvo/customers-preview`. A rota valida lote de 1–1000, recusa IDs repetidos e importa pela chave da origem. Unidades podem compartilhar CNPJ. `public/reporting.js` lê o CSV. | `/api/v1/customers`, `/customers/import` e prévia de integração. `api.mjs`, `reporting.cjs`, `auvo.mjs`. B03/B04. |
| Atendimentos · RN07–10/12 | `GET /api/internal/data`, `POST /api/internal/auvo/technical-detail`, `lib/auvo.ts`. Tarefas e chamados são distintos. Detalhe de tarefa exige correspondência de cliente/OS. Check-out e `finished` não comprovam encerramento de chamado. | `/api/v1/records/*`. `auvo.mjs`, `api.mjs`, `report-cases.cjs`. A interpretação dos campos de origem continua em D05. B06. |
| Relatórios mensais · RN10–16 | `/api/internal/reports/review`, `reports/notes`, `lib/report-review.ts`, `public/core.js`, `reporting.js` e família `report360*`. Competência e intervalo, OS únicas e visitas, amostra de SLA verificável, fichas humanas separadas da importação, CSV e impressão. | `/api/v1/reports/*`. `core.cjs`, `reporting.cjs`, `report360.cjs` e `report-cases.cjs` passaram. `report-view.cjs` falhou na inicialização. D07 cobre calendário contratual. B07. |
| Artigos 360 · RN02/28 | `GET /api/internal/articles` usa o catálogo de `lib/articles.ts` e exige permissão de leitura. | `GET /api/v1/articles`. `api.mjs` confere acesso permitido e 403 para perfil sem acesso. B10. |
| Integrações · RN07–10/30 | `/api/internal/auvo/{configure,customers-preview,operations,technical-detail}`, `lib/auvo.ts`, `lib/secret-vault.ts`. Login e consultas de leitura. A credencial usa AES-GCM vinculada ao proprietário. Falha de tickets e sucesso vazio de tasks produzem coberturas distintas. | `/api/v1/integrations/auvo/*`. `api.mjs` e `auvo.mjs` usam HTTP simulado. O destino propõe jobs persistidos e outbox. B04/B05. |
| Administração e identidade · RN01/02/04/29 | `/api/internal/access`, `admin/users`, `app/chatgpt-auth.ts`, `lib/access.ts`. Identidade fornecida pela hospedagem, dez chaves de permissão para nove abas e DP, suspensão, revisão e auditoria. | `/api/v1/auth/*` e `/api/v1/admin/*`. `api.mjs` cobre vínculo de identidade, isolamento e proprietário sintético protegido. A titularidade externa de Bruno e o provisionamento do destino dependem dos responsáveis. B02. |

**Persistência e transações.** As 13 tabelas encontradas em `db/schema.ts` são `system_workspaces`, `system_members`, `system_access_audit`, `customers`, `integration_records`, `import_history`, `connection_secrets`, `sync_state`, `record_reviews`, `report_notes`, `process_runs`, `process_files` e `recruitment_items`. As migrações `drizzle/0000` a `0006` alimentam os testes SQLite. Na rota interna, o lote de clientes inclui o histórico na mesma chamada D1 batch. A sincronização de operações grava lotes de até 100 antes do estado final, portanto pode deixar gravações parciais. Em Processos, o código tenta compensar falha de metadados removendo o objeto recém-gravado. PostgreSQL, FK com organização, checkpoint transacional e reconciliação de objetos são propostas do destino. [Modelo](MODELO_DE_DADOS.md) · [Migração](MIGRATION_PLAN.md)

## Baseline reproduzível

Windows 11 amd64, Node 26.14.0 (manifesto exige ≥22.13.0), npm 11.21.3, pnpm 11.25.0 conforme `packageManager`, TypeScript 5.9.3. A instalação congelada verificou 842 entradas de política e instalou 639 pacotes. Entre as versões instaladas estão React 19.2.6, Next 16.3.4, Vinext 1.0.0-beta.5, Vite 8.0.13 e Drizzle ORM 0.45.2. O acesso inicial ao registro foi bloqueado e uma tentativa sofreu `ECONNRESET`. A repetição autorizada terminou com saída 0, com o mesmo lockfile.

Para repetir em PowerShell, a partir da raiz, com pnpm 11.25.0 disponível:

```powershell
$ensaio = Join-Path ([IO.Path]::GetTempPath()) ('zartic-b00-' + [guid]::NewGuid())
Copy-Item -LiteralPath legacy -Destination $ensaio -Recurse -Force -ErrorAction Stop
Push-Location -LiteralPath $ensaio
try {
    $env:TZ = 'America/Recife'
    pnpm install --frozen-lockfile
    if ($LASTEXITCODE) { throw 'Instalação incompleta' }
    Get-ChildItem -File tests | Sort-Object Name | ForEach-Object {
        node $_.FullName
        Write-Output ("{0} exit={1}" -f $_.Name, $LASTEXITCODE)
    }
    node node_modules/typescript/bin/tsc --noEmit
    Write-Output "tsc exit=$LASTEXITCODE"
    npm.cmd run lint
    Write-Output "lint exit=$LASTEXITCODE"
    npm.cmd run build
    Write-Output "build exit=$LASTEXITCODE"
} finally {
    Pop-Location
}
```

| Comando executado na cópia | Saída | Resultado |
|---|---:|---|
| `npm.cmd exec --registry=https://registry.npmjs.org --fetch-retries=3 --fetch-retry-mintimeout=1500 --yes --package=pnpm@11.25.0 -- pnpm install --frozen-lockfile` | 0 | Cache npm temporário. Lockfile conferido após instalação. |
| `node tests/<suíte>`, execução individual | 0 cada | `api.mjs`, `auvo.mjs`, `core.cjs`, `data-mode.mjs`, `processes.mjs`, `process-members-ui.mjs`, `process-render-ui.mjs`, `questionnaires.mjs`, `questionnaires-ui.mjs`, `report360.cjs`, `report-cases.cjs`, `reporting.cjs`. |
| `node tests/report-view.cjs` | 1 | `TypeError: Cannot read properties of undefined (reading 'create')` em `public/internal.js:148`, antes das asserções. |
| `node node_modules/typescript/bin/tsc --noEmit` | 0 | Checagem de tipos do legado passou. |
| `npm.cmd run lint` | 1 | 105 erros e 9 avisos. Dos erros, 90 são `no-explicit-any` e 15 são `no-require-imports`. |
| `npm.cmd run build` | 0 | Build portátil Vinext concluído, com a página e os quatro handlers. Aviso de depreciação Node DEP0205. |
| `node -`, casos focados abaixo | 0 | T01, T02, T03 e T04 passaram no código da v13. |

**Diagnóstico de `report-view.cjs`.** A lista de scripts na linha 5 do teste omite os módulos de recrutamento e processos carregados por `app/page.tsx`. A primeira chamada a `window.ZarticRecruitment.create` interrompe o teste. Em VM separada, carregar os scripts na ordem da página revelou outra lacuna do ambiente simulado, `window.addEventListener is not a function`. Repetindo com essa ordem e fornecendo `window.addEventListener` e `setInterval` sem efeito à VM, as asserções originais de HTML e CSV terminaram com saída 0. A medição oficial continua **12/13**. O resultado histórico de 8 aprovações, 1 falha e 4 bloqueios fica preservado em [Rastreabilidade](RASTREABILIDADE.md).

**T01–T04.** Na raiz da cópia, executar o trecho JavaScript com `node -` pela entrada padrão. O caso normal usa exatamente sexta às 16h. O calendário usa datas fixas de domingo e feriado. O caso sem prazo verifica tanto a contagem da amostra quanto o percentual.

```js
const assert = require('node:assert/strict');
const fs = require('node:fs');
const vm = require('node:vm');
const box = {};
for (const script of ['core', 'reporting']) {
  vm.runInNewContext(fs.readFileSync('public/' + script + '.js', 'utf8'), box);
}
const C = box.ZarticCore;
const iso = s => new Date(s).toISOString();
assert.equal(C.firstDeadline('2026-10-30T16:00:00-03:00', false), iso('2026-11-01T16:00:00-03:00'));
assert.equal(C.firstDeadline('2026-10-30T17:00:00-03:00', true), iso('2026-10-31T12:00:00-03:00'));
for (const day of ['2026-11-01', '2026-11-02']) {
  assert.equal(C.businessDeadline(day + 'T07:00:00-03:00', 6), iso(day + 'T16:00:00-03:00'));
}
assert.equal(C.businessDeadline('2026-11-01T15:00:00-03:00', 4), iso('2026-11-02T13:00:00-03:00'));
const record = { kind: 'ticket', customerId: 'c1', openedAt: '2026-10-20T10:00:00-03:00' };
const s = box.ZarticReporting.summary([record], 'c1', '2026-10', Date.parse('2026-11-01T03:00:00Z'));
assert.equal(s.missing, 1);
assert.equal(s.slaDenominator, 0);
assert.equal(s.slaPercent, null);
console.log('T01-T04 OK');
```

**T29.** O build da referência foi executado. Ciclos entre módulos Java, independência do domínio e execução da imagem de aplicação como usuário não-root aguardam a fundação e a imagem do destino. Também ficaram fora desta execução testes E2E de navegador, serviços reais PostgreSQL/Redis/RabbitMQ, migração operacional e acesso Auvo. Os testes de API usaram SQLite local, fixtures e adaptadores de teste.

## Versões resolvidas e decisões em aberto

**D01 — evidência técnica.** O Maven 3.9.16 foi obtido em TEMP e seu ZIP conferido pelo SHA-512 publicado. Com Java 25.0.5.1 LTS, uma sondagem de dependências de tipo `pom`, fora do projeto, importou `org.springframework.boot:spring-boot-dependencies:4.2.0` e `org.springframework.modulith:spring-modulith-bom:2.2.0`. O comando abaixo terminou com `BUILD SUCCESS`, saída 0. O SHA-256 do POM publicado do Boot foi `804e5814943891a723f74537ac9b5d5ce710ccce7a76dc643b231a1e4c62fd91`. Segundo os requisitos do Boot 4.2.0, Java 25 está na faixa suportada. [POM oficial do Boot](https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.0/spring-boot-dependencies-4.2.0.pom) · [Requisitos do Spring Boot](https://docs.spring.io/spring-boot/system-requirements.html)

```text
mvn -B -ntp -f sondagem.xml -Dmaven.repo.local=./m2 org.apache.maven.plugins:maven-dependency-plugin:3.8.1:resolve -DoutputFile=resolucao.txt
```

Para reconstruir a sondagem, importar os dois BOMs acima em `dependencyManagement`, nessa ordem, com `type=pom` e `scope=import`. Declarar as dependências diretas da tabela sem versão, exceto WireMock. ArchUnit veio transitivamente de Modulith. Maven foi usado como ferramenta de verificação temporária.

| Coordenada Maven | Versão encontrada |
|---|---|
| `org.springframework.modulith:spring-modulith-core` | 2.2.0. Seu POM declara Boot Autoconfigure 4.2.0 e ArchUnit 1.5.1. |
| `com.tngtech.archunit:archunit` | 1.5.1 |
| `org.junit.jupiter:junit-jupiter` / `org.mockito:mockito-core` | 6.1.3 / 5.24.0 |
| `org.testcontainers:testcontainers-postgresql` | 2.0.5 |
| `org.flywaydb:flyway-database-postgresql` / `org.postgresql:postgresql` | 12.11.0 / 42.7.14 (driver JDBC) |
| `org.hibernate.orm:hibernate-core` / `org.springframework.security:spring-security-core` | 7.4.15.Final / 7.2.0 |
| `org.wiremock:wiremock-standalone` | 3.13.2, versão explícita candidata |

**Divergência de testes.** `docs/legacy/TEST_AGENTS.md` solicita Jupiter 5 e a SPEC/ADR-010 remete ao BOM. O runner JUnit Platform Console Standalone 6.1.3 executou uma classe temporária com uma asserção sobre a versão 25 da JVM. Comandos `javac -cp junit-console.jar AmbienteB00Test.java` e `java -jar junit-console.jar execute --class-path . --select-class AmbienteB00Test`, saída 0 e 1/1 teste aprovado. Isso verifica o runner. O aceite da linha de JUnit cabe ao responsável técnico. [POM oficial do Modulith](https://repo.maven.apache.org/maven2/org/springframework/modulith/spring-modulith-core/2.2.0/spring-modulith-core-2.2.0.pom) · [ADR-002](ADR/ADR-002.md) · [ADR-010](ADR/ADR-010.md)

**Imagens candidatas de D01.** Consulta de metadados às imagens oficiais em 02/12/2026. Para cada imagem, `GET https://hub.docker.com/v2/namespaces/library/repositories/{imagem}/tags/{tag}` retornou um digest de índice e uma variante `linux/amd64`. A tag de versão foi conferida contra o mesmo índice. Estes identificadores permitem repetir a seleção para homologação. Nesta etapa só foram consultados manifestos.

| Imagem e tag de versão | Digest do índice consultado |
|---|---|
| `postgres:18.7-bookworm` | `sha256:e742a2668255221388004f3a42b6150a2103f5054ab3a4a93ae9e4f01e551c35` |
| `eclipse-temurin:25.0.5.1_2-jre-noble` | `sha256:04c0a4b8142d7076cdf29a1620086935887ecb45568a24fb881234863a94ef7a` |
| `nginx:1.30.8-alpine3.24` | `sha256:8eb04fe3b385090e9aa02961f77398ad09b6bf33ab07f6669a5bb7acce22c0d3` |
| `redis:8.12.0-alpine3.23` | `sha256:5af80107c1eeecb484a2269b80a26d12bfa6521787da4663bd9f19f60a163483` |
| `rabbitmq:4.4.1-management` | `sha256:d74949457982b2e9d353f8c983f6b490b3b19b83c75209761c338df4c886fc52` |

## Divergências que exigem decisão

| Questão | Constatação e encaminhamento |
|---|---|
| D02 · módulos, pacote e API | A SPEC propõe monólito modular, `br.com.zartic360` e `/api/v1`. O SPACK histórico exemplifica `br/com/zartic/infra`, o ADR histórico de identidade usa `/api/auth` e os handlers da v13 usam `/api/internal`, `/api/processes` e `/api/recruitment`. Registrar a escolha em D02 com os responsáveis por ADR-003 e ADR-014. Seus marcos de verificação indicam B01. |
| D10 · operação | Faltam volumes de referência, concorrência, SLO, RPO e RTO acordados. Bruno e infraestrutura devem registrar os objetivos e o que será medido em B11. A duração do build e o volume de fixtures não medem capacidade de produção. |
| Paginação Auvo | `INTEGRACAO_AUVO.md` registra o limite geral de 100 páginas. `lib/auvo.ts` usa esse padrão, mas a rota interna passa `maxPages:40` para operações mensais e usa o padrão na prévia de clientes. Homologar o limite por recurso em D05. |
| Concorrência de relatórios | `record_reviews` e `report_notes` fazem upsert por chave de proprietário sem coluna de revisão. O contrato proposto exige revisão e 409. Reproduzir sobrescrita concorrente no aceite do destino em B07/T18. |
| Tamanho e formato de anexos | RN21 descreve “1–10 MiB”. O código aceita arquivos com ao menos um byte, até 10 MiB, sujeitos à assinatura de PDF/PNG/JPEG/WebP. A política do destino condiciona formatos adicionais à homologação. Resolver o mínimo e WebP no escopo D08/B08. |
| Identidade e privacidade | A v13 depende dos cabeçalhos da hospedagem e da borda privada no serviço de recrutamento. Sessão própria, CSRF, proteção do proprietário, escopo de DP e o tratamento de dados proposto dependem das decisões de identidade e privacidade. Os testes sintéticos verificam o comportamento local. |

## Checklist e encerramento

- [x] **Matriz de paridade.** Nove abas, regras, entradas, persistência, testes e lacunas inventariados contra a fonte.
- [x] **Versões resolvidas tecnicamente.** Instalação congelada da v13, resolução Maven, teste do runner e digests dos candidatos registrados. A adoção continua em D01.
- [x] **Falhas registradas.** Há código de saída das 13 suítes, tipos, lint e build. O diagnóstico suplementar preserva o resultado da suíte original.
- [ ] **ADRs aprovados e decisões bloqueantes resolvidas.** Os 16 ADRs do destino estão em proposta. ADR-001, ADR-002 e ADR-010 citam B00 como marco de verificação. Faltam referência de PR/ata, data e responsável pelo aceite, deliberação técnica em D01/D02 e definição de Bruno e infraestrutura em D10. O ADR-0001 histórico foi adotado para organizar a documentação original.
- [ ] **T29 do destino.** Verificação arquitetural e imagem Java dependem dos artefatos previstos em B01. O plano também lista T29 em B00. O responsável pelo aceite deve registrar como tratar essa dependência.

**Arquivos e reversão.** A entrega cria `docs/B00_INVENTARIO.md` e atualiza a abertura e a seção B00 de `docs/PLANO_BACKEND.md`. Para reverter esta entrega, retirar a nota de evidência e as pendências da B00, restituir o status e a introdução originais do plano e remover este relatório, preservando alterações posteriores. O plano antes da edição tinha SHA-256 `95ec8b0c529e6e764711d3492147cf238ac42b35df0720332eff7b107a2c5761`. A ausência de Git impede vincular a entrega a commit ou PR.

**Fontes consultadas.** Na raiz, README, AGENTS, TEST_AGENTS, SPEC_DRIVER_DEVELOPER e SPACK_DRIVER_DEVELOPER, além das instruções locais RTK. Em `docs/`, planos backend e frontend, PROMPT_INICIO, TEST_PLAN, RASTREABILIDADE, DECISOES_PENDENTES, REGRAS_DE_NEGOCIO, API_CONTRACTS, MODELO_DE_DADOS, INTEGRACAO_AUVO, SEGURANCA, MIGRATION_PLAN, INFRA_DEPLOY e índice com ADR-001 a ADR-016. No acervo v13, AGENTS de titularidade, guias de testes e drivers, QA, guia do repositório, fluxo de recrutamento, ADR-0001 a ADR-0004 e catálogos. As fontes executáveis e os pontos de entrada estão identificados na matriz. [Índice dos ADRs do destino](ADR/README.md) · [Guia v13](legacy/docs/README.md)

**Próxima ação dentro de B00.** Submeter as escolhas e os resultados aos responsáveis identificados em D01, D02 e D10 e registrar o aceite ou as revisões solicitadas. B01 aguarda aceite da dependência e autorização explícita.
