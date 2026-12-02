# Verificação do protótipo

Data: 26/10/2026. As seções abaixo registram as etapas de evolução; a seção final descreve o estado da revisão atual.

## Desktop

Validação interativa no Chrome, janela de aproximadamente 1350 px:

- Seleção de cliente e renderização do painel com contadores, prazos e três cores.
- Abertura de chamado padrão, protocolo #ZT-1052, prazo de 48 horas, atribuição inicial e acompanhamento.
- Comentário persistido e exibido na linha do tempo.
- Pesquisa sem acento (`camera`), abertura de artigo e inclusão nos favoritos.
- Troca de cliente e tentativa de acessar diretamente um protocolo de outro cliente: conteúdo não exibido na interface.
- Visão da equipe com todos os clientes. Alteração de responsável para Pedro Santos.
- Registro do primeiro atendimento remoto, mantendo o prazo original de 28/10 às 11h44.
- Criação de pendência com motivo, responsável e data. Conclusão desabilitada.
- Resolução da pendência, encerramento com relato de solução e status verde.

## Celular

Validação interativa em iframe com viewport de 390 × 844 px (área útil de 375 px devido à barra de rolagem), usando as mesmas páginas e media queries. É emulação de largura, não teste em aparelho físico.

- Painel adaptado em uma coluna e contadores em duas colunas.
- Seleção de Residencial Atlântico pelo seletor de acesso.
- Abertura do chamado #ZT-1053 para todas as imagens paradas, classificado como emergencial, com prazo de 4 horas úteis.
- Confirmação e acompanhamento com fatos do chamado organizados acima do histórico.
- Menu lateral, navegação para Artigos 360, busca por `facial` e leitura em modal.
- Sem rolagem horizontal no documento (scrollWidth = clientWidth = 375 px).
- Artigo em modal contido na largura disponível, com rolagem vertical e ações acessíveis.

## Regras automatizadas

`node tests/core.cjs`: aprovado.

Cobertura: janelas úteis, passagem de sexta a sábado e de sábado a domingo, feriado de 02/11, abertura antes/depois do expediente, 48 horas corridas, classificação emergencial, atrasos do atendimento e da próxima etapa, bloqueio por pendência e escopo por cliente.

`node --check dist/app.js` e `node --check dist/core.js`: aprovados.

## Limites conhecidos

Persistência local ao navegador, sem sincronização entre dispositivos. Perfis são simulados e a separação por cliente é demonstrativa. O perímetro externo é a hospedagem privada da plataforma. Integrações são apenas planejadas; nenhum serviço externo é chamado. Feriados locais dependem da futura configuração por contrato. Capturas e invólucro temporário de teste móvel não fazem parte da hospedagem.

## Evolução interna e conexão segura — 26/10/2026

- Migração para aplicação com servidor e D1, mantendo o mesmo Site e política privada.
- Formulário Configurar Auvo validado no desktop e em viewport móvel de 390 px (375 px úteis). Campos API Key e API Token confirmados como password, sem valores reais durante a inspeção.
- Relatório mensal validado no desktop e celular: mudança de cliente e competência, saldo anterior e marcação de dados fictícios. Documento sem rolagem horizontal global em 375 px; tabelas possuem rolagem própria.
- Ação Imprimir/PDF acionada no navegador; não foi entregue ou inspecionado um arquivo PDF exportado nesta etapa.
- Testes automatizados passaram para expiração do JWT, renovação com 2 minutos de margem, uma única repetição em 401, rejeição de origens externas, paginação, cadastro idempotente, isolamento por usuário e criptografia das credenciais. SQLite em memória recebeu as mesmas migrações de schema.
- API de configuração testada com respostas HTTP simuladas. Confirmado que GET /data e respostas de configuração não retornam API Key, API Token ou JWT; o payload persistido não contém os segredos em texto puro e não pode ser decriptado para outro usuário.
- Não houve teste com credenciais reais Auvo, importação de clientes reais ou ativação de acesso para clientes. A extração de tickets/tarefas permanece para conferência do mapeamento antes dos indicadores oficiais.
- O invólucro de QA móvel foi removido antes da compilação final.


## Correção da sincronização por competência — revisão 3

- Estado real confirmado antes desta revisão: conexão Auvo testada e 205 clientes importados, com IDs únicos. A falha observada é na consulta de tickets; o código HTTP do Auvo não estava preservado na versão anterior.
- Corrigido o bloqueio em cascata: cada recurso é consultado em uma requisição independente com competência explícita. A falha dos tickets não impede consultar/salvar tarefas.
- Teste API + SQLite com respostas simuladas: tickets HTTP 400 persistem falha e código; tarefas do mesmo mês são salvas; repetição não duplica IDs; clientes permanecem intactos; outro usuário não vê registros ou estados. Consulta bem-sucedida vazia é distinguida de falha.
- Testes de filtros incluem fevereiro bissexto, último dia do mês, status 4 para tarefas, rejeição de competência inválida e erros HTTP 400/404 sem retorno do corpo privado do upstream.
- Relatório e CSV apresentam a cobertura das consultas. Indicadores de chamados e SLA ficam sem valor quando a consulta ou o mapeamento está pendente.
- Desktop: formulário mensal, seleção de recursos e retorno separado de duas falhas conferidos no navegador. O preview local devolve 401 por não possuir sessão ChatGPT; isso não foi contado como teste real do Auvo.
- Celular: iframe de 390 × 844 px (375 px úteis), modal de 341 px; escolha exclusiva de visitas e seu retorno independente conferidos. Relatório demonstrativo continua renderizando. Documento sem rolagem horizontal global (375 = scrollWidth = clientWidth). Emulação de largura, sem aparelho físico.
- JavaScript, TypeScript, quatro suítes automatizadas e build aprovados. Nenhuma credencial real foi usada nos testes simulados. O invólucro temporário foi removido antes do pacote.
- Pendente: repetir a sincronização real na conta proprietária após a publicação e conferir o código do Auvo, volume recebido e campos operacionais. Não foi afirmada recuperação da API real de tickets ou tarefas nesta revisão.


## Relatório de visitas sem tickets — revisão 4

- Confirmadas na base publicada as consultas reais: outubro/2026 com 481 tarefas e setembro/2026 com 722 tarefas; tickets com consulta bem-sucedida e zero registros nos dois meses. A pendência de repetição da consulta da revisão 3 foi superada.
- Conferidos os IDs de cliente das 22 tarefas da amostra contra os 205 clientes cadastrados: todos com vínculo válido. Nenhuma alteração em clientes, credenciais ou registros importados nesta revisão.
- Causa corrigida: o relatório detalhava somente tickets. Agora exibe tarefas em lista própria, com OS, data programada do serviço, descrição/tipo, responsável e situação na última extração.
- A data de cadastro pode estar em meses anteriores; o filtro usa a data programada. Programações futuras dentro do mês aparecem separadas das atividades até o corte. Atividades sem data reconhecida usam explicitamente a competência da importação e recebem nota de conferência.
- Teste de regressão `tests/report-view.cjs`: base com tarefas e zero tickets apresenta dados no relatório/CSV; inclui programação futura e data ausente; não mistura clientes ou meses; mantém marcação de consulta incompleta e escape HTML. `tests/reporting.cjs`, checagem de JavaScript e TypeScript aprovados.
- Desktop: lista de quatro atividades fictícias conferida no navegador, incluindo finalizada, aberta, programada e situação a conferir.
- Celular: 390 × 844 px (375 px úteis). Documento sem rolagem horizontal global (375 px), tabela de 550 px com rolagem própria em 305 px, quatro linhas presentes. Rolagem horizontal por teclado confirmada e dica de leitura visível. É emulação de largura, não aparelho físico.
- O CSV usa a mesma lista mensal de visitas do relatório e mantém tarefas separadas de chamados. Não foi inspecionado um PDF exportado nesta revisão.
- A interface foi validada com um invólucro local e dados exclusivamente fictícios; os arquivos temporários foram removidos antes da compilação final. A sessão proprietária no site publicado não está disponível no navegador de teste, portanto a conferência real foi feita pela base e pelo vínculo dos registros, sem contornar a autenticação.


## Relatório técnico ampliado — revisão 5

- Leitura integral dos três PDFs enviados: dois exemplos Muro Alto e o roteiro de preenchimento. Inspecionadas visualmente as capas/primeiras páginas; extração de texto usada para conferir todas as seções.
- Seções implementadas: identificação; leitura gerencial e pontos de atenção; tempos com amostra; sistemas e locais/equipamentos; registro consolidado; fichas individuais; checklist preventivo; corretivas; plano de ação; materiais; evidências por referência; conclusão e metodologia/qualidade.
- Desktop com dados fictícios: filtros por sistema; intervalo setembro–outubro retorna cinco OS, filtro CFTV reduz somente a lista para uma OS; fichas e totais permanecem completos. Navegação interna para plano de ação preserva a rota de relatório.
- Edição fictícia de diagnóstico, adição/remoção de material e salvamento conferidos na interface. Preservação dos campos durante a edição confirmada. Revisão da conclusão salva e apresentada no relatório.
- Celular: iframe de 390 × 844 px, 375 px úteis. Relatório sem rolagem horizontal global (375 = scrollWidth). Modal de ficha contido na largura disponível, com rolagem vertical e campos legíveis. Revisão da conclusão também conferida nesta largura. Não é teste em aparelho físico.
- Testes API/SQLite com as migrações reais: usuário e cliente corretos para gravar revisão; outro usuário não acessa registros; rejeição de horários invertidos, revisão sem responsável, ação sem prazo, intervalo inválido; revisão e detalhe técnico sobrevivem à ressincronização. Respostas de ficha Auvo simuladas, sem credenciais reais.
- Testes analíticos: OS únicas versus múltiplos equipamentos; classificação de portão sem confundir com porta/portaria; intervalo de dois meses e cobertura por mês; médias e SLA somente com horários conferidos; amostra explícita; ações anteriores; sugestão de campos sem sobrescrever conteúdo e sem resolver respostas ambíguas.
- Seis suítes, checagens JavaScript, TypeScript e build verificados. Cenário simulado de HTTP 400 é intencional no teste de falha parcial. Nenhuma alteração nos clientes reais, credenciais ou permissões de hospedagem.
- O novo endpoint de detalhe técnico não foi exercitado com a sessão proprietária real: a conta deve validar o retorno de questionários na primeira consulta individual. Ausências e formatos não reconhecidos são apresentados para conferência. Nenhum PDF exportado foi inspecionado nesta revisão; foi validado o modelo HTML e sua preparação para impressão.
- Arquivos de QA temporários removidos antes do pacote. Fixtures fictícias e testes permanecem no código-fonte.


## Revisão 6 — Administração e acesso

- API/SQLite: cadastro, normalização e unicidade de e-mail; perfis; validação da matriz; edição implica leitura; rejeição de campos desconhecidos e de edição em módulos somente de leitura.
- Identidade: primeiro vínculo pelo e-mail confiável, identidade estável, rejeição de outra identidade com o mesmo e-mail, ausência de criação automática de administrador para visitante desconhecido e recuperação do proprietário anterior.
- Autorização: consulta versus edição; bloqueio direto de clientes, revisão de relatórios, credenciais, sincronização e administração; suspensão aplicada na próxima requisição; administrador com consulta não altera cadastros; administração delegada não altera a própria conta.
- Dados: membros consultam a organização proprietária e não outra organização; painel isolado retorna agregados; relatórios trazem as evidências autorizadas; sem exposição de segredos. Artigos protegidos por API.
- Auditoria: alterações de permissões e situação; revisão concorrente rejeitada; histórico preservado. Conta proprietária protegida.
- Browser desktop: criação fictícia, perfil inicial, ajuste personalizado, coerência visualizar/editar, edição, suspensão com confirmação, busca/filtro e histórico. Compatibilidade do identificador de simulação no preview HTTP corrigida.
- Browser móvel em iframe de 390×844: criação, seleção de permissões e menu lateral; largura útil de 375 px sem transbordamento horizontal. Wrapper de QA removido antes da publicação.
- Nenhum usuário real de teste criado, nenhum convite enviado e nenhuma alteração no compartilhamento privado. O fluxo de autenticação/convite de terceiros não foi testado ponta a ponta, pois depende da autorização adicional do Site para uma conta real.
