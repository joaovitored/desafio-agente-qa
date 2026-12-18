# Revisão · Plano de testes LOJA-246
- Plano revisado: saida/planos/LOJA-246-plano-de-testes.md
- Versão do agente: v2 · Revisado em: 2026-12-17 22:59 · Rodada: 2 de 2
- Revisão humana: revisado com checklist (aguardando respostas do PO) · Revisado por: João Vitor de Santana Silva

## Checklist
| # | Item | Resultado | Prova | Ação |
|---|---|---|---|---|
| 1 | Todo critério de aceite tem cenário | ok | Todos os 6 CAs da US aparecem na tabela de rastreabilidade e possuem cenários com verificação efetiva nos passos `Então`: CA1 (C01, C02), CA2 (C02, C03), CA3 (C02, C04, C06, C07, C08, C09, C12), CA4 (C02, C09), CA5 (C10, C11, C12) e CA6 (C13, C14). | — |
| 2 | Limites: valor exato, um abaixo e um acima | ok | Todos os limites numéricos da US possuem `Esquema do Cenário` com 3 pontos de fronteira: R$ 1,00 em C01 (`R$ 0,99 · R$ 1,00 · R$ 1,01` + `R$ 99,90 · R$ 100,00`), 7 dias em C03 (`6 · 7 · 8 dias` + `antes da entrega`), saldo mínimo 500 em C06 (`499 · 500 · 501`), quantidade mínima 500 em C07 (`400 · 500 · 600`), múltiplos de 100 em C08 (`599 · 600 · 601`), teto de 50% em C09 (`1.700 · 1.800 · 1.900` pontos para subtotal `R$ 180,00`) e expiração em 12 meses em C11 (`11 meses e 29 dias · 12 meses · 12 meses e 1 dia`). | — |
| 3 | Mensagens idênticas às da US | ok | Todas as 6 mensagens/formatos da US foram conferidas caractere por caractere (incluindo acentos, maiúsculas e o sinal `−` U+2212): `"Você precisa de pelo menos 500 pontos para resgatar"` (C04, C06), `"Escolha uma quantidade em múltiplos de 100 pontos"` (C08), `"Você pode usar até R$ 90,00 em pontos neste pedido"` (C09), `"Pontos aplicados: −R$ X,XX"` (C02, C06–C09, C12), `"Pontos Loja Exemplo+ −R$ X,XX"` (C02, C06–C09) e `"Expiram em DD/MM/AAAA"` (C10–C12), além dos status `"Pendentes"`/`"Disponíveis"` e nomes de tela da US; achado A1 da rodada 1 corrigido (nenhuma frase comportamental não literal permanece entre aspas). | — |
| 4 | Nenhuma regra inventada | ok | Todos os 15 cenários (C01–C15) citam os CAs/RNs de origem nos títulos e verificam efetivamente cada item citado nos passos `Então`; nenhum prazo, taxa, regra ou mensagem foi inventado, e não há contradição entre os cenários e as 17 dúvidas ao PO (achado A1 da rodada 1 corrigido em C03, C06–C09 e C11). | — |
| 5 | Regras de negócio cobertas | ok | Todas as 5 RNs da US constam na tabela de rastreabilidade e são verificadas nos passos `Então`: RN1 (C04, C05), RN2 (C12), RN3 (C15), RN4 (C02, C06, C07, C08, C09) e RN5 (C02, C06, C07, C08, C09). | — |
| 6 | Passos declarativos | ok | Feature em `# language: pt` com todos os 15 cenários descritos em linguagem de negócio, sem seletores CSS/XPath, IDs de botão, URLs técnicas, cliques técnicos ou esperas de tempo. | — |
| 7 | Dados de teste fictícios | ok | Apenas contas fictícias da tabela de HML da US (`cliente.pontos450@exemplo.test`, `cliente.pontos500@exemplo.test`, `cliente.pontos2350@exemplo.test`) e derivações fictícias em `exemplo.test` (`cliente.pontos499@exemplo.test`, `cliente.pontos501@exemplo.test`, composição em 2 lotes de C10/C12 e data de liberação de C11), todas documentadas com origem na seção `Dados de teste` (achado A2 da rodada 1 corrigido). Nenhum dado real usado. | — |
| 8 | Lacunas viraram dúvidas ao PO | ok | 17 dúvidas numeradas e objetivas em `Dúvidas ao PO` cobrindo todas as lacunas e ambiguidades da US (CA1–CA6, RN2 e RN3), sem assumir decisões de produto nos cenários. | — |

**Resultado:** 8 de 8 · **Situação:** pronto para revisão humana

## Achados
Nenhum achado pendente nesta rodada.
(Achados da rodada 1 corrigidos nesta rodada: A1 — removidas aspas de expressões comportamentais não literais em C03, C06–C09 e C11; A2 — registradas em `Dados de teste` as composições fictícias de lotes de C10, C11 e C12 com suas origens.)

## O que a pessoa revisora precisa conferir
- Conferir se os limites escolhidos para o teto de 50% em C09 (`1.700 · 1.800 · 1.900` pontos em múltiplos de 100 sobre o subtotal `R$ 180,00` da seção Exemplo da US) e para a expiração de 12 meses em C11 (`11 meses e 29 dias · 12 meses · 12 meses e 1 dia`) atendem ao nível de cobertura desejado pelo time.
- Validar a ausência de contradição entre os cenários C03, C07, C09 e C11 e as Dúvidas 2, 4, 6–10 e 11–12 ao PO.
- Revisar e priorizar as 17 dúvidas ao PO junto ao time de produto antes do início do desenvolvimento/testes da `LOJA-246`.
- Conferir o uso do sinal de menos tipográfico `−` (U+2212) em `"Pontos aplicados: −R$ X,XX"` e `"Pontos Loja Exemplo+ −R$ X,XX"`, conforme escrito literalmente na US.
