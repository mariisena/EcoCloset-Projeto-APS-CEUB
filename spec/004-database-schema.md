# 004 — Database Schema (Entity Framework Core 10)

> Modelagem EF Core completa do EcoCloset (Code First).
> Espelha o Diagrama de Classes (seção 8 do documento de projeto).
> Banco: MySQL 8.x via `Pomelo.EntityFrameworkCore.MySql`

---

## Modelos (`src/Models/`)

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using Microsoft.AspNetCore.Identity;

namespace EcoCloset.Models;

// ─────────────────────────────────────────
// ENUMS
// ─────────────────────────────────────────
public enum StatusPedido { AguardandoPagamento, Pago, Enviado, Entregue, Cancelado }
public enum StatusPagamento { Pendente, Aprovado, Recusado, Expirado }
public enum MetodoPagamento { Pix, Cartao }

// ─────────────────────────────────────────
// USUÁRIO (Base Identity)
// ─────────────────────────────────────────
public class Usuario : IdentityUser<int>
{
    [Required, MaxLength(100)] public string Nome { get; set; } = string.Empty;
    [Required, MaxLength(50)] public string Perfil { get; set; } = "CLIENTE"; // "CLIENTE" | "ADMINISTRADORA"
    
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;

    public virtual Cliente? Cliente { get; set; }
    public virtual Administradora? Administradora { get; set; }
}

public class Cliente
{
    [Key] public int UsuarioId { get; set; }
    public virtual Usuario Usuario { get; set; } = null!;

    public virtual ICollection<Endereco> Enderecos { get; set; } = new List<Endereco>();
    public virtual Carrinho? Carrinho { get; set; }
    public virtual ICollection<Pedido> Pedidos { get; set; } = new List<Pedido>();
}

public class Administradora
{
    [Key] public int UsuarioId { get; set; }
    public int NivelAcesso { get; set; } = 1;
    
    public virtual Usuario Usuario { get; set; } = null!;
}

// ─────────────────────────────────────────
// ENDEREÇO
// ─────────────────────────────────────────
public class Endereco
{
    [Key] public int Id { get; set; }
    [Required, MaxLength(150)] public string Logradouro { get; set; } = string.Empty;
    [Required, MaxLength(100)] public string Bairro { get; set; } = string.Empty;
    [Required, MaxLength(100)] public string Cidade { get; set; } = string.Empty;
    [Required, MaxLength(2)] public string Estado { get; set; } = string.Empty;
    [Required, MaxLength(9)] public string Cep { get; set; } = string.Empty;

    public int ClienteId { get; set; }
    public virtual Cliente Cliente { get; set; } = null!;

    public virtual ICollection<Pedido> Pedidos { get; set; } = new List<Pedido>();
}

// ─────────────────────────────────────────
// CATEGORIA E PRODUTO
// ─────────────────────────────────────────
public class Categoria
{
    [Key] public int Id { get; set; }
    [Required, MaxLength(100)] public string Nome { get; set; } = string.Empty;
    
    public virtual ICollection<Produto> Produtos { get; set; } = new List<Produto>();
}

public class Produto
{
    [Key] public int Id { get; set; }
    [Required, MaxLength(150)] public string Nome { get; set; } = string.Empty;
    [Required] public string Descricao { get; set; } = string.Empty;
    [Column(TypeName = "decimal(10, 2)")] public decimal Preco { get; set; }
    
    [Required, MaxLength(10)] public string Tamanho { get; set; } = string.Empty;
    [Required, MaxLength(100)] public string Marca { get; set; } = string.Empty;
    [Required, MaxLength(100)] public string Material { get; set; } = string.Empty;
    [Required, MaxLength(50)] public string EstadoConservacao { get; set; } = string.Empty;
    
    public bool Disponivel { get; set; } = true; // RN-03: Soft Delete (Global Query Filter)

    public int CategoriaId { get; set; }
    public virtual Categoria Categoria { get; set; } = null!;

    public virtual ICollection<FotoProduto> Fotos { get; set; } = new List<FotoProduto>();
    public virtual ICollection<ItemCarrinho> ItensCarrinho { get; set; } = new List<ItemCarrinho>();
    public virtual ItemPedido? ItemPedido { get; set; } // 0..1 — RN-01: peça única, vendida uma vez

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
}

public class FotoProduto
{
    [Key] public int Id { get; set; }
    [Required, MaxLength(255)] public string Url { get; set; } = string.Empty; // AWS S3 URL
    
    public int ProdutoId { get; set; }
    public virtual Produto Produto { get; set; } = null!;
}

// ─────────────────────────────────────────
// CARRINHO
// ─────────────────────────────────────────
public class Carrinho
{
    [Key] public int Id { get; set; }
    public DateTime DataCriacao { get; set; } = DateTime.UtcNow;
    public bool Ativo { get; set; } = true;

    public int ClienteId { get; set; }
    public virtual Cliente Cliente { get; set; } = null!;

    public virtual ICollection<ItemCarrinho> Itens { get; set; } = new List<ItemCarrinho>();
}

public class ItemCarrinho
{
    public int Quantidade { get; set; } = 1; // sempre 1 — RN-01

    public int CarrinhoId { get; set; }
    public virtual Carrinho Carrinho { get; set; } = null!;

    public int ProdutoId { get; set; }
    public virtual Produto Produto { get; set; } = null!;
}

// ─────────────────────────────────────────
// FRETE
// ─────────────────────────────────────────
public class Frete
{
    [Key] public int Id { get; set; }
    [Required, MaxLength(100)] public string Transportadora { get; set; } = string.Empty;
    public int PrazoEntrega { get; set; } // dias úteis
    [Column(TypeName = "decimal(10, 2)")] public decimal Valor { get; set; }

    public virtual Pedido? Pedido { get; set; }
}

// ─────────────────────────────────────────
// PEDIDO E PAGAMENTO
// ─────────────────────────────────────────
public class Pedido
{
    [Key] public int Id { get; set; }
    public DateTime DataPedido { get; set; } = DateTime.UtcNow;
    public StatusPedido Status { get; set; } = StatusPedido.AguardandoPagamento;
    [Column(TypeName = "decimal(10, 2)")] public decimal ValorFrete { get; set; }
    [Column(TypeName = "decimal(10, 2)")] public decimal ValorTotal { get; set; }

    public int ClienteId { get; set; }
    public virtual Cliente Cliente { get; set; } = null!;

    public int FreteId { get; set; }
    public virtual Frete Frete { get; set; } = null!;

    public int EnderecoId { get; set; } // RN-05
    public virtual Endereco Endereco { get; set; } = null!;

    public virtual ICollection<ItemPedido> Itens { get; set; } = new List<ItemPedido>();
    public virtual Pagamento? Pagamento { get; set; }

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
}

public class ItemPedido
{
    [Key] public int Id { get; set; }
    public int Quantidade { get; set; } = 1; // sempre 1 — RN-01
    [Column(TypeName = "decimal(10, 2)")] public decimal PrecoUnitario { get; set; }

    public int PedidoId { get; set; }
    public virtual Pedido Pedido { get; set; } = null!;

    public int ProdutoId { get; set; } 
    public virtual Produto Produto { get; set; } = null!;
}

public class Pagamento
{
    [Key] public int Id { get; set; }
    public MetodoPagamento Metodo { get; set; }
    public StatusPagamento Status { get; set; } = StatusPagamento.Pendente;
    [Column(TypeName = "decimal(10, 2)")] public decimal Valor { get; set; }
    public DateTime? DataPagamento { get; set; }

    public int PedidoId { get; set; }
    public virtual Pedido Pedido { get; set; } = null!;

    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;
}
```

---

## Mapeamento no DbContext (Fluent API)

O arquivo `EcoClosetDbContext.cs` concentrará as regras de negócio de banco de dados e definições de chaves:

```csharp
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;

namespace EcoCloset.Data;

public class EcoClosetDbContext : IdentityDbContext<Usuario, IdentityRole<int>, int>
{
    public EcoClosetDbContext(DbContextOptions<EcoClosetDbContext> options) : base(options) { }

    public DbSet<Cliente> Clientes { get; set; }
    public DbSet<Administradora> Administradoras { get; set; }
    public DbSet<Endereco> Enderecos { get; set; }
    public DbSet<Categoria> Categorias { get; set; }
    public DbSet<Produto> Produtos { get; set; }
    public DbSet<FotoProduto> FotosProduto { get; set; }
    public DbSet<Carrinho> Carrinhos { get; set; }
    public DbSet<ItemCarrinho> ItensCarrinho { get; set; }
    public DbSet<Frete> Fretes { get; set; }
    public DbSet<Pedido> Pedidos { get; set; }
    public DbSet<ItemPedido> ItensPedido { get; set; }
    public DbSet<Pagamento> Pagamentos { get; set; }

    protected override void OnModelCreating(ModelBuilder builder)
    {
        base.OnModelCreating(builder);

        // Nomenclatura snake_case para tabelas via reflection ou manual (Exemplo parcial)
        builder.Entity<FotoProduto>().ToTable("fotos_produto");
        builder.Entity<ItemCarrinho>().ToTable("itens_carrinho");
        builder.Entity<ItemPedido>().ToTable("itens_pedido");

        // Regra de Negócio: Soft Delete Global (RN-03)
        builder.Entity<Produto>().HasQueryFilter(p => p.Disponivel);

        // Chave Composta em ItemCarrinho
        builder.Entity<ItemCarrinho>()
            .HasKey(ic => new { ic.CarrinhoId, ic.ProdutoId });

        // RN-01 (Estoque único): Garantir que o produto não se repita em múltiplos ItemPedido globalmente
        builder.Entity<ItemPedido>()
            .HasIndex(ip => ip.ProdutoId)
            .IsUnique();

        // Relacionamentos 1:1
        builder.Entity<Pedido>()
            .HasOne(p => p.Frete)
            .WithOne(f => f.Pedido)
            .HasForeignKey<Pedido>(p => p.FreteId);

        builder.Entity<Pedido>()
            .HasOne(p => p.Pagamento)
            .WithOne(pag => pag.Pedido)
            .HasForeignKey<Pagamento>(pag => pag.PedidoId);

        builder.Entity<Cliente>()
            .HasOne(c => c.Carrinho)
            .WithOne(car => car.Cliente)
            .HasForeignKey<Carrinho>(car => car.ClienteId);
            
        // Nome Único para Categoria
        builder.Entity<Categoria>()
            .HasIndex(c => c.Nome)
            .IsUnique();
    }
}
```

---

## Índices recomendados (Gerados pelo EF)

O EF Core vai gerar automaticamente índices para as *Foreign Keys*. Além deles, explicitamos na Fluent API:
- `idx_produtos_categoria`: gerado automaticamente na FK `CategoriaId`.
- `idx_pedidos_cliente`: gerado automaticamente na FK `ClienteId`.
- `idx_item_pedido_produto`: único (RN-01), gerado na criação do index de `ProdutoId` no ItemPedido.

Para filtros frequentes, você pode adicionar na Fluent API:
```csharp
builder.Entity<Pedido>().HasIndex(p => p.Status);
```

---

## Regras de Negócio no Schema

| RN | Como está garantida no schema EF Core |
|----|-------------------------------|
| RN-01 (estoque = 1) | `builder.Entity<ItemPedido>().HasIndex(ip => ip.ProdutoId).IsUnique()` — impede o mesmo produto em dois pedidos |
| RN-03 (soft delete) | `HasQueryFilter(p => p.Disponivel)` no `Produto`. Queries sempre omitem roupas vendidas (exceto com `.IgnoreQueryFilters()`) |
| RN-05 (endereço no pedido) | `public int EnderecoId` na classe `Pedido` sem `?` indica que é obrigatório (*Required* / *NotNull*) |
| RN-06 (senha hash) | Garantida automaticamente pelo `IdentityDbContext` e o uso de `PasswordHasher` do ASP.NET Core |
