# 001 — Architecture Overview

## Visão Macro

O EcoCloset segue o padrão **MVC em 3 camadas** com .NET 10 (Blazor Web App):

```
[Browser]
    ↓ HTTPS
[Blazor Components + Pages]  ← Camada View (Boundary)
    ↓ HttpClient
[Blazor Services / API Routes] ← Camada Control
    ↓ Entity Framework Core
[MySQL]                       ← Camada Entity (via Repositories)
```

---

## Camadas e Responsabilidades

### View — `src/app/` (Pages e Components)
- Renderização SSR/SSG via .NET 10 (Blazor Web App)
- Captura de input do usuário
- **Zero lógica de negócio**
- Chama API Routes via fetch

### Control — `src/app/api/` (API Routes)
- Valida entrada com **Zod**
- Verifica autenticação via **NextAuth.js**
- Orquestra fluxo chamando Repositories e Gateway
- **Nunca acessa Prisma diretamente**

### Entity — `src/repositories/` (Repositories)
- Única camada que usa Prisma Client
- Retorna entidades de domínio tipadas
- **Nunca é chamado por outro Repository**

---

## Padrões Arquiteturais Aplicados

### BCE (Boundary-Control-Entity)
Todos os fluxos seguem os diagramas de sequência do projeto:
- **Boundary:** componente Next.js ou formulário
- **Control:** API Route correspondente
- **Entity:** Repository da entidade principal

### Repository Pattern
```typescript
// Exemplo de contrato de Repository
interface ProdutoRepository {
  buscarDisponiveis(): Promise<Produto[]>;
  buscarPorId(id: number): Promise<Produto | null>;
  salvar(dados: CriarProdutoDTO): Promise<Produto>;
  atualizar(id: number, dados: AtualizarProdutoDTO): Promise<Produto>;
  desativar(id: number): Promise<void>; // soft delete — RN-03
}
```

### Strategy — Pagamento
```
PagamentoStrategy (interface)
    ├── PixStrategy       → MercadoPago Pix SDK
    └── CartaoStrategy    → MercadoPago Cartão SDK
```

### Facade — Gateway de Integração
```
GatewayIntegracao
    ├── FreteGateway      → Melhor Envio API
    └── PagamentoGateway  → MercadoPago (delega para Strategy)
```

### Proxy — Imagens e APIs Externas
```
ImagemProxy         → lazy loading: miniatura primeiro, alta resolução sob demanda
ApiExternaProxy     → cache + retry + fallback para FreteGateway e PagamentoGateway
```

---

## Fluxo de Dados — Exemplo UC07 (Checkout)

```
Browser (TeladeCheckout)
    → POST /api/checkout/iniciar
        → validação Zod
        → verificar sessão NextAuth
        → CarrinhoRepository.obterItens()
        → ProdutoRepository.verificarDisponibilidade()
        → EnderecoRepository.obterPadrao()
        → GatewayIntegracao.FreteGateway.simular()
        → PedidoRepository.criar()
        → GatewayIntegracao.PagamentoGateway.solicitarPix()
            → PixStrategy.processar()
    ← { qrCode, copiaColaPix, pedidoId }
```

---

## Estrutura de Pastas — `src/`

```
src/
├── app/
│   ├── (public)/           # Rotas públicas (catálogo, produto, login)
│   ├── (cliente)/          # Rotas autenticadas do Cliente
│   ├── (admin)/            # Rotas autenticadas da Administradora
│   └── api/                # API Routes (Control)
│       ├── auth/
│       ├── catalogo/
│       ├── carrinho/
│       ├── checkout/
│       ├── admin/
│       └── webhooks/
├── repositories/           # Entity — acesso a dados via Prisma
├── strategies/             # Padrão Strategy (pagamento)
├── gateway/                # Padrão Facade (integrações externas)
├── proxy/                  # Padrão Proxy (imagens, APIs)
├── types/                  # TypeScript types e DTOs
└── utils/
    ├── messages.ts         # MSG01-MSG26 centralizadas
    └── hash.ts             # bcrypt helpers
```
