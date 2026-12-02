# Agentes de qualidade e testes

## Ponto de partida
A v13 inclui testes Node em tests/. Executar com a versão Node do projeto. Exemplos existentes: node tests/core.cjs, node tests/reporting.cjs e node tests/report360.cjs. Usar seus resultados de domínio como referência para a migração. As suítes a seguir especificam o aceite para a stack de destino; sua execução depende do código migrado.

## 1. Back-End Unit & Security Agent
Usar JUnit Jupiter 5 e Mockito para portas externas, relógio, Auvo e publicador. Validar a resolução da versão de JUnit solicitada contra o BOM e o runner do projeto antes de fixá-la. Exercitar a cadeia real do Spring Security com MockMvc em testes de camada; reservar mocks para bordas. Usar relógio fixo no fuso America/Recife.

| Caso | Resultado esperado |
|---|---|
| OS padrão aberta sexta 16h | Prazo de 48 horas corridas vence domingo 16h |
| Emergencial sexta 17h em semana sem feriado | Uma hora útil sexta, três no sábado a partir de 09h. Vencimento sábado 12h |
| Domingo ou feriado | Calendário emergencial 10h–16h. Seg–sex 08h–18h e sáb 09h–17h em dias comuns |
| Recurso de outra organização ou anexo de DP com acesso apenas a Processos | Leitura e alteração bloqueadas também na API. Nenhum dado do outro escopo na resposta |
| Consulta por técnico e encerramento por Supervisão | Quando o fluxo de fechamento for implementado, check-in/out não encerra a OS e a operação de fechamento exige Supervisão |
| Identidade ausente, assinatura ou audiência inválida, token expirado | 401; membro autenticado sem permissão recebe 403. Nenhuma gravação de negócio |
| Tentativa de remover Bruno ou de elevar a própria permissão | Operação recusada, identidade proprietária preservada. Mudanças permitidas deixam auditoria |

## 2. Back-End Integration Agent
Subir PostgreSQL, Redis e RabbitMQ reais em Testcontainers, com portas aleatórias e credenciais descartáveis; injetar propriedades antes do contexto Spring. Começar com schema vazio e executar Flyway. Em outro teste, carregar fixture da versão anterior, avançar migração e confirmar IDs, anexos e revisões. Aplicar validate e repetir migrate para verificar ausência de trabalho pendente.

- Contrato público: comparar respostas reais de login, consulta e erros com OpenAPI, incluindo status, campos obrigatórios, cookieAuth e CSRF. Abrir Swagger UI em homologação autorizada. Uma divergência de tipo ou status reprova o PR.
- Persistência: importar o mesmo ID duas vezes, simular edição concorrente e verificar uma única entidade, conflito explícito e preservação da revisão humana. Duas organizações com o mesmo ID externo continuam isoladas.
- Cache: aquecer um relatório, alterar ficha, aguardar invalidação pós-commit e confirmar nova leitura. Repetir com Redis indisponível. Não retornar dados de outro perfil.
- Mensageria: confirmar outbox gravada mesmo com broker fora, restabelecer, observar confirmação e consumo. Redeliver depois do commit e antes do ack. Deve existir um único efeito. Validar fila de falhas e replay autorizado.
- Usar espera limitada por condição observável e registrar a causa da falha. Evitar sleeps fixos para sincronizar testes.

## 3. Front-End Unit & Component Agent
Usar Vitest e Testing Library, um QueryClient novo por teste, retry desligado por padrão e roteador em memória. Simular a borda HTTP com respostas fiéis ao contrato. Consultar elementos por papel e nome acessível.

- Zod recusa formulário inválido com mensagem associada ao campo e impede o envio. Resposta de API incompatível produz erro recuperável, sem exibir sucesso.
- TanStack Query distingue carregamento inicial, lista vazia, erro e atualização em segundo plano. Uma falha parcial de sincronização preserva os dados já confirmados.
- Rota de Administração: sessão em resolução mostra espera; perfil sem permissão recebe tela de acesso restrito; Bruno vê controles de administrador. Navegação direta e links do menu seguem a mesma decisão.
- Logout limpa dados privados. Troca de organização refaz a consulta com chave distinta. Duplo clique em salvar não replica alteração.
- Verificar foco visível, mensagens associadas a campos e status que façam sentido sem cor. Anexar resultado do teste de componente e do cenário com teclado.

## 4. E2E & Auth Flow Agent
Executar em navegador real, com HTTPS de homologação, API, banco e proxy no desenho final. Usar contas sintéticas de proprietário, gestor, consulta e membro suspenso. Automatizar com runner de navegador do projeto; Playwright é uma opção proposta.

1. Obter CSRF e fazer login. Confirmar pelo contexto privilegiado do runner os atributos HttpOnly, Secure, SameSite e path dos cookies. Na página confirmar que JavaScript não lê tokens de sessão. Guardar só nomes e atributos no relatório.
2. Forçar expiração controlada no ambiente de teste. Disparar duas consultas protegidas simultâneas. Observar um refresh por grupo coordenado, repetição única e manutenção da rota. Verificar ainda duas abas abertas e ausência de duplicação de mutações.
3. Simular refresh revogado. Esperar retorno ao login, cache limpo e ausência de loop. Simular 403 com sessão válida e confirmar que não há tentativa de renovar.
4. Validar preflight e requisição com credenciais a partir de uma origem permitida na configuração de teste. Outra origem não recebe autorização CORS. Em operação de alteração sem CSRF válido, verificar rejeição no servidor e ausência de efeito no banco.
5. Suspender o colaborador e revogar sessão. A próxima operação falha. Bruno continua administrando e consegue acessar uma exportação de teste. Logout invalida a família, inclusive após atualizar a página.

## Evidência de aceite
Em cada PR identificar commit, ambiente, suíte, casos executados, resultados e lacunas. Para liberação registrar os nove módulos conferidos, teste de restauração, rollback ensaiado e responsável pelo aceite. Screenshots, traces e relatórios usam registros fictícios e ocultam cookies e dados de recrutamento. Uma suíte planejada permanece “não executada” até existir saída verificável.
