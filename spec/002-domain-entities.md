# 002 — Domain Entities

> Fonte única de verdade para entidades, atributos e enums.
> Espelha o Diagrama de Classes (seção 8 do documento de projeto).
> Claude usa EXATAMENTE estes nomes em código, tabelas e comentários.

---

## Enums

```typescript
enum StatusPedido {
  AGUARDANDO_PAGAMENTO = 'AGUARDANDO_PAGAMENTO',
  PAGO                 = 'PAGO',
  ENVIADO              = 'ENVIADO',
  ENTREGUE             = 'ENTREGUE',
  CANCELADO            = 'CANCELADO',
}

enum StatusPagamento {
  PENDENTE  = 'PENDENTE',
  APROVADO  = 'APROVADO',
  RECUSADO  = 'RECUSADO',
  EXPIRADO  = 'EXPIRADO',   // Pix não pago dentro do prazo — RN-02
}

enum MetodoPagamento {
  PIX    = 'PIX',
  CARTAO = 'CARTAO',
}
```

---

## Entidades

### Usuario (abstract)
```typescript
interface Usuario {
  id: number;
  nome: string;
  email: string;
  senha: string;       // sempre bcrypt — nunca expor em resposta de API (RN-06)
  login(): void;
  alterarSenha(): void;
}
```

### Cliente extends Usuario
```typescript
interface Cliente extends Usuario {
  // herda todos os campos de Usuario
  // associações: Endereco[], Carrinho, Pedido[]
}
```

### Administradora extends Usuario
```typescript
interface Administradora extends Usuario {
  nivelAcesso: number;
}
```

### Endereco
```typescript
interface Endereco {
  id: number;
  logradouro: string;
  bairro: string;
  cidade: string;
  estado: string;
  cep: string;
  // pertence a: Cliente (1 cliente → 0..* enderecos)
  // referenciado em: Pedido (1 pedido → 1 endereco) — RN-05
}
```

### Categoria
```typescript
interface Categoria {
  id: number;
  nome: string;
  // 1 Categoria → 0..* Produtos
}
```

### Produto
```typescript
interface Produto {
  id: number;
  nome: string;
  descricao: string;
  preco: number;          // Double — nunca Float por questões de precisão monetária
  tamanho: string;
  marca: string;
  material: string;
  estadoConservacao: string;
  disponivel: boolean;    // false após venda — RN-01 (estoque máximo = 1)
  categoriaId: number;
  // composição: FotoProduto[] (1..*)
  // referenciado em: ItemCarrinho, ItemPedido (0..1) — RN-01
}
```

### FotoProduto
```typescript
interface FotoProduto {
  id: number;
  url: string;            // URL do AWS S3
  produtoId: number;
  // pertence a: Produto (composição — não existe sem Produto)
}
```

### Carrinho
```typescript
interface Carrinho {
  id: number;
  dataCriacao: Date;
  clienteId: number;
  // composição: ItemCarrinho[] (0..*)
  // 1 Cliente → 1 Carrinho ativo
}
```

### ItemCarrinho
```typescript
interface ItemCarrinho {
  quantidade: number;     // sempre 1 — RN-01
  carrinhoId: number;
  produtoId: number;
  // * ItemCarrinho → 1 Produto
  // múltiplos carrinhos podem ter o mesmo Produto (concorrência — UC07/FE01)
}
```

### Pedido
```typescript
interface Pedido {
  id: number;
  dataPedido: Date;
  status: StatusPedido;
  valorFrete: number;
  valorTotal: number;
  clienteId: number;
  freteId: number;        // obrigatório — 1 Pedido → 1 Frete
  enderecoId: number;     // obrigatório — RN-05 (endereço no momento da compra)
  // composição: ItemPedido[] (1..*)
  // 0..1 Pagamento
}
```

### ItemPedido
```typescript
interface ItemPedido {
  id: number;
  quantidade: number;     // sempre 1 — RN-01
  precoUnitario: number;  // preço congelado no momento da compra
  pedidoId: number;
  produtoId: number;
  calcularSubtotal(): number;
  // 0..1 ItemPedido → 1 Produto (cada Produto vendido apenas uma vez — RN-01)
}
```

### Frete
```typescript
interface Frete {
  id: number;
  transportadora: string; // ex: "PAC", "SEDEX"
  prazoEntrega: number;   // em dias úteis
  valor: number;
  // 1 Frete → referenciado por 1 Pedido
}
```

### Pagamento
```typescript
interface Pagamento {
  id: number;
  metodo: MetodoPagamento;
  status: StatusPagamento;
  valor: number;
  dataPagamento: Date;
  pedidoId: number;
  // 0..1 Pagamento → 1 Pedido
}
```

---

## Relacionamentos (resumo)

```
Usuario (abstract)
    ├── Cliente
    │   ├── possui 0..* Endereco
    │   ├── possui 1 Carrinho
    │   │   └── composto por 0..* ItemCarrinho → * Produto
    │   └── realiza 0..* Pedido
    │       ├── entrega em 1 Endereco        (RN-05)
    │       ├── tem 1 Frete
    │       ├── tem 0..1 Pagamento
    │       └── composto por 1..* ItemPedido → 0..1 Produto (RN-01)
    └── Administradora

Produto
    ├── pertence a 1 Categoria
    └── composto por 1..* FotoProduto
```

---

## DTOs (exemplos para API Routes)

```typescript
// Criar produto
type CriarProdutoDTO = Omit<Produto, 'id' | 'disponivel'>;

// Resposta pública de produto (sem campos internos)
type ProdutoPublicoDTO = Omit<Produto, 'categoriaId'> & {
  categoria: Pick<Categoria, 'nome'>;
  fotos: Pick<FotoProduto, 'url'>[];
};

// Criar pedido
type CriarPedidoDTO = {
  carrinhoId: number;
  enderecoId: number;
  freteId: number;
  metodoPagamento: MetodoPagamento;
};
```
