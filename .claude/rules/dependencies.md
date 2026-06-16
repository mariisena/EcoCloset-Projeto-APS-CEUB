# dependencies.md — Pacotes e Dependências EcoCloset

## Como instalar
```bash
# Adicionar pacote via .NET CLI
dotnet add package <NomeDoPacote>

# Sempre validar a versão compatível com .NET 10
```

## Pacotes aprovados no MVP (.NET 10)
| Pacote / Tecnologia | Finalidade |
|--------|-----------|
| `Microsoft.AspNetCore.Components.Web` | Blazor Web App |
| `MudBlazor` | Estilização e Componentes UI Material Design |
| `Microsoft.EntityFrameworkCore` | ORM Core |
| `Microsoft.EntityFrameworkCore.Design` | Ferramentas de Migrations |
| `Pomelo.EntityFrameworkCore.MySql` | Provider MySQL para EF Core |
| `Microsoft.AspNetCore.Identity.EntityFrameworkCore` | Autenticação e Autorização |
| `MercadoPago.SDK.DotNet` | Integração de pagamentos |
| `FluentValidation` | Validação de modelos (substituto do Zod) |
| `xunit` + `Moq` | Testes Unitários |
| `Microsoft.AspNetCore.Mvc.Testing` | Testes de Integração de API/Web |

## Regras
- Nenhum pacote novo sem justificativa documentada no PR
- **A IA sugere com justificativa — Mariana aprova e instala via NuGet**
- Preferir pacotes oficiais da Microsoft (`Microsoft.*`) quando resolverem o problema.
- Auditar vulnerabilidades via NuGet no Visual Studio / Rider / CLI.
- Nunca instalar pacote que substitua funcionalidade já coberta pelo .NET (ex: não usar Newtonsoft.Json se System.Text.Json resolve).

## Quem autoriza
- **Mariana** — decisão final sobre qualquer dependência nova
- **Antigravity / Claude** — pode sugerir com justificativa técnica, nunca instalar autonomamente
