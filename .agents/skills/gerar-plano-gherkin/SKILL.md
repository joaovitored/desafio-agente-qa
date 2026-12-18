---
name: gerar-plano-gherkin
description: Use quando pedirem para gerar ou criar o plano de testes em Gherkin de uma US da pasta us/. Gera saida/planos/<ID>-plano-de-testes.md com escopo, rastreabilidade CA/RN → cenário, feature em Gherkin (pt), dados de teste fictícios e dúvidas ao PO.
---
# Gerar plano de testes em Gherkin

## Passo a passo
1. Leia integralmente o arquivo da US em `us/` (somente leitura) e identifique:
   - ID, título e caminho exato da US;
   - itens dentro e fora de escopo (usando a seção "Fora de escopo" da US);
   - todos os critérios de aceite (`CA1`, `CA2`...) e todas as regras de negócio (`RN1`, `RN2`...);
   - todos os limites numéricos presentes na US (valores monetários, prazos, tamanhos, quantidades, percentuais, horários);
   - todas as mensagens exatas da seção "Telas e mensagens" e do corpo da US;
   - toda a massa de HML fictícia fornecida pela US;
   - lacunas, ambiguidades ou conflitos que a US não responde.
2. Monte a tabela de **Rastreabilidade** ligando cada `CA` e cada `RN` a pelo menos um cenário (`C01`, `C02`...). Se alguma RN não exigir cenário próprio, explique explicitamente o motivo na tabela.
3. Escreva a seção **Feature** em Gherkin com `# language: pt`:
   - cite no título de cada cenário/esquema os CAs e RNs cobertos, ex.: `Cenário: C01 · Recuperar senha com e-mail cadastrado (CA2)`;
   - para cada limite numérico identificado, utilize `Esquema do Cenário` com tabela `Exemplos` cobrindo o **valor exato**, **um abaixo** e **um acima**;
   - copie mensagens e valores **exatamente** como estão escritos na US;
   - escreva passos estritamente declarativos (focados no comportamento do usuário e do negócio, sem seletores CSS/XPath, IDs de botão, URLs técnicas ou esperas de tempo).
4. Preencha a seção **Dados de teste** usando exclusivamente a massa de HML da US e e-mails/domínios fictícios em `exemplo.test`, sempre informando a origem de cada dado.
5. Preencha a seção **Dúvidas ao PO** com perguntas numeradas e objetivas para tudo que a US deixou em aberto ou ambíguo, sem inventar respostas.
6. Obtenha a data e hora atual pelo terminal (`TZ='America/Sao_Paulo' date '+%Y-%m-%d %H:%M'`) para preencher o cabeçalho do plano.
7. Siga rigorosamente a estrutura e formatação do modelo em `examples/exemplo-plano.md`.

## Regras de nome e versionamento
- Salve sempre em `saida/planos/<ID>-plano-de-testes.md` (ex.: `saida/planos/LOJA-201-plano-de-testes.md`).
- Se o arquivo já existir (por exemplo, numa nova versão do agente ou correção da rodada 2), atualize o arquivo mantendo o mesmo nome padrão, atualize o campo `Versão do agente` e `Gerado em` no cabeçalho e registre a alteração na entrada correspondente de `auditoria/historico.md`.
