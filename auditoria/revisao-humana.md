# Registro da Revisão Humana (Capítulo 10)

- **Revisado por:** João Vitor de Santana Silva
- **Data da revisão:** 2026-12-17
- **Checklist aplicado:** `.agents/skills/revisar-plano/references/checklist.md` (8 itens)
- **USs revisadas:** `LOJA-201` (Básico · v1 e v2 em duas execuções independentes) e `LOJA-246` (Avançado · v2)

---

## 1. Revisão Humana da v1 (`LOJA-201` · entrada `#001`) — Origem da v2

Na primeira execução (`#001`, agente `v1`), a própria auto-revisão do agente marcou **8 de 8**. Ao conferir o plano item por item com `us/LOJA-201-recuperar-senha.md` aberta ao lado, a revisão humana identificou falhas que o agente deixou passar:

| # | Item | Agente (v1 · `#001`) | Revisão Humana (v1) | Achado / Prova na US |
|---|---|---|---|---|
| 1 | Todo CA tem cenário | ok | ok | CA1–CA7 mapeados em C01–C10. |
| 2 | Limites: exato, abaixo e acima | ok | ok | 30 min (29/30/31), 8 chars (7/8/9), 20 chars (19/20/21), letras/números (0/1/2), 3 links/h (2/3/4). |
| 3 | Mensagens idênticas às da US | ok | ok | 7 de 7 mensagens da tabela "Telas e mensagens" conferidas letra por letra. |
| 4 | Nenhuma regra inventada | ok | **falhou** | **Falsa rastreabilidade em C07–C09:** os 3 esquemas citaram `RN4` no título e na rastreabilidade, mas só validaram a mensagem no `Então`, omitindo o redirecionamento à tela de login exigido por `RN4` (*"o cliente é levado à tela de login com a mensagem..."*). Além disso, **C05 contradisse a Dúvida 6 ao PO**: afirmou que `30 minutos` abre `"Criar nova senha"` enquanto a Dúvida 6 perguntava se `30m00s` já expira. |
| 5 | RN cobertas | ok | ok | RN1–RN5 cobertas em C06, C11–C14 (RN4 coberta integralmente apenas em C06). |
| 6 | Passos declarativos | ok | ok (com ressalva) | Sem seletores/URLs/esperas; ressalva de qualidade Gherkin em C11 por embutir nova ação (`ao acessar o novo link...`) dentro do `Então`. |
| 7 | Dados fictícios | ok | ok | Somente contas HML da US e domínio `exemplo.test`. |
| 8 | Lacunas viraram dúvidas ao PO | ok | **falhou** | A Dúvida 6 sobre o instante exato de `30 minutos` contradizia a afirmação categórica de C05, sem justificar pela tabela `"Link com mais de 30 minutos"` da US. |
| **Acertos** | | **8 de 8** | **6 de 8** | **Prova prática de que a autoconferência do agente não substitui a revisão humana.** |

### Decisão de evolução (`v1 → v2` · uma única mudança)
- **Peça corrigida:** `.agents/rules/instruction.md` (versão `v2`) + registro na tabela `## Versões` de `.agents/rules/agente.md` (`v2`).
- **Única regra acrescentada:** *"Rastreabilidade efetiva e sem contradição com dúvidas ao PO: só cite um CA ou RN no título de um cenário se o comportamento desse CA/RN for efetivamente verificado nos passos `Então` (sem incluir RN que não se aplica ao caso), e nunca afirme num cenário uma fronteira ou regra listada como dúvida ao PO sem base textual explícita na US."*

---

## 2. Revisão Humana da v2 — `LOJA-201` (Execução 1 `#002` vs. Execução 2 / T9 `#005`)

Comparação de duas conversas novas independentes rodando exatamente a mesma versão (`agente v2 · instruction v2 · skills v1`), conforme Capítulo 10 ("Rode mais de uma vez"):

| # | Item | Agente | Você · exec. 1 (`#002`) | Você · exec. 2 (`#005` · T9) | Prova na US (`us/LOJA-201-recuperar-senha.md`) |
|---|---|---|---|---|---|
| 1 | Todo CA tem cenário | ok (8/8 em ambas) | ok | ok | Todos os 7 CAs cobertos na rastreabilidade e na Feature: CA1 (login → Recuperar senha), CA2 (e-mail cadastrado), CA3 (não cadastrado com mesma mensagem), CA4 (formato inválido), CA5 (30 min), CA6 (8–20 chars, letra + número), CA7 (uso único). |
| 2 | Limites | ok | ok | ok | Todos os limites numéricos com valor exato, 1 abaixo e 1 acima em `Esquema do Cenário`: 30 min (`29 · 30 · 31`), mín. 8 (`7 · 8 · 9`), máx. 20 (`19 · 20 · 21`), ≥1 letra e ≥1 número (`0 · 1 · 2`), 3 links/hora (`2 · 3 · 4`). |
| 3 | Mensagens | ok | ok | ok | 7 de 7 mensagens da tabela "Telas e mensagens" conferidas caractere por caractere (incluindo acentos, maiúsculas e ausência de ponto final): `"Se o e-mail estiver cadastrado, você receberá um link em instantes"`, `"Informe um e-mail válido"`, `"Link expirado. Solicite um novo"`, `"Link já utilizado"`, `"A senha não atende aos requisitos"`, `"As senhas não conferem"`, `"Senha alterada. Entre com a nova senha"`. |
| 4 | Nada inventado | ok | ok | ok | Todos os 14 cenários citam CA/RN de origem e verificam efetivamente cada item citado no `Então` (incluindo redirecionamento à tela de login + mensagem da RN4). Nenhuma mensagem inventada para RN1, RN2 ou RN3. Limite de 30 min fundamentado literalmente em CA5 (`"vale por 30 minutos. Depois disso"`) e tabela (`"Link com mais de 30 minutos"`). Na exec. 2 (`#005`), a própria rodada 1 pegou `"na última hora"` em C12 (contrariando Dúvida 3) e corrigiu na rodada 2 para `"dentro da mesma hora"`. |
| 5 | RN cobertas | ok | ok | ok | Todas as 5 RNs cobertas: RN1 (invalidação link anterior), RN2 (3 links/h), RN3 (recusa senha anterior), RN4 (login + mensagem), RN5 (confirmação igual/divergente). |
| 6 | Passos declarativos | ok | ok | ok | Feature em `# language: pt`, sem seletores CSS/XPath, IDs de botão, URLs técnicas, cliques técnicos ou esperas de tempo. Ação e asserção bem separadas em RN1 (C10 na exec. 1 / C11 na exec. 2). |
| 7 | Dados fictícios | ok | ok | ok | Exclusivamente as 3 contas HML da US (`cliente.ativo@exemplo.test`, `cliente.novo@exemplo.test`, `cliente.bloqueado@exemplo.test`), os 4 exemplos de senha da US (`abc12345`, `abc1234`, `abcdefgh`, `12345678`) e dados sintéticos no domínio `exemplo.test`. |
| 8 | Dúvidas ao PO | ok | ok | ok | Lacunas reais convertidas em perguntas sem contradição com os cenários: 10 dúvidas na exec. 1 e 9 dúvidas na exec. 2 (ambas cobrindo conta bloqueada, mensagens omitidas de RN1/RN2/RN3, janela de 1h da RN2, profundidade do histórico RN3, expiração durante preenchimento CA5, caracteres especiais CA6, campo vazio CA4 e encerramento de sessões RN4). |
| **Acertos** | | **8 de 8** | **8 de 8** | **8 de 8** | **A v2 corrigiu a falha da v1 sem quebrar nenhum item que já passava.** |

### O que variou entre Exec. 1 (`#002`) e Exec. 2 (`#005`) na v2
- **Permaneceu idêntico:** estrutura de arquivos, 5 seções do plano, total de 14 cenários (`C01`–`C14`), cobertura 100% de CA1–CA7 e RN1–RN5, todos os 3 valores de cada limite numérico, 7/7 mensagens exatas e uso exclusivo de `exemplo.test`.
- **Variou no conteúdo:**
  1. **Numeração/ordem de cenários:** na exec. 1 o cenário feliz dedicado à `RN4` ficou em `C13`; na exec. 2 ficou em `C06` (`CA6, RN4, RN5`).
  2. **Granularidade de RN3:** `Esquema do Cenário` com 2 senhas anteriores na exec. 1 vs. `Cenário` simples com 1 senha anterior na exec. 2.
  3. **Coluna auxiliar `fronteira` nas tabelas `Exemplos`:** presente na exec. 2 (`um abaixo`, `exato`, `um acima`) e ausente na exec. 1.
  4. **Dúvidas secundárias ao PO:** 10 perguntas na exec. 1 vs. 9 perguntas na exec. 2 (todas as lacunas críticas apareceram nas duas).
  5. **Rodadas de revisão:** exec. 1 fechou `8/8` na rodada 1; exec. 2 detectou achado A1 na rodada 1 (`7/8` — `"na última hora"` em C12 vs. Dúvida 3) e corrigiu na rodada 2 (`8/8`), comprovando a regra nova da `v2` funcionando na prática.

---

## 3. Revisão Humana da US Avançada — `LOJA-246` (`#003` · Programa de pontos)

| # | Item | Agente (Rodada 1 → Rodada 2) | Revisão Humana | Prova na US (`us/LOJA-246-programa-de-pontos.md`) |
|---|---|---|---|---|
| 1 | Todo CA tem cenário | ok → ok | ok | CA1 (C01, C02), CA2 (C02, C03), CA3 (C02, C04, C06–C09, C12), CA4 (C02, C09), CA5 (C10–C12), CA6 (C13, C14). |
| 2 | Limites | ok → ok | ok | R$ 1,00 (`R$ 0,99 · R$ 1,00 · R$ 1,01` + `R$ 99,90 · R$ 100,00`), 7 dias (`6 · 7 · 8 dias` + antes da entrega), saldo mín. 500 (`499 · 500 · 501`), qtd. mín. 500 (`400 · 500 · 600`), múltiplos de 100 (`599 · 600 · 601`), teto 50% (`1.700 · 1.800 · 1.900` pts para subtotal R$ 180,00), expiração 12 meses (`11 meses e 29 dias · 12 meses · 12 meses e 1 dia`). |
| 3 | Mensagens | falhou → ok | ok | Rodada 1 flagrou A1 (aspas em textos comportamentais não literais) e corrigiu na Rodada 2. Todas as 6 mensagens/formatos conferidos caractere por caractere, inclusive sinal de menos tipográfico `−` (U+2212): `"Você precisa de pelo menos 500 pontos para resgatar"`, `"Escolha uma quantidade em múltiplos de 100 pontos"`, `"Você pode usar até R$ 90,00 em pontos neste pedido"`, `"Pontos aplicados: −R$ X,XX"`, `"Pontos Loja Exemplo+ −R$ X,XX"`, `"Expiram em DD/MM/AAAA"`. |
| 4 | Nada inventado | falhou → ok | ok | Rodada 1 corrigiu A1. Todos os 15 cenários (C01–C15) citam CA/RN no título e validam efetivamente no `Então`. Cenário C02 reproduz exatamente o exemplo da US (subtotal R$ 180,00, 1.800 pts = −R$ 90,00, frete R$ 20,00, total R$ 110,00, rendimento 90 pts). |
| 5 | RN cobertas | ok → ok | ok | RN1 (C04, C05), RN2 (C12 — FIFO por data de expiração), RN3 (C15 — sem saque/transferência), RN4 (C02, C06–C09), RN5 (C02, C06–C09 — reais com 2 casas decimais). |
| 6 | Passos declarativos | ok → ok | ok | 15 cenários em `# language: pt` estritamente declarativos, sem seletores, URLs técnicas ou esperas. |
| 7 | Dados fictícios | falhou → ok | ok | Rodada 1 flagrou A2 (lotes fictícios de C10/C12 ausentes em `Dados de teste`) e corrigiu na Rodada 2. Somente contas HML da US (`cliente.pontos450@exemplo.test`, `cliente.pontos500@exemplo.test`, `cliente.pontos2350@exemplo.test`) e derivações documentadas em `exemplo.test` (`cliente.pontos499@exemplo.test`, `cliente.pontos501@exemplo.test`). |
| 8 | Dúvidas ao PO | ok → ok | ok | 17 dúvidas altamente relevantes para US avançada (arredondamento quando 50% não é múltiplo de R$ 5,00, dias corridos vs. úteis nos 7 dias, devolução parcial, pontos estornados já vencidos, saldo negativo, acúmulo com cupom, ano bissexto em 12 meses, empate de lotes na RN2). |
| **Acertos** | | **5/8 → 8/8** | **8 de 8** | **Laço de autocorreção em 2 rodadas funcionou integralmente sem quebrar guardrails.** |

---

## 4. Resposta à pergunta do Capítulo 05: "O que o meu agente ainda não garante?"

Mesmo na `v2` com `8 de 8` nas duas USs e `9 de 9` nos testes T1–T9, a experimentação mostrou claramente o que o agente **ainda não garante** (candidatos a futuras versões `v3`, `v4`..., sempre uma mudança por vez):

1. **Determinismo total de redação e ordenação entre execuções independentes:** embora a estrutura e a cobertura se mantenham estáveis (`14 cenários`, `8/8`), a ordem dos cenários, o uso de coluna auxiliar `fronteira` nas tabelas `Exemplos` e o conjunto exato de dúvidas secundárias ao PO variam entre sessões (observado entre `#002` e `#005`).
2. **Preservação estruturada dos achados da Rodada 1 dentro do arquivo final da Rodada 2:** quando a Rodada 2 corrige os achados da Rodada 1 (`#003` e `#005`), a seção `## Achados` do arquivo de revisão passa a registrar `"Nenhum achado pendente nesta rodada"`, resumindo apenas brevemente os achados corrigidos em vez de manter um bloco histórico padronizado com `Onde / Por quê / Correção aplicada` da Rodada 1.
3. **Julgamento de negócio e priorização de produto:** o agente levanta lacunas com alta precisão, mas não consegue decidir quais dúvidas são bloqueantes para a sprint nem substituir a validação humana do analista de QA e do PO. **Toda saída do agente continua sendo rascunho até a revisão e assinatura humana.**
