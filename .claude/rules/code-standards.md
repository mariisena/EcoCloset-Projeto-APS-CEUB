# code-standards.md — Padrões de Código EcoCloset

## Nomenclatura
| Contexto | Padrão | Exemplo |
|----------|--------|---------|
| Classes, Interfaces e Records | PascalCase (Interfaces começam com I) | `CatalogoController.cs`, `IProdutoRepository` |
| Componentes Blazor | PascalCase | `TelaCatalogo.razor` |
| Propriedades e Métodos públicos | PascalCase | `CalcularSubtotal()` |
| Campos privados (Injeção de dependência) | _camelCase | `_produtoRepository` |
| Tabelas e Colunas no BD | snake_case | `itens_pedido`, `preco_unitario` (Mapeados via EF) |
| Constantes / Enums | PascalCase | `StatusPedido.AguardandoPagamento` |
| Entidades de domínio | PascalCase canônico (ver Glossário) | `ItemPedido` |

## Idioma
- **Código, variáveis e funções:** Português (nomes canônicos do Glossário)
- **Comentários:** Português
- **Commits:** Português, formato convencional
  ```
  feat: adiciona checkout via Pix
  fix: corrige validação de CEP no UC06
  refactor: extrai lógica de frete para FreteGateway
  docs: atualiza spec do UC07
  ```
- **Mensagens ao usuário:** Português — usar constantes globais.

## Formatação 
- C# format padrão (via `.editorconfig`).
- Primary constructors do C# 12/13 devem ser usados para injeção de dependência.
- Nenhuma warning do compilador não resolvida em PR.

## Princípios Obrigatórios
- **Orientação a Objetos:** Interfaces injetadas via DI (`builder.Services.AddScoped<IStrategy, Strategy>()`).
- **Single Responsibility:** cada classe/arquivo tem uma única responsabilidade.
- **Open/Closed:** Strategies de pagamento são extensíveis sem modificar código existente.
- **Fail Fast:** Validações usando FluentValidation logo na entrada do Controller/Service.
- **Explicit over Implicit:** sem magic strings — usar Enums ou constantes `public const string`.

## Estrutura de Minimal API ou Controller (Padrão)
```csharp
// src/Controllers/NomeController.cs
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace EcoCloset.Controllers;

[ApiController]
[Route("api/[controller]")]
public class NomeController(INomeRepository _repository) : ControllerBase
{
    [HttpPost]
    [Authorize]
    public async Task<IResult> Criar([FromBody] CriarDto dto)
    {
        // 1. Validação (FluentValidation pode ocorrer via ActionFilter ou manual aqui)
        if (!ModelState.IsValid)
            return Results.BadRequest(ModelState);

        // 2. Lógica via Repository (nunca EF Core direto aqui)
        var resultado = await _repository.MetodoAsync(dto);

        // 3. Resposta
        return Results.Ok(resultado);
    }
}
```
