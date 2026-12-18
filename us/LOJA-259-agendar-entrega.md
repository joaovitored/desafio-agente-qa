# LOJA-259 · Agendar data e horário da entrega

> **Material de treinamento: tudo aqui é fictício.** A "Loja Exemplo" (loja-exemplo.test), as faixas de CEP, as janelas, as taxas e o ID LOJA-259 foram criados para a Academia de QE.

| Campo | Valor |
|---|---|
| Tipo | História de usuário |
| ID | LOJA-259 (fictício) |
| Épico | Entrega |
| Status | Pronta para refinamento |
| Prioridade | Média |
| Componentes | Front-end do checkout · serviço de agenda de entregas (`agenda-service`) · serviço de frete (`frete-service`) |
| Ambiente de homologação | https://hml.loja-exemplo.test |

---

## Contexto

Cerca de 18% das entregas falham porque não há ninguém em casa. A Loja Exemplo vai oferecer, em algumas cidades, a opção de escolher o dia e o período da entrega, pagando uma taxa. A capacidade de entregas por período é limitada pela frota de cada região.

## História

**Como** cliente da Loja Exemplo,
**quero** escolher o dia e o período da entrega,
**para** estar em casa quando o pedido chegar.

## Critérios de aceite

- **CA1**: No checkout, um CEP **atendido** (tabela abaixo) mostra a opção **Agendar entrega**. Para os outros CEPs, a opção não aparece.
- **CA2**: As datas disponíveis vão de **D+2 a D+10** (dias corridos), exceto **domingos** e os **feriados** da tabela.
- **CA3**: Os períodos são **Manhã** (8h–12h), **Tarde** (12h–18h) e **Noite** (18h–21h). A Noite só existe de **segunda a sexta**.
- **CA4**: Cada período aceita até **40 entregas** por região. Um período lotado aparece como "Esgotado" e não pode ser escolhido.
- **CA5**: A taxa de agendamento é de **R$ 9,90**, somada ao frete. Se o pedido tiver **frete grátis** (LOJA-158), a taxa continua sendo cobrada.
- **CA6**: Pedidos feitos **depois das 18h** contam o D a partir do dia seguinte.
- **CA7**: O cliente pode **reagendar uma vez**, até **24 horas antes** do início do período escolhido. A tela de pedido mostra "Reagendamento disponível até DD/MM às HHh".

## Regras de negócio

- **RN1**: Todos os horários seguem o horário de Brasília.
- **RN2**: Produtos **volumosos** (ver LOJA-158) não podem ser agendados para o período da Noite.
- **RN3**: O resumo do pedido mostra a linha "Agendamento (DD/MM · Período) R$ 9,90".
- **RN4**: Os valores são exibidos em reais, com duas casas decimais.

### CEPs atendidos (simplificados para o treinamento)

| Região | Faixa de CEP |
|---|---|
| Capital A | 01000-000 a 05999-999 |
| Capital B | 20000-000 a 23799-999 |
| Capital C | 30100-000 a 31999-999 |

### Feriados cadastrados em HML (dezembro de 2026 e janeiro de 2027)

| Data | Feriado |
|---|---|
| 25/12/2026 (sexta) | Natal |
| 01/01/2027 (sexta) | Confraternização universal |

### Ocupação de HML (Capital A)

| Data | Manhã | Tarde | Noite |
|---|---|---|---|
| 23/12/2026 (quarta) | 40 de 40 | 12 de 40 | 39 de 40 |
| 24/12/2026 (quinta) | 0 de 40 | 0 de 40 | 0 de 40 |

## Fora de escopo

- Escolher um horário exato (só períodos).
- Agendamento no aplicativo móvel.
- Retirada na loja.

## Telas e mensagens

**Telas:** checkout › bloco "Entrega" › "Agendar entrega" (calendário + períodos) · "Meus pedidos" › detalhe.

| Situação | Mensagem exibida |
|---|---|
| Período lotado | "Esgotado" |
| CEP não atendido | a opção "Agendar entrega" não aparece |
| Volumoso no carrinho | período Noite desabilitado, com a dica "Indisponível para produtos volumosos" |
| Agendamento confirmado | "Entrega agendada para DD/MM, período da Manhã/Tarde/Noite" |
| Prazo de reagendamento | "Reagendamento disponível até DD/MM às HHh" |

## Exemplo

Pedido feito na **segunda, 21/12/2026, às 10h**, para CEP 04500-000:

- primeira data: quarta, 23/12 (D+2);
- 25/12 (Natal) e 27/12 (domingo) não aparecem;
- última data: quinta, 31/12 (D+10).

Feito no mesmo dia **às 19h**, o D passa a ser 22/12: as datas vão de 24/12 a 01/01, sem 25/12, 27/12 e 01/01.
