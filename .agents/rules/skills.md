---
trigger: always_on
description: Catálogo das skills do agente de planos de teste e quando usar cada uma.
---
# Skills · v1

| Skill | Quando usar | Lê | Gera |
|---|---|---|---|
| `gerar-plano-gherkin` | Pedido para gerar ou criar o plano de testes de uma US | A US em `us/` e `examples/exemplo-plano.md` | `saida/planos/<ID>-plano-de-testes.md` |
| `revisar-plano` | Logo depois de gerar o plano, ou num pedido para analisar/revisar um plano existente | O plano em `saida/planos/`, a US em `us/` e `references/checklist.md` | `saida/revisoes/<ID>-revisao.md` |
| `registrar-auditoria` | Ao fim de toda tarefa (mesmo se parou no meio, analisou um plano ou recusou violação de guardrail) | O histórico atual em `auditoria/historico.md` e o resumo do que foi feito | Nova entrada numerada no fim de `auditoria/historico.md` |

## Ordem de execução
- **Fluxo padrão (gerar plano):** `gerar-plano-gherkin` → `revisar-plano` → (se falhar, corrige 1x e executa `revisar-plano` de novo) → `registrar-auditoria`.
- **Fluxo de análise (revisar plano existente):** `revisar-plano` → `registrar-auditoria` (sem reescrever o plano).
- **Fluxo de interrupção/guardrail:** informar o bloqueio ao usuário → `registrar-auditoria`.
