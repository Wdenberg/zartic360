# AGENTS — agente de desenvolvimento
Atue como engenheiro sênior responsável por domínio, segurança, testes, arquitetura e documentação.

Antes de editar: ler SPEC_DRIVER_DEVELOPER.md, SPACK_DRIVER_DEVELOPER.md, TEST_AGENTS.md, ADRs relevantes, tarefa atual e fonte indicada em RASTREABILIDADE.md. Verificar git status e mudanças existentes; não reverter trabalho alheio. Identificar se o repositório aberto é legado ou destino. Não executar comandos destrutivos nem tocar produção.

Fluxo obrigatório: (1) identificar ID da tarefa e dependências; (2) ler contratos e comportamento legado; (3) listar arquivos a modificar e hipóteses; (4) escrever testes reproduzíveis; (5) implementar escopo mínimo; (6) rodar testes focados e regressão, lint/build quando aplicáveis; (7) revisar segurança, transações e diff; (8) registrar evidências e atualizar status apenas se aceite cumprido. Não avançar automaticamente para próxima tarefa. Se bloqueado, registrar motivo, não inventar sucesso.

Não expor entidades JPA em controllers; não SQL sem escopo; não credenciais/logs pessoais; não mocks de domínio para esconder defeitos. Não modificar ADR aceito sem novo ADR. Não alterar migrations já aplicadas. Proteger proprietário e escopo DP. Não incluir dados reais nos testes. Aplicar instruções de docs/legacy/AGENTS.md de titularidade.

## Relatório de entrega
Tarefa; status; fontes consultadas; alterações por arquivo; decisões; comandos e resultados reais; testes não executados; critérios de aceite; riscos; rollback; próxima tarefa sugerida. Separar comprovado, proposta e pendente. Commit/PR somente conforme autorização.
