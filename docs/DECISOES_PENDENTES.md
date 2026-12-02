# Decisões pendentes — gates
| ID | Decisão | Responsável sugerido | Gate |
|---|---|---|---|
| D01 | Baseline técnica consolidada. BOM, runner, dependências e digests verificados. D01 e ADR-002/010 aceitos em 02/12/2026 | técnico | B00 |
| D02 | Monólito hexagonal modular, contratos, pacote e API consolidados em ADR-003/014. D02 aceita em 02/12/2026 | técnico | B00 para decisão, B01 para verificação |
| D03 | ADR-005 aceito tecnicamente em 02/12/2026. JWT de 15 minutos e sessão absoluta de sete dias (168 horas) desde o login, sem extensão por refresh. Permanecem pendentes o provisionamento inicial do proprietário, recuperação de senha, MFA e demais parâmetros não homologados de credenciais e operação. [ADR-005](ADR/ADR-005.md) | Bruno + técnico | B02 |
| D04 | Matriz de perfis e delegação; organizações e troca de tenant | Bruno | B02 |
| D05 | Limites Auvo, campos reais de status, encerramento e SLA | operação + técnico | B04/B07 |
| D06 | Retenção idempotency keys, jobs, retry e replay | técnico | B05 |
| D07 | Feriados locais e calendário por contrato, confirmação 48h/4h | operação | B07 |
| D08 | Volume privado ou object store, varredura, tamanho e retenção | Bruno + infra | B08 |
| D09 | LGPD, critérios de triagem, revisão de equidade, fontes e acesso DP | Bruno + RH/privacidade | B09 |
| D10 | Metas provisórias de capacidade, latência, disponibilidade e recuperação documentadas. Pendente de confirmação e homologação | Bruno + infra | B00 para proposta, B11 para validação |
| D11 | Export D1/R2, chaves, janela, rollback e homologação | Bruno + infra | B12 |
| D12 | Gmail direto e fechamento de OS: fora do escopo inicial | Bruno + operação | futuro |

O [encerramento B00.1](B00_ENCERRAMENTO.md) reúne as evidências de D01/D02 e o aceite da reprogramação de T29. Os valores e o método de validação de D10 estão no [plano de infraestrutura](INFRA_DEPLOY.md#metas-provisórias-de-d10).

Nenhuma decisão acima foi considerada aprovada automaticamente. Registrar aceite real em ADR, com data/responsável e referência. Não incluir dados ou segredos de produção na documentação.
