# LOJA-246 · Programa de pontos Loja Exemplo+

> **Material de treinamento: tudo aqui é fictício.** A "Loja Exemplo" (loja-exemplo.test), o programa Loja Exemplo+, os pedidos e o ID LOJA-246 foram criados para a Academia de QE.

| Campo | Valor |
|---|---|
| Tipo | História de usuário |
| ID | LOJA-246 (fictício) |
| Épico | Fidelidade |
| Status | Pronta para refinamento |
| Prioridade | Alta |
| Componentes | Front-end do checkout e de "Minha conta" · serviço de pontos (`pontos-service`) · pedidos |
| Ambiente de homologação | https://hml.loja-exemplo.test |

---

## Contexto

A Loja Exemplo quer aumentar a recompra com um programa de pontos. O cliente ganha pontos nas compras e usa os pontos como desconto em pedidos futuros. Para evitar fraude, os pontos só ficam disponíveis depois do prazo de devolução.

## História

**Como** cliente da Loja Exemplo,
**quero** juntar pontos nas minhas compras e trocar por desconto,
**para** pagar menos nas próximas compras.

## Critérios de aceite

- **CA1**: A cada **R$ 1,00** de subtotal pago (depois dos descontos e sem o frete), o cliente ganha **1 ponto**. Os centavos são desprezados: R$ 99,90 rende 99 pontos.
- **CA2**: Os pontos ficam "Pendentes" até a entrega e passam a "Disponíveis" **7 dias depois da entrega**.
- **CA3**: O resgate é feito no checkout: mínimo de **500 pontos**, em múltiplos de **100**. Cada 100 pontos valem **R$ 5,00** de desconto.
- **CA4**: O desconto com pontos não pode passar de **50% do subtotal**. A tela mostra "Você pode usar até R$ X,XX em pontos neste pedido".
- **CA5**: Os pontos expiram **12 meses** depois de ficarem disponíveis. O extrato mostra "Expiram em DD/MM/AAAA" para cada lote.
- **CA6**: Se o pedido for cancelado ou devolvido, os pontos ganhos nele são estornados e os pontos usados nele voltam para o saldo.

## Regras de negócio

- **RN1**: O saldo mostrado no checkout considera só os pontos "Disponíveis".
- **RN2**: No resgate, os pontos que expiram primeiro são usados primeiro.
- **RN3**: Os pontos não podem ser trocados por dinheiro nem transferidos para outra conta.
- **RN4**: O desconto com pontos aparece no resumo como "Pontos Loja Exemplo+ −R$ X,XX".
- **RN5**: Os valores são exibidos em reais, com duas casas decimais.

### Contas de HML (fictícias)

| Conta | Pontos disponíveis | Pontos pendentes | Lote mais antigo expira em |
|---|---|---|---|
| cliente.pontos450@exemplo.test | 450 | 300 | 15/03/2027 |
| cliente.pontos500@exemplo.test | 500 | 0 | 20/01/2027 |
| cliente.pontos2350@exemplo.test | 2.350 | 120 | 05/02/2027 |

## Fora de escopo

- Pontos por indicação de amigos ou por avaliações.
- Categorias do programa (prata, ouro...).
- Parceiros externos.

## Telas e mensagens

**Telas:** checkout › bloco "Usar pontos" · "Minha conta" › "Extrato de pontos".

| Situação | Mensagem exibida |
|---|---|
| Saldo abaixo de 500 | "Você precisa de pelo menos 500 pontos para resgatar" |
| Valor fora de múltiplo de 100 | "Escolha uma quantidade em múltiplos de 100 pontos" |
| Limite de 50% | "Você pode usar até R$ X,XX em pontos neste pedido" |
| Resgate aplicado | "Pontos aplicados: −R$ X,XX" |

## Exemplo

Subtotal de R$ 180,00, frete de R$ 20,00 e conta com 2.350 pontos:

- Limite de 50%: R$ 90,00, ou seja, até 1.800 pontos.
- O cliente usa 1.800 pontos, que valem R$ 90,00 de desconto.

```
Subtotal                    R$ 180,00
Pontos Loja Exemplo+       −R$  90,00
Frete                       R$  20,00
Total                       R$ 110,00
```

Esse pedido rende **90 pontos** (R$ 90,00 de subtotal pago).
