# Plano de testes · LOJA-142 · Aplicar cupom de desconto no checkout
- Versão do agente: v1 · Gerado em: 2026-12-16 14:20 · Fonte: us/US-checkout-cupom.md

## Escopo
- Dentro: aplicar cupom (CA1 a CA6), cálculo do total (RN1).
- Fora (da US): cupom de frete grátis, back-office, aplicativo móvel.

## Rastreabilidade
| CA/RN | Cenários |
|---|---|
| CA1, CA2 | C01, C02 |
| CA3 | C03 (Esquema: 99,99 · 100,00 · 100,01) |
| ... | ... |

## Feature
```gherkin
# language: pt
Funcionalidade: Aplicar cupom de desconto no checkout (LOJA-142)

  Contexto:
    Dado que estou logado como cliente da Loja Exemplo

  Cenário: C01 · Cupom percentual válido (CA1, CA2)
    Dado que meu carrinho tem subtotal de R$ 120,00
    Quando aplico o cupom "QE10"
    Então vejo a mensagem "Cupom aplicado com sucesso"
    E o resumo exibe o desconto de R$ 12,00

  Esquema do Cenário: C03 · Pedido mínimo do QE10 (CA3)
    Dado que meu carrinho tem subtotal de <subtotal>
    Quando aplico o cupom "QE10"
    Então vejo a mensagem "<mensagem>"

    Exemplos:
      | subtotal  | mensagem                                   |
      | R$ 99,99  | Valor mínimo não atingido para este cupom  |
      | R$ 100,00 | Cupom aplicado com sucesso                 |
      | R$ 100,01 | Cupom aplicado com sucesso                 |
```

## Dados de teste
| Dado | Valor | Origem |
|---|---|---|
| Cupom percentual | QE10 (10%, mínimo R$ 100,00) | tabela de cupons da US |

## Dúvidas ao PO
1. O código do cupom diferencia maiúsculas de minúsculas?
2. O que a RN4 quer dizer com "usados normalmente"? Há limite de uso por cliente?
