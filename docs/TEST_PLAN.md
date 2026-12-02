# Plano de testes e critérios de aceite
Ambiente sintético isolado; relógio fixo America/Recife, PostgreSQL real em Testcontainers, WireMock sem rede real; Redis/broker reais quando usados. Comandos destino previstos ./mvnw verify, pnpm lint/test/build e pnpm exec playwright test (criar scripts primeiro). OpenAPI comparado ao HTTP real. Cobertura proposta ≥80% linhas nos módulos de domínio novos, mas invariantes críticas devem ter cenário explícito; não substituir qualidade por porcentagem.

| ID | Cenário | Esperado |
|---|---|---|
| T01 | normal sexta 16h | domingo 16h, 48h corridas |
| T02 | emergencial sexta 17h | sábado 12h, calendário comum |
| T03 | feriado/domingo | janela 10–16; exceções por calendário homologado |
| T04 | SLA sem dados | desconhecido, denominador amostra explícito |
| T05 | sessão expirada/forjada | 401 sem efeito |
| T06 | sessão válida sem permissão | 403 sem efeito |
| T07 | tenant cruzado e DP anexos | nenhuma exposição nem mutação |
| T08 | suspender/elevar proprietário | recusado; auditoria |
| T09 | refresh simultâneo/reuse/logout | rotação segura, sem loop, revogação |
| T10 | CSRF ausente/CORS indevido | rejeitado sem mutação |
| T11 | CNPJ igual IDs diferentes | dois clientes |
| T12 | import repetido e concorrente | sem duplicata, revisão humana preservada |
| T13 | ticket falha, task sucesso | estados independentes |
| T14 | Auvo 401/429/5xx/página repetida | retry limitado, checkpoint, falha classificada |
| T15 | detalhe incompatível | não gravar |
| T16 | revisão tempos inválidos e ação sem prazo | 400 |
| T17 | etapa sem arquivo/bloqueio sem motivo | rejeitar |
| T18 | edição concorrente | 409, sem overwrite |
| T19 | upload inválido e falha DB/objeto | sem download ou órfão não reconciliado |
| T20 | lote questionário inválido | nenhuma gravação |
| T21 | reimport currículo/assessment | decisões preservadas |
| T22 | contratação/recusa sem nota | rejeitar |
| T23 | broker indisponível/redelivery | outbox preservada, um efeito |
| T24 | cache indisponível | leitura DB correta, sem vazamento |
| T25 | Flyway vazio/upgrade | schema consistente, migrate repetido sem mudança |
| T26 | logout/troca org UI | limpar cache e sessão |
| T27 | relatório CSV e impressão | cobertura e totais equivalentes, CSV seguro |
| T28 | restore | contagens, hashes, permissões e acesso conferidos |
| T29 | build e arquitetura | sem ciclos, domínio independente, imagem não-root |
| T30 | teclado/mobile/erro/vazio | interface utilizável, sem sucesso fictício |

Gates: unitários + integração por módulo; regressão completa e E2E antes de release; segurança crítica zero pendente. Performance: medir p95, throughput, memória, volume e concorrência em ambiente registrado; limites negociados em B00, não alegar capacidade sem teste. Evidência legado: ver RASTREABILIDADE.md.
