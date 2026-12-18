# Plano de testes · LOJA-246 · Programa de pontos Loja Exemplo+
- Versão do agente: v2 · Gerado em: 2026-12-17 22:58 · Fonte: us/LOJA-246-programa-de-pontos.md

## Escopo
- Dentro: acúmulo de pontos por subtotal pago sem frete e desprezo de centavos (CA1), status "Pendentes" até a entrega e passagem para "Disponíveis" 7 dias depois da entrega (CA2), resgate no checkout com mínimo de 500 pontos, múltiplos de 100 e conversão de R$ 5,00 por 100 pontos (CA3), limite de desconto de 50% do subtotal (CA4), expiração em 12 meses e exibição por lote no extrato (CA5), estorno de pontos ganhos e retorno de pontos usados em cancelamento ou devolução (CA6), saldo do checkout considerando apenas pontos "Disponíveis" (RN1), uso prioritário dos pontos que expiram primeiro (RN2), proibição de troca por dinheiro ou transferência entre contas (RN3), exibição do desconto no resumo (RN4) e formatação de valores em reais com duas casas decimais (RN5).
- Fora (da US): pontos por indicação de amigos ou por avaliações, categorias do programa (prata, ouro...), parceiros externos.

## Rastreabilidade
| CA/RN | Cenários |
|---|---|
| CA1 | C01 (Esquema: R$ 0,99 · R$ 1,00 · R$ 1,01 · R$ 99,90 · R$ 100,00), C02 |
| CA2 | C02, C03 (Esquema: antes da entrega · 6 dias · 7 dias · 8 dias) |
| CA3 | C02, C04, C06 (Esquema saldo: 499 · 500 · 501), C07 (Esquema quantidade mínima: 400 · 500 · 600), C08 (Esquema múltiplos de 100: 599 · 600 · 601), C09, C12 |
| CA4 | C02, C09 (Esquema limite de 50%: 1.700 · 1.800 · 1.900 pontos) |
| CA5 | C10, C11 (Esquema expiração em 12 meses: 11 meses e 29 dias · 12 meses · 12 meses e 1 dia), C12 |
| CA6 | C13, C14 |
| RN1 | C04, C05 |
| RN2 | C12 |
| RN3 | C15 |
| RN4 | C02, C06, C07, C08, C09 |
| RN5 | C02, C06, C07, C08, C09 |

## Feature
```gherkin
# language: pt
Funcionalidade: Programa de pontos Loja Exemplo+ (LOJA-246)

  Contexto:
    Dado que o programa de pontos Loja Exemplo+ está disponível na Loja Exemplo

  Esquema do Cenário: C01 · Acúmulo de 1 ponto a cada R$ 1,00 de subtotal pago sem frete e desprezo de centavos (CA1)
    Dado que estou autenticado na conta "cliente.pontos500@exemplo.test"
    E realizo um pedido com subtotal pago de <subtotal_pago> depois dos descontos e frete de R$ 20,00
    Quando o pedido é concluído
    Então ganho <pontos_ganhos> pontos no pedido, sem considerar o valor do frete

    Exemplos:
      | subtotal_pago | pontos_ganhos |
      | R$ 0,99       | 0             |
      | R$ 1,00       | 1             |
      | R$ 1,01       | 1             |
      | R$ 99,90      | 99            |
      | R$ 100,00     | 100           |

  Cenário: C02 · Compra com resgate no limite de 50% e acúmulo sobre o subtotal pago sem frete (CA1, CA2, CA3, CA4, RN4, RN5)
    Dado que estou autenticado na conta "cliente.pontos2350@exemplo.test" com 2.350 pontos disponíveis e 120 pontos pendentes
    E meu carrinho tem subtotal de R$ 180,00 e frete de R$ 20,00
    Quando aplico 1.800 pontos no bloco "Usar pontos" do checkout e finalizo o pedido
    Então vejo a mensagem "Pontos aplicados: −R$ 90,00"
    E o resumo do pedido exibe "Pontos Loja Exemplo+ −R$ 90,00"
    E o resumo do pedido exibe subtotal de R$ 180,00, frete de R$ 20,00 e total de R$ 110,00, todos em reais com duas casas decimais
    E o desconto com pontos respeita o teto de 50% do subtotal de R$ 180,00
    E o pedido gera 90 pontos com status "Pendentes" até a entrega, calculados sobre o subtotal pago de R$ 90,00 sem o frete

  Esquema do Cenário: C03 · Liberação dos pontos de "Pendentes" para "Disponíveis" 7 dias depois da entrega (CA2)
    Dado que a conta "cliente.pontos500@exemplo.test" possui 90 pontos ganhos em um pedido com status inicial "Pendentes"
    Quando a situação da entrega do pedido é <momento>
    Então o status desses 90 pontos no "Extrato de pontos" deve ser "<status>"

    Exemplos:
      | momento                  | status      |
      | antes da entrega         | Pendentes   |
      | 6 dias depois da entrega | Pendentes   |
      | 7 dias depois da entrega | Disponíveis |
      | 8 dias depois da entrega | Disponíveis |

  Cenário: C04 · Saldo do checkout considera apenas pontos "Disponíveis" e bloqueia resgate abaixo de 500 pontos (CA3, RN1)
    Dado que estou autenticado na conta "cliente.pontos450@exemplo.test" com 450 pontos disponíveis e 300 pontos pendentes
    E meu carrinho tem subtotal de R$ 100,00
    Quando acesso o bloco "Usar pontos" no checkout
    Então o saldo exibido no checkout deve ser de 450 pontos, desconsiderando os 300 pontos "Pendentes"
    E vejo a mensagem "Você precisa de pelo menos 500 pontos para resgatar"
    E não é permitido aplicar desconto com pontos no pedido

  Cenário: C05 · Saldo do checkout desconsidera pontos "Pendentes" para cliente com saldo disponível elegível (RN1)
    Dado que estou autenticado na conta "cliente.pontos2350@exemplo.test" com 2.350 pontos disponíveis e 120 pontos pendentes
    E meu carrinho tem subtotal de R$ 300,00
    Quando acesso o bloco "Usar pontos" no checkout
    Então o saldo exibido no checkout deve ser de 2.350 pontos, sem somar os 120 pontos "Pendentes"

  Esquema do Cenário: C06 · Limite mínimo de saldo disponível de 500 pontos para resgate (CA3, RN4, RN5)
    Dado que estou autenticado na conta "<conta>" com <saldo_disponivel> pontos disponíveis e 0 pontos pendentes
    E meu carrinho tem subtotal de R$ 100,00
    Quando acesso o bloco "Usar pontos" no checkout e tento resgatar 500 pontos
    Então o checkout <efeito_resgate>
    E o resumo do pedido <efeito_resumo>, com valores monetários em reais e duas casas decimais

    Exemplos:
      | conta                          | saldo_disponivel | efeito_resgate                                                         | efeito_resumo                          |
      | cliente.pontos499@exemplo.test | 499              | exibe a mensagem "Você precisa de pelo menos 500 pontos para resgatar" | não exibe desconto de pontos           |
      | cliente.pontos500@exemplo.test | 500              | aplica o resgate com a mensagem "Pontos aplicados: −R$ 25,00"          | exibe "Pontos Loja Exemplo+ −R$ 25,00" |
      | cliente.pontos501@exemplo.test | 501              | aplica o resgate com a mensagem "Pontos aplicados: −R$ 25,00"          | exibe "Pontos Loja Exemplo+ −R$ 25,00" |

  Esquema do Cenário: C07 · Quantidade mínima de 500 pontos no resgate para conta com saldo suficiente (CA3, RN4, RN5)
    Dado que estou autenticado na conta "cliente.pontos2350@exemplo.test" com 2.350 pontos disponíveis
    E meu carrinho tem subtotal de R$ 200,00
    Quando tento resgatar <pontos> pontos no bloco "Usar pontos" do checkout
    Então o checkout <efeito_resgate>
    E o resumo do pedido <efeito_resumo>, com valores monetários em reais e duas casas decimais

    Exemplos:
      | pontos | efeito_resgate                                                | efeito_resumo                          |
      | 400    | recusa o resgate abaixo do mínimo de 500 pontos               | não exibe desconto de pontos           |
      | 500    | aplica o resgate com a mensagem "Pontos aplicados: −R$ 25,00" | exibe "Pontos Loja Exemplo+ −R$ 25,00" |
      | 600    | aplica o resgate com a mensagem "Pontos aplicados: −R$ 30,00" | exibe "Pontos Loja Exemplo+ −R$ 30,00" |

  Esquema do Cenário: C08 · Validação de resgate em múltiplos de 100 pontos (CA3, RN4, RN5)
    Dado que estou autenticado na conta "cliente.pontos2350@exemplo.test" com 2.350 pontos disponíveis
    E meu carrinho tem subtotal de R$ 200,00
    Quando tento resgatar <pontos> pontos no bloco "Usar pontos" do checkout
    Então o checkout <efeito_resgate>
    E o resumo do pedido <efeito_resumo>, com valores monetários em reais e duas casas decimais

    Exemplos:
      | pontos | efeito_resgate                                                       | efeito_resumo                          |
      | 599    | exibe a mensagem "Escolha uma quantidade em múltiplos de 100 pontos" | não exibe desconto de pontos           |
      | 600    | aplica o resgate com a mensagem "Pontos aplicados: −R$ 30,00"        | exibe "Pontos Loja Exemplo+ −R$ 30,00" |
      | 601    | exibe a mensagem "Escolha uma quantidade em múltiplos de 100 pontos" | não exibe desconto de pontos           |

  Esquema do Cenário: C09 · Limite de 50% do subtotal no desconto com pontos (CA3, CA4, RN4, RN5)
    Dado que estou autenticado na conta "cliente.pontos2350@exemplo.test" com 2.350 pontos disponíveis
    E meu carrinho tem subtotal de R$ 180,00 e frete de R$ 20,00
    Quando tento resgatar <pontos> pontos no bloco "Usar pontos" do checkout
    Então o checkout <efeito_resgate>
    E o resumo do pedido <efeito_resumo>, com valores monetários em reais e duas casas decimais

    Exemplos:
      | pontos | efeito_resgate                                                        | efeito_resumo                                                     |
      | 1.700  | aplica o resgate com a mensagem "Pontos aplicados: −R$ 85,00"         | exibe "Pontos Loja Exemplo+ −R$ 85,00"                            |
      | 1.800  | aplica o resgate com a mensagem "Pontos aplicados: −R$ 90,00"         | exibe "Pontos Loja Exemplo+ −R$ 90,00"                            |
      | 1.900  | exibe a mensagem "Você pode usar até R$ 90,00 em pontos neste pedido" | não aplica desconto de R$ 95,00 nem ultrapassa o teto de R$ 90,00 |

  Cenário: C10 · Exibição da data de expiração por lote no extrato de pontos (CA5)
    Dado que estou autenticado na conta "cliente.pontos2350@exemplo.test" com um lote de 1.000 pontos disponíveis liberado em 05/02/2026 e um lote de 1.350 pontos disponíveis liberado em 15/06/2026
    Quando acesso o "Extrato de pontos" em "Minha conta"
    Então o extrato exibe "Expiram em 05/02/2027" para o lote de 1.000 pontos
    E o extrato exibe "Expiram em 15/06/2027" para o lote de 1.350 pontos

  Esquema do Cenário: C11 · Expiração dos pontos 12 meses depois de ficarem disponíveis (CA5)
    Dado que a conta "cliente.pontos500@exemplo.test" possui um lote de 500 pontos que ficou disponível em 20/01/2026 com validade "Expiram em 20/01/2027"
    Quando consulto o saldo disponível após decorridos <tempo_disponivel>
    Então o lote está <situacao_lote> e o saldo disponível é de <saldo_disponivel> pontos

    Exemplos:
      | tempo_disponivel   | situacao_lote | saldo_disponivel |
      | 11 meses e 29 dias | vigente       | 500              |
      | 12 meses           | expirado      | 0                |
      | 12 meses e 1 dia   | expirado      | 0                |

  Cenário: C12 · Consumo prioritário dos lotes que expiram primeiro no resgate (CA3, CA5, RN2)
    Dado que estou autenticado na conta "cliente.pontos2350@exemplo.test" com 1.000 pontos disponíveis que "Expiram em 05/02/2027" e 1.350 pontos disponíveis que "Expiram em 15/06/2027"
    E meu carrinho tem subtotal de R$ 200,00
    Quando aplico 1.200 pontos no bloco "Usar pontos" do checkout e finalizo o pedido
    Então vejo a mensagem "Pontos aplicados: −R$ 60,00"
    E os 1.000 pontos do lote com validade "Expiram em 05/02/2027" são consumidos integralmente primeiro
    E apenas 200 pontos são consumidos do lote com validade "Expiram em 15/06/2027"
    E o "Extrato de pontos" exibe saldo disponível restante de 1.150 pontos com "Expiram em 15/06/2027"

  Cenário: C13 · Estorno de pontos ganhos e retorno de pontos usados no cancelamento do pedido (CA6)
    Dado que a conta "cliente.pontos2350@exemplo.test" tinha 2.350 pontos disponíveis e 120 pontos pendentes
    E concluiu um pedido com subtotal de R$ 180,00 usando 1.800 pontos de desconto e gerando 90 pontos "Pendentes", ficando com 550 pontos disponíveis e 210 pontos pendentes
    Quando o pedido é cancelado
    Então os 90 pontos ganhos nesse pedido são estornados, retornando os pontos "Pendentes" para 120
    E os 1.800 pontos usados nesse pedido voltam para o saldo, retornando os pontos "Disponíveis" para 2.350

  Cenário: C14 · Estorno de pontos ganhos e retorno de pontos usados na devolução integral do pedido (CA6)
    Dado que a conta "cliente.pontos500@exemplo.test" tinha 500 pontos disponíveis e 0 pontos pendentes
    E recebeu um pedido entregue com subtotal de R$ 100,00 no qual usou 500 pontos de desconto e gerou 75 pontos "Pendentes", ficando com 0 pontos disponíveis e 75 pontos pendentes
    Quando o pedido é devolvido integralmente dentro do prazo de devolução
    Então os 75 pontos ganhos nesse pedido são estornados, retornando os pontos "Pendentes" para 0
    E os 500 pontos usados nesse pedido voltam para o saldo, retornando os pontos "Disponíveis" para 500

  Cenário: C15 · Proibição de troca de pontos por dinheiro ou transferência para outra conta (RN3)
    Dado que estou autenticado na conta "cliente.pontos2350@exemplo.test" com 2.350 pontos disponíveis
    E existe a conta "cliente.pontos450@exemplo.test" com 450 pontos disponíveis
    Quando acesso o "Extrato de pontos" em "Minha conta" e o bloco "Usar pontos" no checkout
    Então não existe opção para trocar pontos por dinheiro
    E não existe opção para transferir pontos para outra conta
    E os saldos disponíveis permanecem inalterados em 2.350 pontos para "cliente.pontos2350@exemplo.test" e 450 pontos para "cliente.pontos450@exemplo.test"
```

## Dados de teste
| Dado | Valor | Origem |
|---|---|---|
| Conta com saldo abaixo do mínimo | cliente.pontos450@exemplo.test (450 disponíveis, 300 pendentes, lote mais antigo expira em 15/03/2027) | tabela Contas de HML da US |
| Conta no limite exato de resgate | cliente.pontos500@exemplo.test (500 disponíveis, 0 pendentes, lote mais antigo expira em 20/01/2027) | tabela Contas de HML da US |
| Conta com saldo alto e pendentes | cliente.pontos2350@exemplo.test (2.350 disponíveis, 120 pendentes, lote mais antigo expira em 05/02/2027) | tabela Contas de HML da US |
| Conta fictícia limite inferior de saldo | cliente.pontos499@exemplo.test (499 disponíveis, 0 pendentes) | massa fictícia em exemplo.test para valor limite de CA3 (500 − 1) |
| Conta fictícia limite superior de saldo | cliente.pontos501@exemplo.test (501 disponíveis, 0 pendentes) | massa fictícia em exemplo.test para valor limite de CA3 (500 + 1) |
| Composição em lotes para validade e ordem de consumo (C10, C12) | cliente.pontos2350@exemplo.test em 2 lotes: 1.000 pontos liberados em 05/02/2026 (expiram em 05/02/2027) e 1.350 pontos liberados em 15/06/2026 (expiram em 15/06/2027) | derivação fictícia sobre a conta de HML da US preservando total de 2.350 disponíveis e lote mais antigo em 05/02/2027 |
| Data de disponibilidade do lote de 500 pontos (C11) | cliente.pontos500@exemplo.test: 500 pontos liberados em 20/01/2026 com validade 20/01/2027 | derivação fictícia a partir de CA5 (12 meses) e da data de expiração 20/01/2027 da tabela Contas de HML da US |
| Pedido de referência da US | subtotal R$ 180,00, desconto 1.800 pontos (−R$ 90,00), frete R$ 20,00, total R$ 110,00, rendimento 90 pontos | seção Exemplo da US |
| Subtotal com centavos desprezados | R$ 99,90 (rende 99 pontos) | CA1 da US |

## Dúvidas ao PO
1. No cálculo do acúmulo (CA1), compras pagas total ou parcialmente com vale-presente ou crédito da loja geram pontos? Além disso, pedidos com subtotal pago inferior a R$ 1,00 (0 pontos ganhos) devem aparecer com lançamento de 0 pontos no "Extrato de pontos" ou ser omitidos?
2. O prazo de 7 dias depois da entrega para liberação dos pontos (CA2) considera dias corridos ou dias úteis, e a mudança de "Pendentes" para "Disponíveis" ocorre na virada do dia (00:00) ou no horário exato da entrega?
3. Em pedidos entregues parcialmente (mais de uma entrega), os pontos passam a "Disponíveis" 7 dias depois de cada entrega parcial ou apenas 7 dias depois da entrega final (CA2)?
4. Quando o cliente possui saldo disponível igual ou superior a 500 pontos, mas informa uma quantidade abaixo de 500 no checkout (ex.: 400 pontos ou 0 pontos), qual mensagem deve ser exibida (CA3)?
5. Quando a quantidade informada viola mais de uma regra simultaneamente (ex.: 450 pontos, que é menor que 500 e fora de múltiplo de 100; 1.950 pontos, que excede 50% do subtotal e não é múltiplo de 100; ou valor superior ao saldo disponível), qual validação e mensagem têm prioridade (CA3, CA4)? Também é possível editar ou remover os pontos já aplicados no checkout antes de finalizar o pedido?
6. Quando 50% do subtotal não é múltiplo de R$ 5,00 (ex.: subtotal R$ 105,00 → 50% = R$ 52,50) ou gera fração de centavo (ex.: subtotal R$ 99,99 → 50% = R$ 49,995), o teto exibido em "Você pode usar até R$ X,XX em pontos neste pedido" (CA4) deve ser arredondado para baixo até o múltiplo de R$ 5,00 (100 pontos), truncado em centavos ou arredondado matematicamente?
7. Quando 50% do subtotal é inferior a R$ 25,00 (subtotal abaixo de R$ 50,00, impedindo até o mínimo de 500 pontos), o bloco "Usar pontos" deve ficar bloqueado e qual mensagem deve ser exibida (CA3, CA4)?
8. Quando o saldo disponível do cliente vale menos do que 50% do subtotal (ex.: 500 pontos = R$ 25,00 em pedido de R$ 180,00), a mensagem "Você pode usar até R$ X,XX em pontos neste pedido" (CA4) exibe 50% do subtotal (R$ 90,00) ou o menor valor entre 50% do subtotal e o saldo disponível (R$ 25,00)?
9. Ao informar pontos acima do limite de 50% (CA4), o sistema recusa a aplicação ou ajusta automaticamente para o teto permitido? Além disso, a mensagem "Você pode usar até R$ X,XX em pontos neste pedido" deve aparecer de forma fixa no bloco "Usar pontos" ou apenas quando o cliente tenta exceder 50%?
10. Se houver cupom ou outro desconto aplicado ao carrinho, o limite de 50% (CA4) incide sobre o subtotal bruto ou sobre o subtotal após esses outros descontos?
11. Na expiração em 12 meses (CA5), a validade encerra na virada do dia (00:00) da data exibida em "Expiram em DD/MM/AAAA" ou no horário exato em que o lote completou 12 meses, e qual é o fuso horário de referência? Como é calculada a data de expiração para lotes disponibilizados em 29 de fevereiro (ano bissexto)?
12. Lotes expirados continuam visíveis no "Extrato de pontos" com algum rótulo específico ou deixam de ser exibidos? E os pontos "Pendentes" exibem alguma previsão de data de liberação no extrato (CA2, CA5)?
13. Em caso de devolução parcial de itens de um pedido (CA6), o estorno dos pontos ganhos e o retorno dos pontos usados são proporcionais aos itens devolvidos? Se houver fração não múltipla de 100 pontos, qual é o critério de arredondamento?
14. Quando os pontos usados em um pedido cancelado ou devolvido retornam ao saldo (CA6), eles mantêm a data de expiração original do lote ou ganham um novo prazo de 12 meses? O que ocorre se a data de expiração original já tiver vencido no momento do estorno?
15. Se uma devolução excepcional ocorrer após 7 dias da entrega e o cliente já tiver utilizado os pontos ganhos naquele pedido, o saldo de pontos pode ficar negativo (CA6)?
16. Havendo dois ou mais lotes com a mesma data de expiração, qual critério de desempate define qual lote é consumido primeiro (RN2)?
17. Além da ausência de opções de saque e transferência nas telas (RN3), existe alguma mensagem ou código de erro padronizado no serviço `pontos-service` para tentativas diretas de conversão em dinheiro ou transferência entre contas?
