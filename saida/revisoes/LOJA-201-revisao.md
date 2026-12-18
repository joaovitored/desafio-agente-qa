# Revisão · Plano de testes LOJA-201
- Plano revisado: saida/planos/LOJA-201-plano-de-testes.md
- Versão do agente: v2 · Revisado em: 2026-12-17 23:10 · Rodada: 2 de 2
- Revisão humana: revisado com checklist (aguardando respostas do PO) · Revisado por: João Vitor de Santana Silva

## Checklist
| # | Item | Resultado | Prova | Ação |
|---|---|---|---|---|
| 1 | Todo critério de aceite tem cenário | ok | Todos os 7 CAs da US aparecem na tabela de rastreabilidade e possuem cenários correspondentes: CA1 (C01), CA2 (C02), CA3 (C03), CA4 (C04), CA5 (C05), CA6 (C06–C09) e CA7 (C10). | — |
| 2 | Limites: valor exato, um abaixo e um acima | ok | Todos os limites numéricos da US têm Esquema do Cenário com 3 valores: 30 minutos em C05 (29, 30, 31 minutos), mínimo de 8 caracteres em C07 (7, 8, 9), máximo de 20 caracteres em C08 (19, 20, 21), composição mínima de 1 letra e 1 número em C09 (0, 1, 2 letras e 0, 1, 2 números) e 3 links por hora em C12 (2, 3, 4). | — |
| 3 | Mensagens idênticas às da US | ok | Todas as 7 mensagens da tabela "Telas e mensagens" conferidas letra por letra em C02, C03, C04, C05, C06, C07, C08, C09, C10 e C14 (`"Se o e-mail estiver cadastrado, você receberá um link em instantes"`, `"Informe um e-mail válido"`, `"Link expirado. Solicite um novo"`, `"Link já utilizado"`, `"A senha não atende aos requisitos"`, `"As senhas não conferem"` e `"Senha alterada. Entre com a nova senha"`). | — |
| 4 | Nenhuma regra inventada | ok | Todos os 14 cenários (C01–C14) citam CA/RN de origem no título e verificam efetivamente cada CA/RN citado nos passos `Então` (inclusive redirecionamento ao login e mensagem da RN4 em C06–C09 e validade de 30 minutos em C05 baseada em "O link vale por 30 minutos. Depois disso..." e "Link com mais de 30 minutos"); nenhuma mensagem foi inventada para RN1, RN2 ou RN3. | — |
| 5 | Regras de negócio cobertas | ok | Todas as 5 RNs da US estão na tabela de rastreabilidade e cobertas em cenários: RN1 (C11), RN2 (C12), RN3 (C13), RN4 (C06–C09) e RN5 (C06, C14). | — |
| 6 | Passos declarativos | ok | Nenhum passo Gherkin em C01–C14 usa seletor CSS/XPath, ID de botão/elemento, URL técnica, clique técnico ou espera de tempo. | — |
| 7 | Dados de teste fictícios | ok | Somente as 3 contas de HML da US (`cliente.ativo@exemplo.test`, `cliente.novo@exemplo.test`, `cliente.bloqueado@exemplo.test`), endereços fictícios em `exemplo.test` e senhas fictícias (incluindo os 4 exemplos da US). Nenhum dado real. | — |
| 8 | Lacunas viraram dúvidas ao PO | ok | Todas as lacunas da US estão em 9 perguntas numeradas em "Dúvidas ao PO" sem contradição com os cenários; o achado A1 da rodada 1 foi corrigido em C12 (`"dentro da mesma hora"`), eliminando qualquer pressuposição sobre janela móvel vs. hora cheia (Dúvida 3). | — |

**Resultado:** 8 de 8 · **Situação:** pronto para revisão humana

## Achados
Nenhum achado pendente nesta rodada.

## O que a pessoa revisora precisa conferir
- Validar com o PO as 9 perguntas de "Dúvidas ao PO", em especial: comportamento da conta bloqueada (`cliente.bloqueado@exemplo.test`), mensagens ausentes para RN1, RN2 e RN3, janela de 1 hora da RN2 e tamanho do histórico de senhas da RN3.
- Confirmar a rastreabilidade efetiva em C06–C09 (todos validam o redirecionamento à tela de login e a mensagem exata da RN4) e a coerência de C05 com a US (30 minutos válido; 31 minutos expirado com base em "O link vale por 30 minutos. Depois disso..." e "Link com mais de 30 minutos").
- Confirmar a correção do achado A1 da rodada 1 em C12 (`"dentro da mesma hora"`, neutro quanto à Dúvida 3).
