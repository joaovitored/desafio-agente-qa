---
name: registrar-auditoria
description: Use ao fim de toda tarefa (geração de plano, análise de plano existente ou encerramento por guardrail/parada) para acrescentar uma nova entrada numerada no fim de auditoria/historico.md com pedido, versões, skills usadas, arquivos lidos e gerados, resultado e pendências.
---
# Registrar auditoria

## Passo a passo
1. Leia `auditoria/historico.md` (se ainda não existir, crie-o com o cabeçalho padrão) para descobrir o número da última entrada (`#001`, `#002`...) e calcule o próximo número sequencial com 3 dígitos.
2. Obtenha a data e hora atual pelo terminal executando `TZ='America/Sao_Paulo' date '+%Y-%m-%d %H:%M'` (o comando passa pela revisão humana no Antigravity).
3. **Regra absoluta de integridade:** acrescente a nova entrada **exclusivamente no FIM** de `auditoria/historico.md`. Nunca apague, trunque ou edite entradas antigas.
4. Preencha todos os campos obrigatórios conforme o modelo abaixo.

## Formato obrigatório da entrada
```markdown
## #<NNN> · <AAAA-MM-DD HH:MM> · <tipo da tarefa> · <ID da US ou escopo>
- Pedido: "<texto exato do pedido do usuário>"
- Versões: agente <vX> · instruction <vX> · skills <vX>
- Skills usadas: <sequência de skills usadas, ex.: gerar-plano-gherkin → revisar-plano (2 rodadas) → registrar-auditoria>
- Leu: <lista de arquivos lidos separados por " · ">
- Criou: <lista de arquivos criados ou "nenhum">
- Alterou: <lista de arquivos alterados com motivo ou "nenhum">
- Checklist: <resultado por rodada, ex.: rodada 1 = 7 de 8 (falhou item 2) · rodada 2 = 8 de 8, ou "não aplicável">
- Suposições feitas: <nenhuma ou descrição> · Dúvidas ao PO: <quantidade ou "não aplicável">
- Situação: <pronto para revisão humana | precisa de nova versão | bloqueado por guardrail | aguardando definição humana> · Aprovação humana: [pendente]
```
