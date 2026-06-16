# EcoCloset 🌱

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=for-the-badge)
![.NET](https://img.shields.io/badge/.NET-10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=for-the-badge&logo=blazor&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Entity Framework](https://img.shields.io/badge/Entity%20Framework%20Core-10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![MercadoPago](https://img.shields.io/badge/MercadoPago-00B1EA?style=for-the-badge&logo=mercadopago&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS%20S3-FF9900?style=for-the-badge&logo=amazons3&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/licença-acadêmica-green?style=for-the-badge)
![CEUB](https://img.shields.io/badge/CEUB-APS%202026-003087?style=for-the-badge)

> 🌍 Plataforma web de e-commerce especializada em brechós online, projetada para promover a economia circular e o consumo sustentável no setor têxtil.

## Visão Geral

- **Tipo:** Aplicação web responsiva (Blazor Web App .NET 10)
- **Modelo de negócio:** B2C — A Administradora gerencia o catálogo, e os Clientes compram as peças.
- **Atores principais:** Cliente, Administradora, Sistema de Frete e Gateway de Pagamento.

## Stack Tecnológica

O projeto adota uma arquitetura limpa (Clean Architecture) com padrão MVC em 3 camadas e princípios rigorosos de separação de responsabilidades.

- **Frontend:** Blazor Web App (.NET 10) + MudBlazor
- **Backend:** C# .NET 10
- **ORM:** Entity Framework Core 10
- **Banco de Dados:** MySQL
- **Autenticação:** ASP.NET Core Identity
- **Armazenamento de Imagens:** AWS S3 ou Azure Blob
- **Integrações Externas:** Mercado Pago SDK (.NET) para pagamentos e Melhor Envio para cálculo de fretes.

## Padrões Arquiteturais e Design Patterns

A aplicação aplica Design Patterns para garantir manutenibilidade e flexibilidade:
- **Repository Pattern:** Utilizado na camada de acesso a dados (Entity Framework).
- **Facade:** Centraliza o checkout e a comunicação com APIs externas.
- **Strategy:** Extensibilidade para o processamento de pagamentos (Pix, Cartão).
- **Proxy:** Utilizado para manipulação de imagens e chamadas externas.

> **Importante:** Para as diretrizes completas de arquitetura, invariantes de domínio, proibições de código e o glossário canônico do projeto, leia o arquivo [constitution.md](./constitution.md).

## Estrutura do Projeto

A estrutura de diretórios e padrões estão documentados detalhadamente na pasta `docs/` e `spec/`.

## Configuração e Execução

*(As instruções passo a passo para configuração de variáveis de ambiente, inicialização do banco de dados e execução via CLI do .NET serão adicionadas durante o desenvolvimento)*
