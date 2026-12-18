# LOJA-201 · Recuperar senha por e-mail

> **Material de treinamento: tudo aqui é fictício.** A "Loja Exemplo" (loja-exemplo.test), as contas, os e-mails e o ID LOJA-201 foram criados para a Academia de QE.

| Campo | Valor |
|---|---|
| Tipo | História de usuário |
| ID | LOJA-201 (fictício) |
| Épico | Conta do cliente |
| Status | Pronta para refinamento |
| Prioridade | Alta |
| Componentes | Front-end de login · serviço de autenticação (`auth-service`) · envio de e-mail (`notifica-service`) |
| Ambiente de homologação | https://hml.loja-exemplo.test |

---

## Contexto

Hoje, quem esquece a senha precisa ligar para o atendimento, que redefine a senha manualmente. São cerca de 300 chamados por semana. O objetivo é o próprio cliente recuperar o acesso por um link enviado ao e-mail cadastrado, sem revelar se um e-mail existe ou não na base.

## História

**Como** cliente da Loja Exemplo que esqueceu a senha,
**quero** receber um link no meu e-mail para criar uma senha nova,
**para** voltar a acessar a minha conta sem ligar para o atendimento.

## Critérios de aceite

- **CA1**: Na tela de login, o link "Esqueci minha senha" leva para a tela "Recuperar senha".
- **CA2**: Ao informar um e-mail cadastrado e clicar em **Enviar link**, o sistema envia o link de redefinição e exibe "Se o e-mail estiver cadastrado, você receberá um link em instantes".
- **CA3**: Ao informar um e-mail **não** cadastrado, a tela exibe a **mesma** mensagem do CA2 e nenhum e-mail é enviado.
- **CA4**: E-mail em formato inválido exibe "Informe um e-mail válido" e nada é enviado.
- **CA5**: O link vale por **30 minutos**. Depois disso, ao abrir o link, a tela exibe "Link expirado. Solicite um novo".
- **CA6**: A nova senha deve ter de **8 a 20 caracteres**, com pelo menos **uma letra e um número**. Fora disso: "A senha não atende aos requisitos".
- **CA7**: O link é de **uso único**. Depois de redefinir a senha, abrir o mesmo link exibe "Link já utilizado".

## Regras de negócio

- **RN1**: Ao pedir um novo link, o link anterior deixa de valer.
- **RN2**: O cliente pode pedir no máximo **3 links por hora** para o mesmo e-mail.
- **RN3**: A nova senha não pode ser igual às senhas anteriores.
- **RN4**: Depois de redefinir a senha, o cliente é levado à tela de login com a mensagem "Senha alterada. Entre com a nova senha".
- **RN5**: Os campos "Nova senha" e "Confirmar nova senha" precisam ser iguais. Se não forem: "As senhas não conferem".

### Contas de HML (fictícias)

| E-mail | Situação da conta |
|---|---|
| cliente.ativo@exemplo.test | ativa |
| cliente.novo@exemplo.test | ativa, criada hoje |
| cliente.bloqueado@exemplo.test | bloqueada pelo atendimento |

## Fora de escopo

- Recuperação por SMS ou por aplicativo.
- Alteração de senha pelo cliente logado (tela "Minha conta").
- Login social.

## Telas e mensagens

**Telas:** Login › "Recuperar senha" › e-mail com o link › "Criar nova senha".

| Situação | Mensagem exibida |
|---|---|
| Link solicitado (e-mail cadastrado ou não) | "Se o e-mail estiver cadastrado, você receberá um link em instantes" |
| E-mail em formato inválido | "Informe um e-mail válido" |
| Link com mais de 30 minutos | "Link expirado. Solicite um novo" |
| Link usado de novo | "Link já utilizado" |
| Senha fora das regras | "A senha não atende aos requisitos" |
| Confirmação diferente | "As senhas não conferem" |
| Senha redefinida | "Senha alterada. Entre com a nova senha" |

## Exemplo

Senhas para conferir o CA6: `abc12345` (8 caracteres, aceita) · `abc1234` (7, recusa) · `abcdefgh` (sem número, recusa) · `12345678` (sem letra, recusa).
