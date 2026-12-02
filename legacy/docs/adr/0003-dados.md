# ADR-0003 · Dados, cache e processamento assíncrono

**Estado:** proposta para a migração. **Data:** 02/12/2026. **Aceite:** responsável técnico e Bruno para migração real.

## Contexto
A v13 usa D1 e R2. Uma sincronização Auvo repetida deve atualizar a origem sem apagar revisões humanas. Registros com CNPJ igual podem representar unidades diferentes.

## Decisão
PostgreSQL é fonte de verdade. Usar JPA para transações e Flyway para evolução de schema. Ativar validação de schema no Hibernate. Migrações V1__… e posteriores são imutáveis após execução compartilhada. Usar processo de migração único e usuário DDL separado do usuário da aplicação. Incluir organização na chave externa/lógica e nas consultas. Impor unicidade sobre organização, origem, tipo e identificador externo. Usar revisão otimista para alterações concorrentes.

Redis via Spring Cache atende leituras reconstituíveis, por exemplo agregados de relatório. Chave inclui organização, competência, versão e escopo de acesso. Invalidar após commit, definir TTL e recomputar em falha do cache. Evitar cache compartilhado para permissões e respostas com currículos. Documentos e anexos continuam em armazenamento privado, com chaves e permissões reconciliadas com PostgreSQL.

RabbitMQ distribui trabalho de sincronização. Gravar pedido e outbox na mesma transação. Publicador usa confirmações; consumidores usam ack após commit e deduplicação por organização/eventId. Uma redelivery não pode duplicar OS nem apagar revisão. Retry com espera limitada para indisponibilidade; erro permanente segue para fila de falhas com código sanitizado. Replay autorizado reutiliza o identificador original. Monitorar idade do evento mais antigo, backlog, falhas e estado de cada recurso importado.

## Alternativas e consequências
Executar importação durante a requisição simplifica infraestrutura e amplia risco de timeout. Gravar banco e fila em chamadas independentes permite perder o evento. Outbox reduz essa janela e exige operação de filas, retenção e reconciliação. A aplicação deve continuar consultando dados já gravados durante indisponibilidade do broker.

## Ensaio e aceite
Traduzir DDL e tipos para PostgreSQL, preservar IDs de proprietário, mapear subjects, anexos, fuso e datas. Ensaiar carga em base isolada. Reconciliar por módulo e organização, contagens de arquivos, hashes, chaves órfãs e totais de relatórios. Testar Flyway em base vazia e na versão anterior, replay e falha parcial com Testcontainers. Autorizar a virada após restauração comprovada.
