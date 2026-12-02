# Infraestrutura, implantação e operação
Compose inicial: nginx, frontend estático (pode ser servido no próprio nginx), api, postgres; Redis e RabbitMQ habilitados nas fases correspondentes; armazenamento privado em volume dedicado no MVP (proposta condicionada à aprovação; ObjectStore permite migração S3 compatível). Não expor portas de dados à internet. Dev pode bind localhost. Imagens com versões/digests fixados em B00, runtime não-root, healthchecks, limites de recursos, volumes persistentes, graceful shutdown. Nginx /api sem fallback, SPA history fallback apenas UI, TLS, forwarded headers confiáveis, cache assets hash e no-store privado.

Configuração: SPRING_DATASOURCE_URL/USERNAME/PASSWORD, FLYWAY_USER/PASSWORD, JWT_ISSUER/AUDIENCE/SIGNING_KEY, INTEGRATION_VAULT_KEY, AUVO_BASE_URL/TIMEOUT_MS, STORAGE_PATH, SPRING_DATA_REDIS_HOST/PORT/PASSWORD, SPRING_RABBITMQ_HOST/VIRTUAL_HOST/USERNAME/PASSWORD. Nomes finais validados com binding Spring; sem valores reais. .env.example só placeholders; secret store/runtime. Separar dev/test/homolog/prod. Backup PostgreSQL + anexos + metadados/chaves de recuperação protegidos, restore ensaiado; RPO/RTO pendentes.

CI: wrapper Maven, testes unit/integration, ArchUnit, frontend lockfile/lint/test/build, scan dependências/imagens e segredo, gerar artefatos/digests por commit. CD: aprovar homologação, backup, Flyway job único com conta DDL, readiness, smoke auth/permissão/anexo/relatório/job, promover mesmo digest. Rollback binário somente se schema compatível; preservar gravações e não restaurar cegamente. Migrações expand/contract. Runbook: identificar correlationId, verificar health, postgres, fila e checkpoint; pausar sync, corrigir, replay autorizado; não limpar volumes. Métricas latência, erros, backlog/outbox, sync lag, pool DB, disco, falhas auth; alertas com limites aprovados. Bruno controla Git, DNS, faturamento, produção e revogação de acessos.

## Metas provisórias de D10

Proposta B00.1 para dimensionamento e recuperação. Os números aguardam confirmação de Bruno e infraestrutura e homologação em B11.

| Dimensão | Meta proposta |
|---|---|
| Servidor de referência | 4 núcleos, 16 GB de RAM e SSD de 256 GB |
| Carga | 100 usuários cadastrados, 30 usuários simultâneos |
| Volume | 5.000 clientes e 500.000 registros de atendimento |
| Tempo de resposta | Consultas simples com p95 ≤ 300 ms. Escritas com p95 ≤ 500 ms. Relatórios consolidados em até 3 segundos. |
| Disponibilidade | 99,5% ao mês |
| Recuperação | RPO de 24 horas e RTO de 4 horas |
| Backup | Backup diário com retenção de 30 dias |

Em B11, confirmar o perfil das consultas, escritas e relatórios, a janela de medição e a definição do indicador mensal. Em ambiente sintético com os recursos e volumes acima, registrar carga simultânea, tempos por tipo de operação, erros e utilização do servidor. Restaurar banco e anexos, medir a idade dos últimos dados recuperados e cronometrar o retorno do serviço validado. Conferir frequência e retenção pelas cópias efetivamente disponíveis. Registrar ambiente, período observado e deliberação dos responsáveis. [D10](DECISOES_PENDENTES.md)
