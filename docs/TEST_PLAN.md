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

Os testes unitários e de integração acompanham cada módulo. Regressão completa e E2E precedem a liberação. Falhas críticas de segurança permanecem impeditivas. As metas provisórias de latência, carga e recuperação seguem para confirmação e validação em B11. [D10](INFRA_DEPLOY.md#metas-provisórias-de-d10) · [Baseline v13](RASTREABILIDADE.md)

## Subcenários do ADR-005

**Planejados, sem execução nesta revisão.** Os IDs abaixo detalham T05–T10 e T26. Usar fixtures sintéticas, `Clock` controlável em UTC para emissão e validação, Spring Security na cadeia HTTP e PostgreSQL real via Testcontainers para transações. Nos casos de tempo, avançar o relógio sem espera real. Nos casos concorrentes, usar duas transações independentes e uma barreira de sincronização. Exercitar cookies em navegador HTTPS. [ADR-005](ADR/ADR-005.md) · [Contratos](API_CONTRACTS.md#contrato-de-autenticação-e-revogação)

| ID | Cenário | Resultado esperado |
|---|---|---|
| T05.1 | Login em T0. Emitir credenciais no último minuto. Em casos independentes, validar em T0 + 168 horas menos um segundo, exatamente no limite e um segundo depois. | Antes do limite a sessão pode autorizar. No limite e depois dele, acesso e refresh retornam 401. Apenas novo login abre outra família. |
| T05.2 | Renovar a um minuto do limite. Verificar o CHECK da sessão com prazos de 167 horas e 169 horas e tentar deslocar as duas datas juntas pela aplicação. | O banco só aceita o intervalo de 168 horas e o backend impede alterar as datas originais. Perto do limite, JWT e cookies expiram em no máximo um minuto. Em uma emissão com tempo suficiente, o JWT dura 15 minutos. |
| T05.3 | Verificar JWT válido e controles negativos de adulteração, expiração, assinatura, algoritmo, emissor, audiência e vínculo sub/sid. | A credencial válida depende também da sessão ativa. Credencial inválida ou expirada recebe 401 sem efeito de negócio. |
| T05.4 | Suspender usuário ou membro com JWT ainda válido e depois reativá-lo. | Após commit, a sessão afetada e o refresh recebem 401. Reativação não reabre uma família revogada. |
| T05.5 | Fonte persistente de sessão/autorização indisponível numa operação privada. | 503 sem liberar dados ou executar a mutação. |
| T06.1 | Conceder e remover permissão durante sessão ativa. Incluir operação sem autorização explícita. | A próxima operação usa a permissão atual. Remoção e ausência de permissão produzem 403, mesmo com JWT anterior ainda válido. |
| T07.1 | Duas organizações com recursos identificáveis. Conferir leitura, escrita, listagem e, nos módulos correspondentes, exportação, download e job. | 404 para identificador fora da organização. Listas e resultados contêm apenas dados do escopo. Nenhuma mutação cruzada. |
| T07.2 | Dois membros da mesma organização e com o mesmo perfil acessam recurso restrito por vínculo. Incluir acesso organizacional legítimo e anexo de DP. | Permitir somente a visibilidade e ação previstas para cada vínculo. Recurso fora da visibilidade recebe 404. A permissão organizacional legítima funciona, e o anexo exige Processos e DP. |
| T08.1 | Delegado tenta elevar as próprias permissões, delegar além do escopo ou suspender/remover o proprietário. | Recusar sem mudança de privilégio ou titularidade. Conferir a auditoria prevista. |
| T09.1 | Rotacionar com refresh vigente e JWT expirado. No banco, validar os vínculos e a unicidade, inclusive com sucessor de outra sessão da mesma organização, de outra organização ou inexistente. Testar emissão com prazo superior ao da sessão. | No sucesso, 204 sem corpo e um único sucessor ligado por UUID. FKs recusam vínculos inválidos e a unicidade impede duplicar hash ou geração corrente. A transação recusa emissão além do prazo e conserva a geração anterior. |
| T09.2 | Reapresentar o predecessor após rotação. Após receber 401, consultar sessão e auditoria por conexão independente. Em caso separado, apresentar refresh desconhecido. | Revogação e auditoria visíveis depois da resposta, mesmo quando a camada HTTP sinaliza erro de autenticação. Sucessor e JWT perdem acesso. Refresh desconhecido recebe 401 sem revogar família alheia. |
| T09.3 | Enviar duas renovações com o mesmo refresh, ambas com origem e CSRF válidos, antes de qualquer resposta chegar ao cliente. | Uma só rotação pode confirmar e emitir sucessor. A outra detecta reuso, revoga a família e recebe 401. Depois dos dois commits nenhum sucessor nem JWT dessa família autoriza. |
| T09.4 | Distinguir falha antes do commit de perda da resposta após o commit da rotação. | No rollback, predecessor válido e nenhum sucessor persistido ou enviado. Após commit, repetir com predecessor é reuso. O cliente exige novo login em falha definitiva. |
| T09.5 | Fazer logout com access expirado e refresh válido. Simular resposta perdida e repetir com CSRF válido, inclusive já sem cookies de autenticação. Repetir com CSRF inválido. Manter outra sessão independente como controle. | Primeira chamada e repetição válida retornam 204 com limpeza dos dois cookies, um único efeito de revogação e nenhuma rotação. CSRF inválido retorna 403 sem alteração de estado ou cookies. Outra sessão segue ativa. Falha ao confirmar revogação necessária retorna 503. |
| T09.6 | Revogar administrativamente uma sessão ativa. Conferir operador autorizado, operador sem delegação e alvo de outra organização. | Operação autorizada revoga e audita. JWT ainda em prazo e refresh deixam de valer. Nos casos negados, 403 ou 404 conforme escopo e alvo inalterado. |
| T10.1 | Para login, refresh, logout e uma mutação de negócio, cobrir CSRF ausente, incorreto e válido. Incluir origem indevida. | CSRF inválido ou ausente recebe 403 sem criar, rotacionar, revogar nem gravar. Origem indevida é recusada. Controle válido segue o contrato da operação. |
| T10.2 | Inspecionar cookies de login, rotação e remoção em navegador HTTPS. | Ambos host-only, HttpOnly, Secure, SameSite=Lax. Access em `/`, refresh em `/api/v1/auth`. Max-Age respeita cada validade. No logout, verificar Max-Age=0 com nomes, paths, ausência de Domain e atributos de segurança iguais aos da emissão, inclusive na repetição. |
| T10.3 | Inspecionar JSON de sucesso/erro, logs, traces, storage do navegador e cabeçalhos de cache usando credenciais sintéticas. | Access e refresh ausentes do JSON, logs, traces, localStorage e sessionStorage. Redação de Cookie, Set-Cookie e Authorization. Respostas de autenticação no-store. A SPA consegue ler a prova CSRF separada. |
| T26.1 | Em duas abas, disparar chamadas enquanto um refresh está em curso e entregar também um 401 atrasado. Em casos separados, simular resposta perdida, falha de rede, revogação e logout repetido. | Uma renovação single-flight coordenada. A fila libera chamadas elegíveis uma só vez no sucesso ou termina com erro na falha. Nenhuma repetição automática de refresh com resultado incerto, mutação insegura ou loop. Revogação confirmada limpa o estado e redireciona ambas as abas ao login. Logout idempotente funciona sem renovar previamente. |

## Distribuição proposta de T29

**Situação em 02/12/2026: execução do destino pendente.** O plano original atribuía T29 também à B00. As classes dos módulos, o Wrapper e a imagem Java só serão criados em B01. A B00.1 submete a correção abaixo a aceite formal. Até esse registro, a obrigação original continua aberta.

| Marco | Verificação e evidência esperada |
|---|---|
| B00 | Documentar estratégia, ferramentas e condições de aprovação. Usar resolução Maven e build Vinext apenas para seus respectivos baselines. |
| B01 | Implementar e executar `./mvnw verify` (ou `mvnw.cmd verify`). Usar `ApplicationModules.of(…).verify()` para detectar ciclos e referências a pacotes internos de outro módulo. Usar ArchUnit para recusar dependências do domínio para infraestrutura, incluindo adaptadores web e de persistência. Confirmar que as regras examinam os módulos e classes da fundação. Construir e iniciar a imagem da API, medir o UID efetivo do processo Java e exigir valor diferente de zero. Registrar revisão, comando, saída, módulos inspecionados, digest e UID. |
| B11 | Repetir os três critérios sobre todos os módulos e a imagem da regressão completa. Anexar relatórios de testes e resultado da execução do contêiner. |
| B12 | Relacionar revisão, relatórios aprovados e digest ao artefato final. Verificar o UID efetivo do processo na imagem promovida sob a configuração de implantação. |

O aceite de uma execução requer build aprovado, zero ciclos, domínio independente dos adaptadores e processo Java não-root. A simples declaração de `USER` na imagem não demonstra o usuário efetivo. Guardar a evidência de cada marco. [ADR-003](ADR/ADR-003.md) · [ADR-010](ADR/ADR-010.md) · [Plano backend](PLANO_BACKEND.md)
