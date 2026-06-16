# ADR-001 — Stack Tecnológica EcoCloset

## Status
ACEITO — 2026-06-15

## Contexto
Necessidade de definir a stack tecnológica antes de iniciar a codificação do MVP.
Time: Mariana (desenvolvedora) + CLaude & Antigravity (agentes de IA pares de programação).

## Decisão
.NET 10 + Blazor Web App + MudBlazor + Entity Framework Core 10 + MySQL

## Justificativa
- Mariana já possui base em C#, .NET, Blazor e MudBlazor vindos da faculdade — aproveitamento prático do aprendizado.
- Blazor Web App (no .NET 10) unifica frontend (SSR/WebAssembly) e backend em C#, garantindo velocidade e SEO para e-commerce.
- Padrões de Projeto (Repository, Strategy, etc.) mapeiam nativamente para a orientação a objetos robusta do C#.
- MudBlazor acelera absurdamente a construção da interface do usuário com componentes Material Design prontos.
- Entity Framework Core 10 agiliza a comunicação e as migrações com o banco de dados.
- MySQL já instalado localmente — reduz fricção no início do desenvolvimento.

## Stack por Camada
| Camada | Tecnologia | Versão |
|--------|-----------|--------|
| Frontend | Blazor Web App + MudBlazor | .NET 10 |
| Backend | .NET Minimal APIs / Blazor Services | .NET 10 |
| ORM | Entity Framework Core | 10.x |
| Banco (dev) | MySQL local | 8.x |
| Banco (prod) | Railway MySQL ou Azure SQL | latest |
| Auth | ASP.NET Core Identity | .NET 10 |
| Storage | AWS S3 ou Azure Blob Storage | latest SDK |
| Pagamento | MercadoPago SDK (.NET) | latest |
| Frete | Melhor Envio API | v2 |
| Deploy | Railway ou Azure App Service | latest |
| CI/CD | GitHub Actions | latest |

## Consequências
- SEO resolvido nativamente via SSR/Auto rendering do Blazor nas páginas de produto.
- Stack unificada em C# — menos contexto mental para trocar entre camadas.
- Modelagem extremamente orientada a objetos (interfaces, controllers, services).
- O deploy e hospedagem para .NET pode exigir recursos ligeiramente maiores que Node.js serverless, sugerindo plataformas como Railway ou Azure.

## Alternativas Descartadas
| Alternativa | Motivo da rejeição |
|-------------|-------------------|
| Next.js + Node.js | Inicialmente cogitada, mas substituída para aproveitar o conhecimento formal e prático da desenvolvedora em C#/.NET. |
| React + Express separados | Blazor já entrega as duas camadas na mesma linguagem com menos configuração. |
| PostgreSQL | MySQL já instalado localmente — sem ganho técnico que justifique a troca no MVP. |
