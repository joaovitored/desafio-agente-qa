# LOJA-214 · Lista de desejos

> **Material de treinamento: tudo aqui é fictício.** A "Loja Exemplo" (loja-exemplo.test), os produtos, os preços e o ID LOJA-214 foram criados para a Academia de QE.

| Campo | Valor |
|---|---|
| Tipo | História de usuário |
| ID | LOJA-214 (fictício) |
| Épico | Catálogo e descoberta |
| Status | Pronta para refinamento |
| Prioridade | Média |
| Componentes | Front-end da página de produto · serviço de lista de desejos (`desejos-service`) |
| Ambiente de homologação | https://hml.loja-exemplo.test |

---

## Contexto

Muitos clientes colocam produtos no carrinho só para "guardar" e depois abandonam o carrinho, o que distorce as métricas de abandono. A Loja Exemplo quer uma lista de desejos separada do carrinho, para o cliente salvar produtos e comprar depois. Quando o preço de um produto da lista baixar, o cliente deve ser avisado.

## História

**Como** cliente da Loja Exemplo,
**quero** salvar produtos numa lista de desejos,
**para** encontrar e comprar esses produtos depois.

## Critérios de aceite

- **CA1**: O cliente logado clica no ícone de coração na página do produto. O produto entra em "Minha lista de desejos" e o coração fica preenchido.
- **CA2**: Clicar de novo no coração preenchido remove o produto da lista e o coração volta a ficar vazio.
- **CA3**: Um cliente **não logado** que clica no coração é levado ao login. Depois de entrar, volta para a página do produto, já com o produto na lista.
- **CA4**: A lista aceita até **50 produtos**. Ao tentar incluir o 51º: "Sua lista atingiu o limite de 50 produtos".
- **CA5**: Um produto **sem estoque** continua na lista, com a etiqueta "Indisponível" e o botão **Adicionar ao carrinho** desabilitado.
- **CA6**: Na lista, **Adicionar ao carrinho** coloca **1 unidade** no carrinho e mantém o produto na lista.

## Regras de negócio

- **RN1**: A lista mostra primeiro os produtos incluídos mais recentemente.
- **RN2**: O preço exibido na lista é sempre o preço **atual** do produto, não o preço de quando ele foi incluído.
- **RN3**: Quando o preço de um produto da lista baixar, o cliente é avisado.
- **RN4**: O mesmo produto não pode aparecer duas vezes na lista.
- **RN5**: Os valores são exibidos em reais, com duas casas decimais (ex.: R$ 89,90).

### Produtos de HML (fictícios)

| Produto | Preço | Estoque |
|---|---|---|
| Garrafa térmica 1 L | R$ 89,90 | 12 unidades |
| Mochila de notebook | R$ 219,00 | 3 unidades |
| Luminária de mesa | R$ 129,90 | 0 (sem estoque) |

Conta de HML com 49 produtos na lista: `cliente.lista49@exemplo.test`.

## Fora de escopo

- Compartilhar a lista com outras pessoas.
- Várias listas por cliente (há só uma).
- Lista de desejos no aplicativo móvel.

## Telas e mensagens

**Telas:** página do produto (ícone de coração) › "Minha conta" › "Minha lista de desejos".

| Situação | Mensagem ou estado exibido |
|---|---|
| Produto incluído | coração preenchido + aviso "Produto salvo na sua lista" |
| Produto removido | coração vazio + aviso "Produto removido da sua lista" |
| Limite atingido | "Sua lista atingiu o limite de 50 produtos" |
| Produto sem estoque | etiqueta "Indisponível" e botão desabilitado |
