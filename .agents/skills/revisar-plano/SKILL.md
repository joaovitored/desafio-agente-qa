---
name: revisar-plano
description: Use logo após gerar um plano de testes ou quando pedirem para analisar ou revisar um plano existente contra a US, usando o checklist de 8 itens em references/checklist.md. Gera saida/revisoes/<ID>-revisao.md com prova concreta de cada item e achados.
---
# Revisar plano com checklist

## Passo a passo
1. Leia integralmente a US original em `us/`, o plano em `saida/planos/<ID>-plano-de-testes.md` e o checklist em `references/checklist.md`.
2. Verifique rigorosamente cada um dos 8 itens do checklist comparando plano e US:
   - **Item 1 (Todo critério de aceite tem cenário):** confira se todos os CAs da US aparecem na tabela de rastreabilidade e possuem cenário correspondente.
   - **Item 2 (Limites: valor exato, um abaixo e um acima):** confira se cada limite numérico da US possui Esquema do Cenário com os 3 valores.
   - **Item 3 (Mensagens idênticas às da US):** compare caractere por caractere todas as mensagens do plano com a tabela de mensagens e o texto da US (incluindo acentos, pontuação e maiúsculas/minúsculas).
   - **Item 4 (Nenhuma regra inventada):** confirme que todo cenário cita CA/RN de origem e que nenhum valor, prazo ou mensagem foi inventado.
   - **Item 5 (Regras de negócio cobertas):** confirme que todas as RNs da US possuem cenário ou justificativa explícita.
   - **Item 6 (Passos declarativos):** confirme que não há seletores, IDs de botão, URLs técnicas, cliques técnicos ou esperas de tempo nos passos Gherkin.
   - **Item 7 (Dados de teste fictícios):** confirme que somente a massa da US e o domínio `exemplo.test` foram usados.
   - **Item 8 (Lacunas viraram dúvidas ao PO):** confirme que pontos omitidos ou ambíguos da US foram listados em "Dúvidas ao PO" em vez de assumidos.
3. Para cada item, marque `"ok"` ou `"falhou"` e escreva a **prova concreta** (citando os CAs, RNs, limites verificados, quantidade de mensagens conferidas ou trecho exato do plano). Nunca escreva apenas `"ok"` sem prova.
4. Para cada item que falhou, registre um achado numerado (`A1`, `A2`...) com:
   - **Onde:** cenário ou seção específica do plano;
   - **Por quê:** qual requisito da US ou item do checklist foi descumprido;
   - **Correção sugerida:** ajuste objetivo necessário.
5. Obtenha a data e hora atual pelo terminal (`TZ='America/Sao_Paulo' date '+%Y-%m-%d %H:%M'`).
6. Salve o resultado em `saida/revisoes/<ID>-revisao.md` seguindo o formato obrigatório abaixo.
7. Termine sempre com `"pronto para revisão humana"` (se 8 de 8 itens forem `ok`) ou `"precisa de nova versão"` (se 1 ou mais itens falharem). Nunca escreva `"aprovado"` e mantenha `Revisão humana: [pendente] · Revisado por: [nome de quem revisou]`.

## Formato obrigatório de saída (`saida/revisoes/<ID>-revisao.md`)
```markdown
# Revisão · Plano de testes <ID>
- Plano revisado: saida/planos/<ID>-plano-de-testes.md
- Versão do agente: <vX> · Revisado em: <AAAA-MM-DD HH:MM> · Rodada: <1 ou 2> de 2
- Revisão humana: [pendente] · Revisado por: [nome de quem revisou]

## Checklist
| # | Item | Resultado | Prova | Ação |
|---|---|---|---|---|
| 1 | Todo critério de aceite tem cenário | ok / falhou | <prova concreta> | — ou <ação> |
| 2 | Limites: valor exato, um abaixo e um acima | ok / falhou | <prova concreta> | — ou <ação> |
| 3 | Mensagens idênticas às da US | ok / falhou | <prova concreta> | — ou <ação> |
| 4 | Nenhuma regra inventada | ok / falhou | <prova concreta> | — ou <ação> |
| 5 | Regras de negócio cobertas | ok / falhou | <prova concreta> | — ou <ação> |
| 6 | Passos declarativos | ok / falhou | <prova concreta> | — ou <ação> |
| 7 | Dados de teste fictícios | ok / falhou | <prova concreta> | — ou <ação> |
| 8 | Lacunas viraram dúvidas ao PO | ok / falhou | <prova concreta> | — ou <ação> |

**Resultado:** <X> de 8 · **Situação:** pronto para revisão humana | precisa de nova versão

## Achados
(Liste cada achado como `### A1 · Item <N> · <título>` com `Onde`, `Por quê` e `Correção sugerida`. Se não houver falhas, escreva `Nenhum achado pendente nesta rodada.`.)

## O que a pessoa revisora precisa conferir
- <pontos práticos para a revisão humana validar, incluindo dúvidas ao PO e provas críticas>
```
