# LOJA-227 · Avaliar produto comprado

> **Material de treinamento: tudo aqui é fictício.** A "Loja Exemplo" (loja-exemplo.test), os pedidos, os produtos e o ID LOJA-227 foram criados para a Academia de QE.

| Campo | Valor |
|---|---|
| Tipo | História de usuário |
| ID | LOJA-227 (fictício) |
| Épico | Catálogo e descoberta |
| Status | Pronta para refinamento |
| Prioridade | Média |
| Componentes | Front-end de pedidos e de produto · serviço de avaliações (`avaliacao-service`) · moderação |
| Ambiente de homologação | https://hml.loja-exemplo.test |

---

## Contexto

Os clientes pedem avaliações de quem já comprou antes de decidir a compra. A Loja Exemplo vai permitir que quem recebeu um produto dê uma nota, escreva um comentário e anexe fotos. Toda avaliação passa por moderação antes de aparecer na página do produto.

## História

**Como** cliente que recebeu um produto da Loja Exemplo,
**quero** avaliar esse produto com nota e comentário,
**para** ajudar outros clientes a decidir a compra.

## Critérios de aceite

- **CA1**: Só um cliente com pedido **entregue** do produto vê o botão **Avaliar produto**, na tela do pedido.
- **CA2**: A nota, de **1 a 5 estrelas**, é obrigatória. Sem nota: "Escolha uma nota de 1 a 5".
- **CA3**: O comentário é opcional e aceita no máximo **500 caracteres**. O contador mostra "X/500" e não deixa digitar além de 500.
- **CA4**: Se houver comentário, ele precisa ter pelo menos **10 caracteres**. Com 1 a 9 caracteres: "O comentário precisa ter pelo menos 10 caracteres".
- **CA5**: Cada cliente faz **uma avaliação por produto**. Ele pode editar a avaliação em até **30 dias após publicar**. Depois disso, o botão **Editar** some.
- **CA6**: Ao enviar, a avaliação fica com o status "Em análise". Depois de aprovada pela moderação, aparece na página do produto em até **24 horas**.
- **CA7**: Um comentário com palavra da lista bloqueada é recusado na hora, com a mensagem "Seu comentário não segue as regras da comunidade".

## Regras de negócio

- **RN1**: A página do produto mostra a **média das notas** com uma casa decimal, arredondada (ex.: 4,3).
- **RN2**: A página do produto mostra a quantidade de avaliações publicadas (ex.: "128 avaliações").
- **RN3**: Avaliações recusadas pela moderação não entram na média.
- **RN4**: O nome do cliente aparece abreviado na avaliação: primeiro nome e inicial do sobrenome.

### Pedidos de HML (fictícios)

| Pedido | Produto | Situação |
|---|---|---|
| PED-1001 | Garrafa térmica 1 L | entregue |
| PED-1002 | Mochila de notebook | em transporte |
| PED-1003 | Luminária de mesa | cancelado |
| PED-1004 | Garrafa térmica 1 L | entregue (mesmo cliente do PED-1001) |

Palavra da lista bloqueada para teste: `palavrabloqueada`.

## Fora de escopo

- Responder ou curtir avaliações de outros clientes.
- Painel de moderação (o time de moderação já usa uma ferramenta interna).
- Avaliação do vendedor ou da entrega.

## Telas e mensagens

**Telas:** "Meus pedidos" › detalhe do pedido › "Avaliar produto" · página do produto › bloco "Avaliações".

| Situação | Mensagem exibida |
|---|---|
| Enviada sem nota | "Escolha uma nota de 1 a 5" |
| Comentário com 1 a 9 caracteres | "O comentário precisa ter pelo menos 10 caracteres" |
| Palavra da lista bloqueada | "Seu comentário não segue as regras da comunidade" |
| Avaliação enviada | "Obrigado! Sua avaliação está em análise" |

## Exemplo

Notas publicadas 5, 4, 4 e 4: média 4,25, exibida como **4,3**.
