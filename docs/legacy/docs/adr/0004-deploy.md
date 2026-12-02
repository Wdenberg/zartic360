# ADR-0004 · Build e deploy em contêineres

**Estado:** proposta para a migração. **Data:** 02/12/2026. **Aceite:** Infra e Bruno para produção.

## Contexto e alternativa
A v13 é empacotada para Workers. Copiar seu build para Nginx não cria uma API Spring. Manter a hospedagem atual reduz esforço imediato. A solução solicitada separa a SPA, API e serviços de dados em infraestrutura sob conta da empresa.

## Decisão de destino

| Serviço | Build e runtime | Verificação operacional |
|---|---|---|
| frontend | Estágio Node com lockfile, testes e build React. Copiar saída estática ao estágio Nginx sem dependências de desenvolvimento | Rota profunda da SPA retorna index.html. Rotas /api mantêm códigos da API. Assets com hash têm cache longo; index.html revalida |
| api | Compilar com JDK 25 e wrapper versionado, testar, copiar JAR ao runtime Java 25 mínimo como usuário sem privilégios. Fixar Spring Boot 4.2.0 e verificar BOM | Separar liveness e readiness. Encerramento gracioso para tráfego e consumidores. Logs sem dados pessoais |
| postgres, redis, rabbitmq | Imagens com versão e digest homologados, rede privada e volumes necessários; configuração por ambiente | Banco persistente com restauração ensaiada. Saúde e métricas internas. Broker com filas duráveis e mensagens persistentes |

No destino proposto, Nginx recebe HTTPS ou fica atrás de ingress corporativo com TLS, encaminha /api ao serviço interno e aplica fallback da SPA apenas a rotas de interface. Validar cabeçalhos encaminhados somente do proxy confiável. Injetar segredos no runtime. Variáveis de build da SPA são públicas. Usar .dockerignore para excluir .env, .git, dumps e node_modules.

## Publicação e retorno
1. CI executa testes e cria imagens vinculadas ao commit. Promover os mesmos digests da homologação à produção.
2. Fazer e validar backup; aplicar Flyway com job único. Migrações expansivas devem funcionar com versão antiga e nova. Remover colunas apenas em release posterior à retirada dos leitores antigos.
3. Subir nova API, verificar readiness, publicar SPA e testar sessão, permissões, anexo e relatório com perfil controlado. Confirmar processamento de uma mensagem.
4. Em falha, parar promoção e retornar aos digests anteriores quando o schema for compatível. Preservar gravações após a virada. Restauração de backup ou reconciliação exige decisão de Bruno sobre janela e perda potencial.

## Consequências e aceite
Build multi-stage reduz conteúdo do runtime. A empresa assume backups, atualizações, disponibilidade e recuperação. Entregar a Bruno o inventário de contas, recursos, digests e procedimento de revogação do colaborador. A v13 exportada não fornece os Dockerfiles desta arquitetura.

[Requisitos oficiais do Spring Boot](https://docs.spring.io/spring-boot/system-requirements.html)
