# 005 — Error Messages

> Catálogo completo MSG01-MSG26.
> Estas são as ÚNICAS mensagens válidas para o usuário — nunca criar novas sem aprovação.
> Centralizar em `src/utils/messages.ts`.

---

## `src/utils/messages.ts`

```typescript
export const MESSAGES = {
  // ─── Auth ───────────────────────────────────────────────────────────
  MSG01: 'Conta criada com sucesso! Seja bem-vindo ao EcoCloset.',
  MSG02: 'Este e-mail já está cadastrado em nosso sistema. Deseja efetuar o login ou recuperar sua senha?',
  MSG03: 'As senhas digitadas não coincidem. Por favor, tente novamente.',
  MSG04: 'A senha deve conter no mínimo 6 caracteres.',
  MSG05: 'Olá, {nome}! Login realizado com sucesso.',   // substituir {nome} dinamicamente
  MSG06: 'E-mail ou senha incorretos. Por favor, tente novamente.',
  MSG07: 'Por favor, preencha todos os campos obrigatórios.',

  // ─── Catálogo ───────────────────────────────────────────────────────
  MSG08: 'Nenhum produto foi encontrado para os critérios selecionados.',
  MSG09: 'Limpar filtros e ver todos os produtos.',
  MSG10: 'Ops! Este produto acabou de ser vendido e não está mais disponível.',
  MSG11: 'Desculpe, essa peça não foi encontrada em nosso acervo!',

  // ─── Carrinho ───────────────────────────────────────────────────────
  MSG12: 'Produto adicionado ao carrinho!',
  MSG13: 'Esta peça já está no seu carrinho. Como trabalhamos com peças únicas, não é possível adicionar mais de uma unidade.',
  MSG14: 'Seu carrinho está vazio. Que tal dar uma olhada no nosso acervo?',

  // ─── Frete ──────────────────────────────────────────────────────────
  MSG15: 'CEP inválido. Por favor, digite um CEP com 8 números (ex.: 01234-567).',
  MSG16: 'Não foi possível calcular o frete no momento devido a uma instabilidade no serviço de entregas. Por favor, tente novamente em alguns instantes.',

  // ─── Checkout / Pagamento ───────────────────────────────────────────
  MSG17: 'Desculpe, o item {nome} não está mais disponível e foi removido do seu carrinho.',  // substituir {nome}
  MSG18: 'Transação recusada pela operadora do cartão.',

  // ─── Admin — Produtos ───────────────────────────────────────────────
  MSG19: 'Produto cadastrado com sucesso!',
  MSG20: 'Produto atualizado com sucesso!',
  MSG21: 'Tem certeza de que deseja excluir permanentemente o produto {nome}?',  // substituir {nome}
  MSG22: 'Produto removido com sucesso!',
  MSG23: 'Por favor, preencha todos os campos obrigatórios e envie ao menos uma foto.',
  MSG24: 'Erro no upload: Formato de imagem inválido. Utilize JPG ou PNG de até 5MB.',

  // ─── Admin — Pedidos ────────────────────────────────────────────────
  MSG25: 'Pedido atualizado com sucesso!',
  MSG26: "Para alterar o status para 'Enviado', é obrigatório informar o código de rastreamento.",
} as const;

export type MessageKey = keyof typeof MESSAGES;
```

---

## Contexto de uso por UC

| MSG | UC | Quando exibir |
|-----|----|---------------|
| MSG01 | UC01 | Cadastro concluído com sucesso |
| MSG02 | UC01/FE03 | E-mail já cadastrado |
| MSG03 | UC01/FE01 | Senhas não conferem |
| MSG04 | UC01/FE02 | Senha fraca |
| MSG05 | UC02 | Login realizado |
| MSG06 | UC02/FE02 | Credenciais inválidas — **genérica, nunca indicar qual campo** |
| MSG07 | UC02/FE01 | Campos obrigatórios vazios no login |
| MSG08 | UC03/FE01 | Nenhum produto encontrado nos filtros/busca |
| MSG09 | UC03/FE01 | Botão para limpar filtros |
| MSG10 | UC04/FE01 | Produto vendido antes de abrir a página |
| MSG11 | UC04/FE02 | ID inválido / link quebrado |
| MSG12 | UC05 | Produto adicionado ao carrinho |
| MSG13 | UC05/FE01 | Produto já no carrinho |
| MSG14 | UC05/FE02 | Carrinho vazio |
| MSG15 | UC06/FE01 | CEP inválido |
| MSG16 | UC06/FE02 | API de frete indisponível |
| MSG17 | UC07/FE01 | Produto esgotado durante checkout |
| MSG18 | UC07/FE03 | Cartão recusado |
| MSG19 | UC08 | Produto cadastrado |
| MSG20 | UC08/FA02 | Produto atualizado |
| MSG21 | UC08/FA03 | Confirmação de exclusão |
| MSG22 | UC08/FA03 | Produto removido |
| MSG23 | UC08/FE01 | Campos obrigatórios no cadastro de produto |
| MSG24 | UC08/FE02 | Upload de imagem inválido |
| MSG25 | UC09 | Pedido atualizado |
| MSG26 | UC09/FE01 | Código de rastreamento ausente ao marcar ENVIADO |

---

## Regras de uso

```
✅ Sempre importar de src/utils/messages.ts — nunca string literal direta
✅ MSG05, MSG17 e MSG21 têm placeholder {nome} — substituir dinamicamente
✅ MSG06 é SEMPRE genérica — nunca indicar se é e-mail ou senha (segurança)
✅ MSG09 é um label de botão, não mensagem de erro
❌ Nunca criar mensagem nova sem adicionar aqui e obter aprovação
❌ Nunca alterar o texto das mensagens sem aprovação de Mariana
```
