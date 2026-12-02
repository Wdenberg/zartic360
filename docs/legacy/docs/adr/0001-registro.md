# ADR-0001 · Registro de decisões

**Estado:** adotado para a organização desta documentação. **Data:** 02/12/2026. **Responsável pela manutenção:** equipe de desenvolvimento ZARTIC.

## Contexto
Há uma aplicação em produção no Sites e uma arquitetura de destino distinta. Misturar evidências das duas torna impossível saber se um comando ou controle já existe.

## Decisão
Usar docs/adr/NNNN-assunto.md, com numeração crescente, e manter link no índice. Cada decisão registra título, data, estado, contexto, opções consideradas, decisão, consequências, responsável pelo aceite e verificação. O autor abre PR. Bruno aprova mudanças que afetem controle, acesso ou dados da empresa. Registrar o aceite por referência ao PR ou ata real. Para marcar uma decisão como implementada, indicar commit, teste e ambiente verificado.

## Alternativas e consequências
Notas apenas em chat dificultam vincular o texto à revisão do código. Um documento único dificulta saber qual decisão foi substituída. ADRs curtas preservam o histórico ao custo de manter o índice atualizado.

## Ciclo
Proposta → aceita ou rejeitada. Uma decisão aceita pode ser substituída por outra ADR com links recíprocos. Corrigir erros editoriais no mesmo arquivo. Mudança de arquitetura ganha novo número. A confirmação de implantação fica registrada separadamente do aceite.

## Verificação
Uma pessoa que receba o ZIP deve conseguir localizar todas as decisões pelo índice e distinguir a revisão atual da proposta de destino.
