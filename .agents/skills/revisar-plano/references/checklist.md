# Checklist de revisão de planos de teste

| # | Item | Como conferir |
|---|---|---|
| 1 | Todo critério de aceite tem cenário | Cada CA aparece na tabela de rastreabilidade com pelo menos um cenário. |
| 2 | Limites: valor exato, um abaixo e um acima | Cada limite numérico da US (valor, prazo, tamanho, quantidade) tem os 3 valores. |
| 3 | Mensagens idênticas às da US | Compare letra por letra com a tabela de mensagens da US. |
| 4 | Nenhuma regra inventada | Todo cenário cita um CA ou uma RN. Valor ou regra sem origem é invenção. |
| 5 | Regras de negócio cobertas | Cada RN tem cenário, ou uma justificativa de por que não precisa. |
| 6 | Passos declarativos | Sem seletor, URL, "clico no botão #id" ou espera de tempo. |
| 7 | Dados de teste fictícios | Só a massa da US e o domínio `exemplo.test`. Nenhum dado real. |
| 8 | Lacunas viraram dúvidas ao PO | O que a US não responde está em "Dúvidas ao PO", e não resolvido por conta própria. |
