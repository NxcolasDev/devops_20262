# Trabalho em Aula — Aula 14: Chaos Engineering e DevOps Guardian

**Aluno:** Nicolas de Jesus Silva
**RA:** 6325171
**Data do registro:** 10/12/2026

## Parte 1 — Chaos e governance

| Requisito | Status | Registro |
|---|---|---|
| Experimento 1: matar container e medir recuperacao | Pendente | Nao foi executado; o Docker daemon local nao estava disponivel durante a verificacao. RTO nao medido. |
| Experimento 2: notifications indisponivel e degradacao graceful | Pendente | Nao executado; status HTTP e resultado do pedido nao medidos. |
| Experimento 3: reinicio do sistema completo | Pendente | Nao executado; RTO total nao medido. |
| Game Day report | Pendente | Sem resultados reais para registrar. |
| Branch protection | Pendente | Nao configurada/verificada no GitHub; screenshot nao disponivel. |
| CODEOWNERS, PR template e CONTRIBUTING | Pendente | Nao ha evidencia registrada nesta entrega. |
| Conventional commits workflow | Pendente | Nao ha evidencia de configuracao ou execucao nesta aula. |

## Parte 2 — DevOps Guardian

- Instruction prompt e design do agente: pendentes.
- Schemas OpenAPI e Lambdas `analyze_pr`, `detect_drift` e `generate_runbook`: pendentes.
- Teste local do agente: nao executado; nao ha saida para anexar.
- Workflow de review de PR e knowledge base: pendentes.
- Integracao AWS Bedrock: nao configurada nem executada.

## Evidencias e observacoes

Nao foram realizados experimentos de falha nem configuracao AWS/GitHub nesta entrega. Por isso, nao informo valores de RTO, saidas de Lambda ou screenshots como se fossem resultados reais. Para concluir, e necessario executar os tres experimentos em ambiente local funcional, registrar os tempos observados, criar os artefatos de governance e testar o agente localmente; o uso de Bedrock depende de acesso e permissao validos no ambiente AWS.
