# Manutenção do ZARTIC 360° | Gestão interna

## Mandato e titularidade

O projeto pertence operacionalmente à ZARTIC. Bruno Silveira deve manter o acesso de proprietário e administrador principal. Esta documentação expressa o modelo de controle requerido. A atribuição efetiva depende das contas, contratos e configurações externas. Desenvolvimento, administração interna e propriedade são responsabilidades distintas.

| Recurso | Controle da ZARTIC e de Bruno | Acesso do colaborador |
|---|---|---|
| Organização Git e código | Organização corporativa, Bruno como owner, MFA e recuperação corporativa | Conta individual, branch e pull request |
| Produção, domínio, DNS e faturamento | Titular e cobrança em conta da empresa, Bruno com acesso direto | Implantação por pipeline ou permissão delegada e revogável |
| Banco, objetos, backups e segredos | Recuperação, exportação e rotação disponíveis à empresa | Desenvolvimento com base sintética. Acesso de produção limitado à tarefa |
| Aplicação | Identidade estável de Bruno vinculada à organização, protegida contra remoção ou suspensão por delegados | Permissões explícitas por módulo e ambiente |

Antes de alterar titularidade, mecanismos de recuperação, visibilidade, privilégios globais ou destino dos dados de produção, explicar a Bruno o efeito e obter sua autorização. Registrar quem aprovou, quem executou e como reverter. Na entrega, Bruno deve demonstrar que consegue revogar o colaborador, restaurar um backup em homologação e autorizar outra pessoa a publicar.

## Como escolher a regra técnica

A pasta entregue corresponde à v13 de Gestão interna. Consultar [o inventário](docs/README.md) antes de modificar. Aplicar as regras Spring/React abaixo à migração ou ao repositório correspondente quando fornecido. Preservar os scripts e testes do projeto efetivamente aberto.

| Responsável | Escopo e decisão técnica | Evidência no PR |
|---|---|---|
| Back-end Java/Spring | Controllers com DTOs, autorização por operação e organização, transação no serviço, JPA e Flyway para schema. Evitar serializar entidades ou anexos sensíveis em listagens | Contrato OpenAPI, migração quando necessária, testes de acesso |
| Front-end React/TS | Tipos estritos, Zod nos limites, TanStack Query para estado remoto, React Router para navegação. Preservar as nove abas e a visibilidade por permissão | Cenários de leitura, edição, erro, sessão expirada e teclado |
| Infra/Docker | Imagens reproduzíveis, recursos privados, permissões e segredos por ambiente | Versões das imagens, procedimento de recuperação e teste de implantação |
| QA | Preservar semântica de OS, visitas, prazos e isolamento entre organizações | Cenários e evidências sanitizadas conforme [TEST_AGENTS.md](TEST_AGENTS.md) |
| Design | Preservar a marca, estados e hierarquia de leitura nas tabelas e relatórios | Estados de interação e contraste conforme [design.md](design.md) |

## Fluxo de mudança

1. Identificar o módulo, chamadores, dados antigos e permissões afetadas. Reproduzir o comportamento com dados fictícios. Ler as ADRs correspondentes.
2. Trabalhar em branch de escopo pequeno. Reutilizar regras de domínio existentes. Validar entradas no servidor mesmo quando validadas em Zod. Filtrar por organização em consultas, anexos, exportações e tarefas assíncronas.
3. Preservar revisão concorrente, idempotência de importação, trilha de alterações e fichas revisadas manualmente. Campos ausentes de SLA ou atendimento continuam pendentes de conferência.
4. Testar o fluxo normal, falha parcial, repetição e usuário sem permissão. Informar no PR exatamente o que foi executado e o que depende do ambiente.
5. Revisar o diff, anexar resultados, documentar migração e reversão. Produção usa a conta da ZARTIC e o fluxo aprovado por Bruno.

## Dados e credenciais

Nunca versionar arquivos .env com valores, chaves privadas, tokens Auvo, JWTs, cookies ou backups. Modelos de configuração contêm somente nomes e valores públicos de desenvolvimento. Redigir Cookie, Set-Cookie, Authorization, dados de currículos e respostas pessoais em logs, traces, screenshots e ferramentas de IA. Usar apenas fixtures sintéticas. Não copiar credenciais do ambiente atual ao novo repositório. A troca da chave de criptografia de integrações exige plano de recriptografia ou reconexão autorizada. Dados de DP exigem as permissões de Processos e de DP também no download individual.
