# Plano de testes · LOJA-201 · Recuperar senha por e-mail
- Versão do agente: v2 · Gerado em: 2026-12-17 23:09 · Fonte: us/LOJA-201-recuperar-senha.md

## Escopo
- Dentro: acesso à tela "Recuperar senha" pelo login (CA1); solicitação de link para e-mail cadastrado, não cadastrado e em formato inválido (CA2 a CA4); validade de 30 minutos e uso único do link (CA5, CA7); regras de tamanho, composição e confirmação da nova senha (CA6, RN5); invalidação do link anterior, limite de 3 links por hora, bloqueio de senhas anteriores e redirecionamento ao login após redefinição (RN1 a RN4).
- Fora (da US): recuperação por SMS ou por aplicativo; alteração de senha pelo cliente logado (tela "Minha conta"); login social.

## Rastreabilidade
| CA/RN | Cenários |
|---|---|
| CA1 | C01 |
| CA2 | C02 |
| CA3 | C03 |
| CA4 | C04 (Esquema: formatos inválidos de e-mail) |
| CA5 | C05 (Esquema: 29 minutos · 30 minutos · 31 minutos) |
| CA6 | C06, C07 (Esquema: 7 · 8 · 9 caracteres), C08 (Esquema: 19 · 20 · 21 caracteres), C09 (Esquema: 0 · 1 · 2 letras e 0 · 1 · 2 números) |
| CA7 | C10 |
| RN1 | C11 |
| RN2 | C12 (Esquema: 2 · 3 · 4 links por hora) |
| RN3 | C13 |
| RN4 | C06, C07, C08, C09 |
| RN5 | C06, C14 |

## Feature
```gherkin
# language: pt
Funcionalidade: Recuperar senha por e-mail (LOJA-201)

  Contexto:
    Dado que acesso a Loja Exemplo sem estar autenticado

  Cenário: C01 · Acessar a tela "Recuperar senha" a partir da tela de login (CA1)
    Dado que estou na tela de login
    Quando acesso a opção "Esqueci minha senha"
    Então sou levado para a tela "Recuperar senha"

  Cenário: C02 · Solicitar link de redefinição para e-mail cadastrado (CA2)
    Dado que estou na tela "Recuperar senha"
    Quando informo o e-mail cadastrado "cliente.ativo@exemplo.test" e envio a solicitação de link
    Então o sistema envia um link de redefinição para "cliente.ativo@exemplo.test"
    E vejo a mensagem "Se o e-mail estiver cadastrado, você receberá um link em instantes"

  Cenário: C03 · Solicitar link de redefinição para e-mail não cadastrado (CA3)
    Dado que estou na tela "Recuperar senha"
    Quando informo o e-mail não cadastrado "nao.cadastrado@exemplo.test" e envio a solicitação de link
    Então vejo a mensagem "Se o e-mail estiver cadastrado, você receberá um link em instantes"
    E nenhum e-mail é enviado para "nao.cadastrado@exemplo.test"

  Esquema do Cenário: C04 · Solicitar link de redefinição com e-mail em formato inválido (CA4)
    Dado que estou na tela "Recuperar senha"
    Quando informo o e-mail "<email_invalido>" e envio a solicitação de link
    Então vejo a mensagem "Informe um e-mail válido"
    E nenhum e-mail é enviado

    Exemplos:
      | motivo      | email_invalido       |
      | sem arroba  | cliente.exemplo.test |
      | sem domínio | cliente@             |
      | sem usuário | @exemplo.test        |

  Esquema do Cenário: C05 · Validade do link de redefinição de 30 minutos (CA5)
    Dado que "cliente.ativo@exemplo.test" possui um link de redefinição solicitado e enviado há <tempo_decorrido>
    Quando abro esse link de redefinição
    Então <resultado_esperado>

    Exemplos:
      | fronteira   | tempo_decorrido | resultado_esperado                                |
      | um abaixo   | 29 minutos      | acesso a tela "Criar nova senha"                  |
      | valor exato | 30 minutos      | acesso a tela "Criar nova senha"                  |
      | um acima    | 31 minutos      | vejo a mensagem "Link expirado. Solicite um novo" |

  Cenário: C06 · Redefinir senha com sucesso usando confirmação igual (CA6, RN4, RN5)
    Dado que estou na tela "Criar nova senha" a partir de um link válido de "cliente.novo@exemplo.test"
    Quando informo "abc12345" em "Nova senha" e "abc12345" em "Confirmar nova senha" e confirmo a redefinição
    Então sou levado à tela de login
    E vejo a mensagem "Senha alterada. Entre com a nova senha"

  Esquema do Cenário: C07 · Limite mínimo de caracteres da nova senha (CA6, RN4)
    Dado que estou na tela "Criar nova senha" a partir de um link válido de "cliente.ativo@exemplo.test"
    Quando informo "<nova_senha>" em "Nova senha" e "<nova_senha>" em "Confirmar nova senha" e confirmo a redefinição
    Então <navegacao>
    E vejo a mensagem "<mensagem>"

    Exemplos:
      | fronteira | tamanho | nova_senha | navegacao                            | mensagem                               |
      | um abaixo | 7       | abc1234    | permaneço na tela "Criar nova senha" | A senha não atende aos requisitos      |
      | exato     | 8       | abc12345   | sou levado à tela de login           | Senha alterada. Entre com a nova senha |
      | um acima  | 9       | abc123456  | sou levado à tela de login           | Senha alterada. Entre com a nova senha |

  Esquema do Cenário: C08 · Limite máximo de caracteres da nova senha (CA6, RN4)
    Dado que estou na tela "Criar nova senha" a partir de um link válido de "cliente.ativo@exemplo.test"
    Quando informo "<nova_senha>" em "Nova senha" e "<nova_senha>" em "Confirmar nova senha" e confirmo a redefinição
    Então <navegacao>
    E vejo a mensagem "<mensagem>"

    Exemplos:
      | fronteira | tamanho | nova_senha            | navegacao                            | mensagem                               |
      | um abaixo | 19      | abcdefghij123456789   | sou levado à tela de login           | Senha alterada. Entre com a nova senha |
      | exato     | 20      | abcdefghij1234567890  | sou levado à tela de login           | Senha alterada. Entre com a nova senha |
      | um acima  | 21      | abcdefghij12345678901 | permaneço na tela "Criar nova senha" | A senha não atende aos requisitos      |

  Esquema do Cenário: C09 · Composição mínima da nova senha com letra e número (CA6, RN4)
    Dado que estou na tela "Criar nova senha" a partir de um link válido de "cliente.ativo@exemplo.test"
    Quando informo "<nova_senha>" em "Nova senha" e "<nova_senha>" em "Confirmar nova senha" e confirmo a redefinição
    Então <navegacao>
    E vejo a mensagem "<mensagem>"

    Exemplos:
      | regra     | fronteira | nova_senha | navegacao                            | mensagem                               |
      | letras    | 0 letras  | 12345678   | permaneço na tela "Criar nova senha" | A senha não atende aos requisitos      |
      | letras    | 1 letra   | a1234567   | sou levado à tela de login           | Senha alterada. Entre com a nova senha |
      | letras    | 2 letras  | ab123456   | sou levado à tela de login           | Senha alterada. Entre com a nova senha |
      | números   | 0 números | abcdefgh   | permaneço na tela "Criar nova senha" | A senha não atende aos requisitos      |
      | números   | 1 número  | abcdefg1   | sou levado à tela de login           | Senha alterada. Entre com a nova senha |
      | números   | 2 números | abcdef12   | sou levado à tela de login           | Senha alterada. Entre com a nova senha |

  Cenário: C10 · Reutilização de link já usado para redefinir senha (CA7)
    Dado que a senha de "cliente.ativo@exemplo.test" já foi redefinida por meio de um link de recuperação
    Quando abro novamente esse mesmo link
    Então vejo a mensagem "Link já utilizado"
    E não consigo redefinir a senha novamente com esse link

  Cenário: C11 · Invalidação do link anterior ao solicitar um novo link (RN1)
    Dado que solicitei um primeiro link de redefinição para "cliente.ativo@exemplo.test"
    E solicitei um segundo link de redefinição para "cliente.ativo@exemplo.test" dentro do período de validade
    Quando tento abrir o primeiro link
    Então o primeiro link não permite acessar a tela "Criar nova senha" por não ser mais válido
    E apenas o segundo link permanece válido para a conta "cliente.ativo@exemplo.test"

  Esquema do Cenário: C12 · Limite máximo de 3 links por hora para o mesmo e-mail (RN2)
    Dado que estou na tela "Recuperar senha"
    E já foram solicitados <links_anteriores> links dentro da mesma hora para "cliente.ativo@exemplo.test"
    Quando informo o e-mail "cliente.ativo@exemplo.test" e envio a solicitação número <numero_solicitacao>
    Então o novo link <resultado_envio>

    Exemplos:
      | fronteira | links_anteriores | numero_solicitacao | resultado_envio                                        |
      | um abaixo | 1                | 2                  | é enviado para "cliente.ativo@exemplo.test"            |
      | exato     | 2                | 3                  | é enviado para "cliente.ativo@exemplo.test"            |
      | um acima  | 3                | 4                  | não é enviado por exceder o limite de 3 links por hora |

  Cenário: C13 · Recusar nova senha igual a uma senha anterior (RN3)
    Dado que estou na tela "Criar nova senha" a partir de um link válido de "cliente.ativo@exemplo.test"
    E a senha "anterior1" já foi utilizada anteriormente por "cliente.ativo@exemplo.test"
    Quando informo "anterior1" em "Nova senha" e "anterior1" em "Confirmar nova senha" e confirmo a redefinição
    Então a alteração de senha é recusada
    E permaneço na tela "Criar nova senha"

  Cenário: C14 · Confirmação diferente da nova senha (RN5)
    Dado que estou na tela "Criar nova senha" a partir de um link válido de "cliente.ativo@exemplo.test"
    Quando informo "abc12345" em "Nova senha" e "abc12346" em "Confirmar nova senha" e confirmo a redefinição
    Então vejo a mensagem "As senhas não conferem"
    E permaneço na tela "Criar nova senha"
```

## Dados de teste
| Dado | Valor | Origem |
|---|---|---|
| Conta ativa | `cliente.ativo@exemplo.test` (situação: ativa) | tabela "Contas de HML (fictícias)" da US |
| Conta ativa recém-criada | `cliente.novo@exemplo.test` (situação: ativa, criada hoje) | tabela "Contas de HML (fictícias)" da US |
| Conta bloqueada | `cliente.bloqueado@exemplo.test` (situação: bloqueada pelo atendimento; comportamento pendente na Dúvida 1 ao PO) | tabela "Contas de HML (fictícias)" da US |
| E-mail não cadastrado | `nao.cadastrado@exemplo.test` | fictício criado no domínio `exemplo.test` para CA3 |
| E-mails em formato inválido | `cliente.exemplo.test`, `cliente@`, `@exemplo.test` | fictícios criados no domínio `exemplo.test` para CA4 |
| Senhas de referência do CA6 | `abc12345` (8 caracteres, aceita), `abc1234` (7, recusa), `abcdefgh` (sem número, recusa), `12345678` (sem letra, recusa) | seção "Exemplo" da US |
| Senhas fictícias de valores limite do CA6 | `abc123456` (9), `abcdefghij123456789` (19), `abcdefghij1234567890` (20), `abcdefghij12345678901` (21), `a1234567` (1 letra), `ab123456` (2 letras), `abcdefg1` (1 número), `abcdef12` (2 números) | fictícias criadas para valores limite de CA6 |
| Senha anterior fictícia | `anterior1` (9 caracteres, com letra e número) | fictícia criada para RN3 |
| Par de senhas divergentes | `abc12345` e `abc12346` | fictícias criadas para RN5 |

## Dúvidas ao PO
1. Como o sistema deve se comportar quando uma conta bloqueada pelo atendimento (`cliente.bloqueado@exemplo.test`) solicita recuperação de senha: envia o link normalmente, exibe a mensagem genérica do CA2 sem enviar e-mail ou exibe uma mensagem específica de conta bloqueada? Caso permita redefinir a senha, a conta continua bloqueada?
2. Qual mensagem deve ser exibida quando o cliente tenta abrir um link anterior invalidado pela solicitação de um novo link (RN1)? Deve reutilizar `"Link expirado. Solicite um novo"` ou exibir uma mensagem própria?
3. Quando o cliente ultrapassa o limite de 3 links por hora para o mesmo e-mail (RN2), qual mensagem deve aparecer na tela (mantendo ou não a mensagem genérica do CA2/CA3 para evitar enumeração de contas)? Além disso, a janela de 1 hora é móvel (60 minutos) ou por hora cheia, e o limite também vale para e-mails não cadastrados?
4. Qual mensagem deve ser exibida quando a nova senha viola a RN3 (igual a uma senha anterior)? Quantas senhas anteriores devem ser comparadas (todo o histórico ou apenas as últimas N senhas) e a senha atual/inicial (como em `cliente.novo@exemplo.test`) entra nessa verificação?
5. Em relação ao CA6 e à RN3, a nova senha pode conter caracteres especiais, espaços ou letras acentuadas? A comparação contra senhas anteriores na RN3 diferencia maiúsculas de minúsculas?
6. Na regra de validade de 30 minutos (CA5), a contagem começa na solicitação pelo cliente (`auth-service`) ou no disparo do e-mail (`notifica-service`)? E se o cliente abrir o link dentro dos 30 minutos, mas confirmar a nova senha após esse prazo, o sistema deve concluir a alteração ou rejeitar com `"Link expirado. Solicite um novo"`?
7. Na tela "Criar nova senha", qual é a ordem de precedência das mensagens quando mais de uma regra falha ao mesmo tempo (por exemplo, senha fora do CA6 e confirmação diferente da RN5, ou senha igual a anterior da RN3)?
8. Como o campo de e-mail da tela "Recuperar senha" deve tratar campo vazio, espaços antes/depois do endereço e letras maiúsculas/minúsculas (ex.: `Cliente.Ativo@exemplo.test`)?
9. Após redefinir a senha com sucesso (RN4), eventuais sessões já ativas da conta em outros dispositivos devem ser encerradas automaticamente?
