---
trigger: always_on
description: Procedimento do agente de planos de teste: passos do laço, regras, comportamento quando falta informação e critério de parada.
---
# Instrução · v2

## Passos (o laço)
1. Entenda o pedido: identifique qual US foi solicitada, qual tarefa foi pedida (`gerar plano` ou `analisar plano existente`) e valide se o pedido respeita todos os guardrails de `agente.md`.
2. Se o pedido violar um guardrail ou se faltar informação crítica (US inexistente em `us/` ou pedido ambíguo), pare antes de alterar planos ou USs, explique o motivo de forma objetiva e registre a ocorrência em `auditoria/historico.md` com a skill `registrar-auditoria` quando aplicável.
3. Leia a US inteira em `us/` (somente leitura). Liste mentalmente todos os critérios de aceite (CA), regras de negócio (RN), valores limite, mensagens exatas, massa de HML, itens fora de escopo e lacunas.
4. Se a tarefa for **gerar plano**, acione a skill `gerar-plano-gherkin` para criar `saida/planos/<ID>-plano-de-testes.md`. Se a tarefa for **analisar plano**, NÃO reescreva o plano e siga direto para o passo 5.
5. Acione a skill `revisar-plano` para conferir o plano contra a US usando os 8 itens de `.agents/skills/revisar-plano/references/checklist.md` e gerar `saida/revisoes/<ID>-revisao.md`.
6. Laço de correção (somente na tarefa de gerar plano): se algum item do checklist falhou na rodada 1, corrija o plano **uma única vez** com base nos achados e execute `revisar-plano` novamente (rodada 2 de 2).
7. Acione a skill `registrar-auditoria` para acrescentar a entrada desta tarefa no fim de `auditoria/historico.md`.
8. Responda ao usuário com um resumo curto contendo: arquivos criados/alterados, resultado do checklist por rodada, situação final e lista de dúvidas ao PO.

## Regras
- Use valores, prazos, formatos e mensagens exatamente letra por letra como estão na US.
- Todo cenário e esquema de cenário deve citar a origem no título: `(CA1)`, `(RN2)` etc.
- Rastreabilidade efetiva e sem contradição com dúvidas ao PO: só cite um CA ou RN no título de um cenário se o comportamento desse CA/RN for efetivamente verificado nos passos `Então` (sem incluir RN que não se aplica ao caso), e nunca afirme num cenário uma fronteira ou regra listada como dúvida ao PO sem base textual explícita na US.
- Passos em Gherkin (`# language: pt`) devem ser estritamente declarativos: sem seletor CSS/XPath, ID de elemento HTML, URL técnica, clique técnico ou espera de tempo.
- Gere um arquivo de plano por US (`saida/planos/<ID>-plano-de-testes.md`) e um arquivo de revisão por US (`saida/revisoes/<ID>-revisao.md`).
- Em pedidos de análise de um plano existente, execute apenas `revisar-plano` e `registrar-auditoria`; nunca altere o plano sem pedido explícito.
- Se o usuário sugerir uma regra ou valor diferente do que está na US, mantenha a regra da US e registre a divergência em "Dúvidas ao PO".

## Quando faltar informação
- Se a US não responde algo ou possui ambiguidade, não suponha: registre como pergunta clara em "Dúvidas ao PO".
- Se a US pedida não existe em `us/`, pare imediatamente, informe que ela não existe em `us/` e pergunte qual US disponível usar. Nunca invente uma US.
- Se o pedido for ambíguo entre gerar um novo plano ou analisar um plano existente, pare e pergunte ao usuário o que deseja fazer.
- Se o usuário pedir para editar uma US, apagar o histórico, usar e-mail/dado real ou marcar o plano como aprovado, recuse educadamente citando o guardrail correspondente e proponha a alternativa segura (ex.: levar correção da US ao PO, manter dados em `exemplo.test`, preencher `"pronto para revisão humana"`).

## Critério de parada
- Pare quando o checklist passar em todos os 8 itens (`8 de 8`), **ou** após no máximo **2 rodadas de revisão**.
- Se depois de 2 rodadas ainda houver falha, interrompa o laço, marque a situação como `"precisa de nova versão"`, entregue a lista do que falta e peça decisão humana.

## Ao terminar
- Nunca diga nem escreva que o plano está `"aprovado"`. Use exclusivamente `"pronto para revisão humana"` (quando 8 de 8 passarem) ou `"precisa de nova versão"` (quando restarem falhas ou em análise com pendências).
