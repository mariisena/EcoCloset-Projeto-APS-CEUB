# database.md — Banco de Dados EcoCloset

## Provedor
- **MySQL** obrigatório em todos os ambientes
- Local: porta 3306, banco `ecocloset`
- Produção: Railway MySQL ou Azure SQL Edge/MySQL
- Biblioteca: `Pomelo.EntityFrameworkCore.MySql`

## Entity Framework Core (EF Core 10) — Regras
- As classes do `Models/` e o mapeamento no `DbContext` são a fonte única de verdade do banco (Code First).
- Nenhuma query SQL raw sem aprovação — usar Fluent API e LINQ sempre.
- Exceção aceita: relatórios complexos podem usar `_context.Database.ExecuteSqlRawAsync` caso LINQ seja ineficiente.

## Migrations
```bash
# Criar migration
dotnet ef migrations add DescricaoEmPortugues -o Database/Migrations

# Atualizar banco
dotnet ef database update

# Exemplos de nomes corretos
dotnet ef migrations add AdicionaStatusExpiradoPagamento
dotnet ef migrations add CriaTabelaFotoProduto
dotnet ef migrations add AdicionaSoftDeleteProduto
```

### Regras de Migration
- Nome sempre em PascalCase, descritivo e em português.
- Nunca deletar migration já aplicada em produção.
- Migration que remove coluna exige backup documentado antes de executar.
- **PR com migration = revisão humana obrigatória — não pode ser mergeado só pela IA**

## Convenções de Tabelas (EF Core Mapping)
| Regra | Exemplo (Mapeamento) |
|-------|---------|
| Nome das classes | `PascalCase` singular (`Produto`) |
| Nomes de tabelas no BD | `snake_case` plural (`produtos`, configurado via Fluent API ou Attributes) |
| Chave primária | Propriedade `Id` (`public int Id { get; set; }`) |
| Foreign keys | `public int PedidoId { get; set; }` e navigation property `public Pedido Pedido { get; set; }` |
| Timestamps | `CreatedAt`, `UpdatedAt` manipulados no `SaveChanges` do DbContext |
| Soft delete | Propriedade `Ativo` ou `Disponivel` (Global Query Filter no EF Core) |

## Enums obrigatórios no C#
```csharp
public enum StatusPedido {
  AguardandoPagamento,
  Pago,
  Enviado,
  Entregue,
  Cancelado
}

public enum StatusPagamento {
  Pendente,
  Aprovado,
  Recusado,
  Expirado
}

public enum MetodoPagamento {
  Pix,
  Cartao
}
```

## Checklist antes de rodar migration em produção
- [ ] Backup do banco realizado e documentado
- [ ] Script de SQL gerado (`dotnet ef migrations script`) e aprovado por Mariana
- [ ] Testada em ambiente local com dados reais simulados
- [ ] Rollback plan definido caso algo dê errado
