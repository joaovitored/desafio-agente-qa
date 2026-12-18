# USs fictícias · base para os exercícios

> **Material de treinamento: tudo aqui é fictício.** A "Loja Exemplo" (loja-exemplo.test), as contas, os pedidos, os valores e os IDs foram criados para a Academia de QE. Nenhum dado é real.

Seis histórias de usuário da mesma loja fictícia da LOJA-142 (`../artefatos/US-checkout-cupom.md`). Todas seguem o mesmo molde: contexto, história, critérios de aceite (CA), regras de negócio (RN), massa de HML, fora de escopo, telas e mensagens.

| US | Funcionalidade | Nível | Bom para treinar |
|---|---|---|---|
| [LOJA-201](LOJA-201-recuperar-senha.md) | Recuperar senha por e-mail | básico | mensagens exatas, regra de senha, prazo de 30 min |
| [LOJA-214](LOJA-214-lista-de-desejos.md) | Lista de desejos | básico | limite de 50 itens, usuário logado e não logado, estoque |
| [LOJA-227](LOJA-227-avaliar-produto.md) | Avaliar produto comprado | intermediário | limites de texto (10 e 500), pré-condição do pedido, moderação |
| [LOJA-233](LOJA-233-solicitar-devolucao.md) | Solicitar devolução | intermediário | prazo em dias corridos, upload de fotos, exceção por categoria |
| [LOJA-246](LOJA-246-programa-de-pontos.md) | Programa de pontos | avançado | cálculos, arredondamento, limite de 50%, expiração |
| [LOJA-259](LOJA-259-agendar-entrega.md) | Agendar entrega | avançado | datas D+2 a D+10, feriados, horário de corte, capacidade |

## Como usar

- **Exercício 2 (Conserte a instrução):** cada dupla escolhe uma US, escreve a instrução do agente com os 5 blocos (papel, objetivo, passos, regras e formato) e o checklist da saída boa para essa US.
- **Gerar cenários:** peça cenários em Gherkin, uma tabela CA → cenário e as dúvidas ao PO. Depois confira a saída contra a US.
- **Mesma instrução, outra US:** rode a instrução de uma US em outra. O que precisou mudar?

Toda US tem lacunas de propósito: regras que não dizem tudo, ou que conflitam entre si. O certo é a IA (e você) **levantar a dúvida ao PO**, e não inventar a regra.

Gabarito do instrutor, com os limites e as lacunas de cada US: `../gabarito/USs-ficticias-pontos-de-atencao.md`.
