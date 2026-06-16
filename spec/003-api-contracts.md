# 003 — API Contracts

> Contratos de todos os endpoints REST do EcoCloset.
> Nenhum endpoint pode ser criado sem estar documentado aqui (ver `forbidden.md`).
> Autenticação via NextAuth.js — cookie httpOnly com JWT.

---

## Convenções

| Convenção | Detalhe |
|-----------|---------|
| Base URL | `/api` |
| Formato | JSON |
| Auth header | Cookie httpOnly (NextAuth) — não Bearer |
| Erros | `{ "error": "MSG-XX — texto da mensagem" }` |
| Sucesso | `{ "data": {...} }` ou `{ "data": [...] }` |

---

## Auth — `/api/auth`

### POST `/api/auth/cadastro` — UC01
**Acesso:** público

**Request:**
```json
{
  "nome": "string",
  "email": "string",
  "senha": "string",
  "confirmacaoSenha": "string"
}
```

**Response 201:**
```json
{
  "data": {
    "id": "number",
    "nome": "string",
    "email": "string"
  }
}
```

**Erros:**
| Status | Condição | MSG |
|--------|----------|-----|
| 400 | Senhas não conferem | MSG03 |
| 400 | Senha fraca | MSG04 |
| 409 | E-mail já cadastrado | MSG02 |

---

### POST `/api/auth/[...nextauth]` — UC02
> Gerenciado pelo NextAuth.js — não implementar manualmente.
> Rotas: `/api/auth/signin`, `/api/auth/signout`, `/api/auth/session`

---

## Catálogo — `/api/catalogo`

### GET `/api/catalogo` — UC03
**Acesso:** público

**Query params:**
```
?categoria=string
&tamanho=string
&preco_min=number
&preco_max=number
&estado=string
&busca=string
&page=number (default: 1)
```

**Response 200:**
```json
{
  "data": [
    {
      "id": "number",
      "nome": "string",
      "preco": "number",
      "tamanho": "string",
      "estadoConservacao": "string",
      "disponivel": true,
      "categoria": { "nome": "string" },
      "fotos": [{ "url": "string" }]
    }
  ],
  "total": "number",
  "page": "number"
}
```

**Erros:**
| Status | Condição | MSG |
|--------|----------|-----|
| 200 | Nenhum resultado (lista vazia) | MSG08 no frontend |

---

### GET `/api/catalogo/[id]` — UC04
**Acesso:** público

**Response 200:**
```json
{
  "data": {
    "id": "number",
    "nome": "string",
    "descricao": "string",
    "preco": "number",
    "tamanho": "string",
    "marca": "string",
    "material": "string",
    "estadoConservacao": "string",
    "disponivel": "boolean",
    "categoria": { "nome": "string" },
    "fotos": [{ "url": "string" }]
  }
}
```

**Erros:**
| Status | Condição | MSG |
|--------|----------|-----|
| 404 | Produto não encontrado | MSG11 |
| 410 | Produto vendido (disponivel=false) | MSG10 |

---

## Carrinho — `/api/carrinho`

### GET `/api/carrinho` — UC05
**Acesso:** Cliente autenticado

**Response 200:**
```json
{
  "data": {
    "id": "number",
    "itens": [
      {
        "produtoId": "number",
        "nome": "string",
        "preco": "number",
        "tamanho": "string",
        "foto": "string"
      }
    ],
    "subtotal": "number"
  }
}
```

---

### POST `/api/carrinho/itens` — UC05
**Acesso:** Cliente autenticado

**Request:**
```json
{ "produtoId": "number" }
```

**Response 201:**
```json
{ "data": { "mensagem": "MSG12" } }
```

**Erros:**
| Status | Condição | MSG |
|--------|----------|-----|
| 409 | Produto já no carrinho | MSG13 |
| 410 | Produto indisponível | MSG10 |

---

### DELETE `/api/carrinho/itens/[produtoId]` — UC05
**Acesso:** Cliente autenticado

**Response 200:**
```json
{ "data": { "subtotal": "number" } }
```

---

## Frete — `/api/frete`

### POST `/api/frete/calcular` — UC06
**Acesso:** público (ou Cliente autenticado)

**Request:**
```json
{
  "cep": "string",
  "produtoIds": ["number"]
}
```

**Response 200:**
```json
{
  "data": [
    {
      "transportadora": "string",
      "prazoEntrega": "number",
      "valor": "number"
    }
  ]
}
```

**Erros:**
| Status | Condição | MSG |
|--------|----------|-----|
| 400 | CEP inválido | MSG15 |
| 503 | API de frete indisponível | MSG16 |

---

## Checkout — `/api/checkout`

### POST `/api/checkout/iniciar` — UC07
**Acesso:** Cliente autenticado

**Request:**
```json
{
  "enderecoId": "number",
  "freteId": "number",
  "metodoPagamento": "PIX | CARTAO"
}
```

**Response 200 (Pix):**
```json
{
  "data": {
    "pedidoId": "number",
    "qrCode": "string",
    "copiaColaPix": "string",
    "valorTotal": "number"
  }
}
```

**Response 200 (Cartão):**
```json
{
  "data": {
    "pedidoId": "number",
    "status": "APROVADO",
    "valorTotal": "number"
  }
}
```

**Erros:**
| Status | Condição | MSG |
|--------|----------|-----|
| 409 | Produto esgotado durante checkout | MSG17 |
| 503 | Falha na API de frete | MSG16 |
| 402 | Cartão recusado | MSG18 |

---

### POST `/api/checkout/webhook` — UC07 (callback MercadoPago)
**Acesso:** apenas MercadoPago (validar assinatura HMAC obrigatório)

**Request (enviado pelo MercadoPago):**
```json
{
  "type": "payment",
  "data": { "id": "string" }
}
```

**Ações internas (sem response ao usuário):**
- Valida assinatura HMAC
- Busca status no MercadoPago SDK
- `APROVADO` → atualiza Pedido e Pagamento, marca Produto como indisponível
- `EXPIRADO` → cancela Pedido, devolve Produto ao estoque (RN-02)

**Response 200:**
```json
{ "received": true }
```

---

## Admin — `/api/admin`
> Todas as rotas exigem `session.user.perfil === 'ADMINISTRADORA'`

### GET `/api/admin/produtos` — UC08
**Query params:** `?busca=string&page=number`

**Response 200:**
```json
{
  "data": [
    {
      "id": "number",
      "nome": "string",
      "preco": "number",
      "disponivel": "boolean",
      "categoria": { "nome": "string" }
    }
  ],
  "total": "number"
}
```

---

### POST `/api/admin/produtos` — UC08
**Request:** `multipart/form-data`
```
nome: string
descricao: string
preco: number
tamanho: string
marca: string
material: string
estadoConservacao: string
categoriaId: number
fotos: File[] (mínimo 1)
```

**Response 201:**
```json
{ "data": { "id": "number", "mensagem": "MSG19" } }
```

**Erros:**
| Status | Condição | MSG |
|--------|----------|-----|
| 400 | Campos obrigatórios vazios | MSG23 |
| 400 | Formato/tamanho de imagem inválido | MSG24 |

---

### PUT `/api/admin/produtos/[id]` — UC08
**Request:** mesmo schema do POST (campos opcionais)

**Response 200:**
```json
{ "data": { "mensagem": "MSG20" } }
```

---

### DELETE `/api/admin/produtos/[id]` — UC08
> Soft delete se produto tem histórico — RN-03

**Response 200:**
```json
{ "data": { "mensagem": "MSG22" } }
```

---

### GET `/api/admin/pedidos` — UC09
**Query params:** `?status=StatusPedido&page=number`

**Response 200:**
```json
{
  "data": [
    {
      "id": "number",
      "dataPedido": "string",
      "status": "StatusPedido",
      "valorTotal": "number",
      "cliente": { "nome": "string" }
    }
  ],
  "total": "number"
}
```

---

### GET `/api/admin/pedidos/[id]` — UC09

**Response 200:**
```json
{
  "data": {
    "id": "number",
    "status": "StatusPedido",
    "valorTotal": "number",
    "valorFrete": "number",
    "dataPedido": "string",
    "cliente": { "nome": "string", "email": "string" },
    "endereco": { "logradouro": "string", "cidade": "string", "cep": "string" },
    "frete": { "transportadora": "string", "prazoEntrega": "number" },
    "itens": [{ "nome": "string", "preco": "number" }],
    "pagamento": { "metodo": "MetodoPagamento", "status": "StatusPagamento" }
  }
}
```

---

### PATCH `/api/admin/pedidos/[id]` — UC09

**Request:**
```json
{
  "status": "StatusPedido",
  "codigoRastreamento": "string"   // obrigatório se status = ENVIADO — RN-04
}
```

**Response 200:**
```json
{ "data": { "mensagem": "MSG25" } }
```

**Erros:**
| Status | Condição | MSG |
|--------|----------|-----|
| 400 | Status ENVIADO sem código de rastreamento | MSG26 |
