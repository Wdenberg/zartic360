# Drivers de infraestrutura e integrações do ZARTIC 360°

## Escopo

Convenção proposta para o destino Java/Spring e Docker. “Spack” identifica o estilo de receitas de ambiente solicitado. O projeto v13 utiliza o adaptador Auvo em lib/auvo.ts. A adoção desta convenção não exige instalar o gerenciador Spack. Há dois ciclos distintos: uma receita de infraestrutura prepara o serviço; o adaptador de aplicação usa o serviço com uma identidade de menor privilégio.

## Organização proposta

| Caminho no destino | Responsabilidade |
|---|---|
| infra/recipes/{postgres,redis,rabbitmq}/ | Definição versionada do serviço, verificações e parâmetros de inicialização |
| infra/compose.yaml | Redes privadas, volumes, healthchecks e dependências |
| infra/env/.env.example | Nomes e valores públicos para desenvolvimento, sem credenciais |
| backend/src/main/java/br/com/zartic/integracao/auvo/ | Porta, cliente HTTP, mapeadores e classificação de falhas da origem |
| backend/src/main/java/br/com/zartic/infra/ | Implementações Spring de persistência, cache, fila e observabilidade |
| backend/src/main/resources/db/migration/ | Migrações exclusivas do Flyway |
| backend/src/test/java/br/com/zartic/integracao/ | Testes de contrato do adaptador, fixtures sanitizadas e testes com containers |

## Contrato de provisionamento

Cada receita declara nome estável, versão/digest, dependências, portas internas, volumes, parâmetros secretos por referência e sondas. Ordem de aplicação: validar parâmetros → conferir versão → provisionar → testar prontidão → registrar versão e resultado. Uma segunda execução com o mesmo manifesto preserva volumes e retorna “sem alteração”. Se a versão mudar, registrar plano e checar compatibilidade antes de atualizar. PostgreSQL precisa aceitar consulta com o usuário de serviço, Redis responder a PING autenticado e o broker aceitar conexão no vhost da aplicação. Sonda não cria tabelas nem consome mensagens de negócio. Desfazer uma atualização preserva volumes. Exclusão de dados é uma operação separada.

## Porta do adaptador de leitura Auvo

Assinaturas Java propostas para um arquivo AuvoReader.java. O cursor opaco é mantido no servidor. Timeout e orçamento de tentativas são configuração do cliente.

```java
public interface AuvoReader {
    enum Recurso { CLIENTES, CHAMADOS, TAREFAS }
    record Consulta(java.util.UUID organizacao, Recurso recurso,
                    java.time.YearMonth competencia, java.util.Optional<String> cursor) {}
    record Item(String idOrigem, java.time.Instant extraidoEm, String descricao) {}
    record Pagina(java.util.List<Item> itens, java.util.Optional<String> proximoCursor) {}
    Pagina consultar(Consulta consulta) throws Falha;
    enum Categoria { CREDENCIAL, LIMITE, TEMPORARIA, CONTRATO }
    final class Falha extends Exception {
        public final Categoria categoria;
        public Falha(Categoria categoria, String codigoSanitizado) {
            super(codigoSanitizado);
            this.categoria = categoria;
        }
    }
}
```

A porta recebe a organização resolvida pela aplicação. O adaptador busca credenciais por essa organização; a interface não as devolve. Para clientes, a competência identifica a execução; chamados e tarefas usam os limites temporais da origem. O DTO de exemplo contém os campos comuns: mapear datas, status e vínculos por recurso antes de persistir. Preservar IDs de origem, inclusive em unidades com o mesmo CNPJ. Cadastrar revisões humanas fora dos dados substituídos por sincronização.

Cada página confirmada grava dados e checkpoint na mesma transação. Restringir paralelismo por organização e recurso. Cursor repetido ou página inválida deixa a competência incompleta, com motivo auditável. A credencial Auvo permite consulta, com POST externo somente para autenticação conforme o adaptador v13.

| Resposta | Ação e sinal operacional |
|---|---|
| Credencial inválida | Em 401 de consulta, renovar a autenticação uma vez. Persistindo, interromper e pedir reconexão ao administrador |
| Limite de taxa | Respeitar Retry-After quando presente; usar espera com jitter, teto e orçamento total para a execução |
| Timeout, falha de rede ou 5xx | Repetir somente leitura ou operação idempotente. Ao esgotar orçamento, marcar recurso pendente e reter checkpoint |
| Payload incompatível ou ID ausente | Registrar código de contrato e correlação, sem conteúdo pessoal; separar registros para conferência |
| Falha do broker | Preservar outbox e tentar entrega posterior. Sinalizar atraso, sem declarar importação concluída |

## Configuração de destino

| Variável proposta | Uso e validação |
|---|---|
| SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME, SPRING_DATASOURCE_PASSWORD | JDBC PostgreSQL; conta restrita à aplicação. Credencial de Flyway separada |
| SPRING_DATA_REDIS_HOST, SPRING_DATA_REDIS_PORT, SPRING_DATA_REDIS_PASSWORD | Endpoint privado do cache; validar porta e autenticação |
| SPRING_RABBITMQ_HOST, SPRING_RABBITMQ_VIRTUAL_HOST, SPRING_RABBITMQ_USERNAME, SPRING_RABBITMQ_PASSWORD | Vhost e conta por ambiente; limitar consumo e publicação às filas/exchanges necessários |
| AUVO_BASE_URL, AUVO_TIMEOUT_MS | Host oficial permitido e timeout positivo com unidade explícita. Validar no startup |
| INTEGRATION_VAULT_KEY | Referência secreta usada para proteger as credenciais Auvo por organização; validar compatibilidade com o acervo antes de migrar |

Em desenvolvimento, Compose pode interpolar .env e deve encaminhar explicitamente as variáveis necessárias ao serviço. Spring lê o ambiente do processo. Em produção, usar mecanismo de segredos da empresa. Não colocar chaves Auvo por cliente em variáveis globais do front-end. Isolar fixtures e redes de teste; CI nunca consulta a base real.

## Entrega de um novo driver

Registrar manifestos, versão da API externa, owner técnico, limites de taxa, mapeamento de campos, métricas e modo de desativação. Expor contadores de páginas confirmadas, falhas por categoria e atraso; logs têm ID de correlação, sem payload completo. Validar provisionamento repetido, credencial expirada, duas entregas do mesmo evento e restauração de checkpoint. Um erro ao buscar chamados mantém visível o resultado das tarefas.
