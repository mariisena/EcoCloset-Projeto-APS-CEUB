# constitution.md — EcoCloset
> Fonte autoritária de verdade arquitetural. Nenhum agente de IA ou desenvolvedor
> pode violar as restrições aqui definidas sem aprovação explícita de Mariana.

## Histórico de Versões
| Versão | Data | Mudança | Autor |
|--------|------|---------|-------|
| 1.0.0 | 2026-06-15 | Versão inicial (Node) | Mariana + Claude |
| 2.0.0 | 2026-06-15 | Migração para C# e .NET 10 | Mariana + Antigravity |

---

## 1. Visão Geral do Sistema

O **EcoCloset** é uma plataforma web de e-commerce especializada em brechós online,
projetada para promover economia circular e consumo sustentável no setor têxtil.

| Atributo | Valor |
|----------|-------|
| Tipo | Aplicação web responsiva (Blazor Web App .NET 10) |
| Modelo de negócio | B2C — Administradora gerencia catálogo; Clientes compram |
| Atores | Cliente, Administradora, Sistema de Frete (externo), Gateway de Pagamento (externo) |
| Regulatório | Conformidade obrigatória com LGPD |
| Escopo MVP | 7 funcionalidades — ver `spec/` |

---

## 2. Invariantes de Domínio (Regras de Negócio Fixas)

| # | Regra | Impacto Técnico |
|---|-------|-----------------|
| RN-01 | Cada produto é uma peça única — estoque máximo = 1 | EF Core: `ItemPedido` possui `ProdutoId` como `.IsUnique()` |
| RN-02 | Pix expirado cancela pedido e devolve produto ao estoque | Webhook do MercadoPago aciona rollback de status |
| RN-03 | Exclusão de produto com histórico de vendas é soft delete | EF Core: `.HasQueryFilter(p => p.Disponivel)` — nunca DELETE físico |
| RN-04 | Código de rastreamento obrigatório ao mudar status para ENVIADO | Validação (FluentValidation) antes de persistir no DbContext |
| RN-05 | Pedido registra o endereço no momento da compra | Endereço referenciado no Pedido (Foreign Key obrigatória) |
| RN-06 | Senha armazenada exclusivamente como hash bcrypt/Identity | Usar ASP.NET Core Identity PasswordHasher, nunca texto plano |

---

## 3. Pilares Arquiteturais Fixos

### 3.1 Padrão: MVC em 3 Camadas + Clean Architecture

```
[View — Blazor Components (.razor)]
        ↓
[Controllers — Endpoints / Services]
        ↓
[Repositories — Entity Framework Core + MySQL]
```

- **View:** apenas renderização e captura de input — zero lógica de negócio.
- **Controllers/Services (Control):** orquestração de fluxos — não acessa o `DbContext` diretamente.
- **Repositories (Entity):** única camada autorizada a usar Entity Framework Core para persistir dados.

### 3.2 Padrões de Design Obrigatórios

| Padrão | Onde | Justificativa |
|--------|------|---------------|
| BCE (Boundary-Control-Entity) | Todos os fluxos dos diagramas de sequência | Padrão definido nos artefatos UML |
| Repository Pattern | Acesso a dados de todas as entidades | Desacopla negócio da persistência |
| Facade | Serviços de Pedido + `GatewayIntegracao` | Centraliza checkout e APIs externas |
| Strategy | Processamento de pagamento (Pix / Cartão) | Open/Closed — extensível sem modificar código |
| Proxy | Imagens e chamadas a APIs externas | Lazy loading, cache, tratamento de falhas |

### 3.3 Proibições Absolutas

```
❌ Entity/Repository chamando outro Entity/Repository diretamente
❌ Controller acessando DbContext sem passar pelo Repository
❌ Lógica de negócio em arquivos .razor (View) ou Code-Behind
❌ DELETE físico via EF Core em produto com histórico de pedidos
❌ Senha, token ou chave de API em texto plano no código
❌ Cookies ou Sessões sem a devida criptografia do ASP.NET Core
❌ Chamada direta a API de frete ou pagamento fora do Gateway
❌ Instalação de pacote NuGet sem aprovação humana explícita
❌ Criação de Endpoint não especificado nos arquivos spec/
❌ Mensagem de erro revelando qual campo está errado no login
❌ Variável sensível hardcoded — usar appsettings.json / User Secrets
```

---

## 4. Stack Tecnológica (Fixada via ADR-001)

| Camada | Tecnologia | Status |
|--------|-----------|--------|
| Frontend | Blazor Web App (.NET 10) + MudBlazor | FIXO |
| Backend | C# .NET 10 | FIXO |
| ORM | Entity Framework Core 10 | FIXO |
| Banco de Dados | MySQL (porta 3306) | FIXO |
| Auth | ASP.NET Core Identity | FIXO |
| Storage de Imagens | AWS S3 ou Azure Blob | FIXO |
| Gateway de Pagamento | MercadoPago SDK (.NET) | FIXO |
| API de Frete | Melhor Envio | FIXO |
| Deploy | Azure App Service / Railway | SUGERIDO |
| CI/CD | GitHub Actions | SUGERIDO |
| Testes | xUnit + Moq + BUnit | SUGERIDO |

---

## 5. Glossário de Domínio (Nomes Canônicos)

> A IA (Antigravity) usa EXATAMENTE estes nomes em código, variáveis, classes e comentários.

| Conceito | Nome Canônico | Nunca usar |
|---------|--------------|------------|
| Usuário administrador | `Administradora` | Admin, AdminUser, Administrator |
| Usuário comprador | `Cliente` | User, Customer, Buyer |
| Produto à venda | `Produto` | Item, SKU, Product |
| Foto do produto | `FotoProduto` | Image, ProductImage, Photo |
| Pedido de compra | `Pedido` | Order, Purchase |
| Item dentro do pedido | `ItemPedido` | OrderItem, LineItem |
| Carrinho ativo | `Carrinho` | Cart, Basket |
| Item no carrinho | `ItemCarrinho` | CartItem |
| Endereço de entrega | `Endereco` | Address, DeliveryAddress |
| Frete calculado | `Frete` | Shipping, Delivery |
| Pagamento da compra | `Pagamento` | Payment, Transaction |
| Categoria do produto | `Categoria` | Category, Tag, Type |

---

## 6. Protocolo Humano-IA

| Responsabilidade | Mariana (humana) | Antigravity (IA) |
|-----------------|------------------|-------------|
| Definir regras de negócio | ✅ Decisão final | ❌ Nunca decide |
| Aprovar specs | ✅ Obrigatório | ✅ Sugere rascunho |
| Gerar código C# | ✅ Revisa e aprova | ✅ Implementa conforme spec |
| Executar migrations | ✅ Revisão obrigatória | ✅ Sugere comandos CLI |
| Aprovar pacotes NuGet | ✅ Decisão final | ✅ Sugere com justificativa |
| Alterar esta constitution | ✅ Decisão final | ❌ Apenas sugere |
