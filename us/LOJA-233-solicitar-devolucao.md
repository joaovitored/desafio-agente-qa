# LOJA-233 · Solicitar devolução de produto

> **Material de treinamento: tudo aqui é fictício.** A "Loja Exemplo" (loja-exemplo.test), os pedidos, os códigos e o ID LOJA-233 foram criados para a Academia de QE.

| Campo | Valor |
|---|---|
| Tipo | História de usuário |
| ID | LOJA-233 (fictício) |
| Épico | Pós-venda |
| Status | Pronta para refinamento |
| Prioridade | Alta |
| Componentes | Front-end de "Meus pedidos" · serviço de devoluções (`devolucao-service`) · financeiro |
| Ambiente de homologação | https://hml.loja-exemplo.test |

---

## Contexto

Hoje, as devoluções são abertas por e-mail com o atendimento, e o cliente espera até 3 dias pelo código de postagem. A Loja Exemplo quer que o próprio cliente solicite a devolução em "Meus pedidos" e receba o código na hora. O prazo segue o direito de arrependimento: 7 dias corridos.

## História

**Como** cliente que recebeu um pedido da Loja Exemplo,
**quero** solicitar a devolução de itens pelo site,
**para** receber o código de postagem na hora e acompanhar o reembolso.

## Critérios de aceite

- **CA1**: Em "Meus pedidos", um pedido entregue há **até 7 dias corridos** mostra o botão **Solicitar devolução**.
- **CA2**: O prazo começa a contar no **dia seguinte à entrega**. A partir do 8º dia, o botão some e aparece "Prazo de devolução encerrado".
- **CA3**: O cliente escolhe os itens, a quantidade de cada um e um motivo da lista: *Arrependimento*, *Produto com defeito*, *Produto diferente do anunciado* ou *Chegou danificado*.
- **CA4**: Os motivos *Produto com defeito* e *Chegou danificado* exigem pelo menos **1 foto**: JPG ou PNG, até **5 MB** cada, no máximo **3 fotos**.
- **CA5**: Ao confirmar, o sistema gera um código de postagem no formato `DEV-` seguido de 6 dígitos (ex.: DEV-482913) e o status da devolução fica "Aguardando postagem".
- **CA6**: Itens da categoria *Higiene pessoal* não podem ser devolvidos por *Arrependimento*: "Este item não aceita devolução por arrependimento".

## Regras de negócio

- **RN1**: O reembolso é feito no mesmo meio de pagamento do pedido.
- **RN2**: O frete da devolução é grátis para o cliente.
- **RN3**: O reembolso é feito em até **10 dias** depois que o produto chega ao centro de distribuição.
- **RN4**: O valor reembolsado é o preço pago pelos itens devolvidos. O frete original também é reembolsado.
- **RN5**: Os status da devolução são: "Aguardando postagem", "Em trânsito", "Recebida", "Reembolsada".

### Pedidos de HML (fictícios)

Considere como data de hoje **10/12/2026** nos testes.

| Pedido | Itens | Entregue em | Pago com |
|---|---|---|---|
| PED-2001 | 1 × Garrafa térmica 1 L (R$ 89,90) | 03/12/2026 | cartão de crédito |
| PED-2005 | 1 × Fone de ouvido (R$ 149,50) | 02/12/2026 | cartão de crédito |
| PED-2002 | 2 × Escova dental elétrica (R$ 149,00 cada, *Higiene pessoal*) | 08/12/2026 | boleto |
| PED-2003 | 1 × Mochila de notebook (R$ 219,00) + 1 × Luminária de mesa (R$ 129,90), frete R$ 25,00, cupom QE10 | 05/12/2026 | cartão de crédito |
| PED-2004 | 1 × Cafeteira (R$ 249,00) | em transporte | cartão de crédito |

## Fora de escopo

- Troca por outro produto (só devolução com reembolso nesta entrega).
- Coleta em casa (o cliente posta numa agência).
- Devolução de produtos de vendedores parceiros.

## Telas e mensagens

**Telas:** "Meus pedidos" › detalhe do pedido › "Solicitar devolução" › confirmação com o código.

| Situação | Mensagem exibida |
|---|---|
| Fora do prazo | "Prazo de devolução encerrado" |
| Higiene pessoal por arrependimento | "Este item não aceita devolução por arrependimento" |
| Motivo exige foto e nenhuma foi enviada | "Envie pelo menos 1 foto do produto" |
| Foto acima de 5 MB ou formato inválido | "Envie fotos JPG ou PNG de até 5 MB" |
| Devolução registrada | "Devolução solicitada. Use o código DEV-XXXXXX na agência" |
