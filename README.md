# ZARTIC 360° — documentação de desenvolvimento v1.0
Data: 02/12/2026. Base: ZIP v13, revisão declarada 8533c01ed6bef9b3ad743a3ece6af53ce75e7433. Estado: proposta para aceite, não implementação.

## Início
1. Manter ZIP original fora de produção e disponível como referência imutável.
2. Ler SPEC_DRIVER_DEVELOPER.md, AGENTS.md, TEST_AGENTS.md e SPACK_DRIVER_DEVELOPER.md.
3. Revisar docs/ADR e pendências em docs/DECISOES_PENDENTES.md.
4. Executar somente B00 de docs/PLANO_BACKEND.md; registrar evidências antes de B01.
5. Frontend segue plano próprio após contratos estáveis.

## Índice
| Documento | Objetivo |
|---|---|
| SPEC_DRIVER_DEVELOPER.md | Especificação central |
| AGENTS.md / TEST_AGENTS.md | Governança e qualidade |
| SPACK_DRIVER_DEVELOPER.md | Drivers de infraestrutura |
| design.md | Design system preservado |
| docs/REGRAS_DE_NEGOCIO.md | Regras rastreáveis |
| docs/MODELO_DE_DADOS.md | Modelo lógico proposto |
| docs/API_CONTRACTS.md | Contratos REST preliminares |
| docs/INTEGRACAO_AUVO.md | Adaptador e sincronização |
| docs/PLANO_BACKEND.md / PLANO_FRONTEND.md | Backlogs incrementais |
| docs/MIGRATION_PLAN.md | Migração e reconciliação |
| docs/SEGURANCA.md / INFRA_DEPLOY.md | Segurança e operação |
| docs/TEST_PLAN.md | Aceite e evidência |
| docs/RASTREABILIDADE.md | Fonte e testes legados |
| docs/DECISOES_PENDENTES.md | Bloqueios de decisão |
| docs/ADR/ | Decisões propostas |
| docs/legacy/ | Documentação e catálogos originais, sem alteração |

Os contratos e modelo são desenho inicial, não schema executável nem OpenAPI validado. Nenhuma conexão real foi realizada. Não há exportação D1/R2 no ZIP. Não copiar dados pessoais, credenciais ou tokens. A versão do produto permanece a definir; v1.0 é a versão desta documentação.
