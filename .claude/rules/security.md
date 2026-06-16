# security.md — Regras de Segurança EcoCloset

## Autenticação e Autorização
- **ASP.NET Core Identity** gerencia a autenticação e sessão de usuários.
- JWT (em Minimal APIs) ou Cookies Seguros (em Blazor Interactive Server).
- Toda API privada ou componente Blazor protegido deve validar a sessão (ex: atributo `[Authorize]`).
- Rotas de Administradora verificam o perfil usando Roles: `[Authorize(Roles = "Administradora")]`.
- Rate limiting obrigatório nas rotas de login configurado no pipeline do ASP.NET.

## Senhas e Tokens
- Senhas são sempre hasheadas pelo `PasswordHasher` nativo do ASP.NET Core Identity.
- Nunca logar senha, token ou dados de cartão (usar ILogger com cuidado).
- Webhook do MercadoPago valida assinatura HMAC antes de processar qualquer evento de pagamento.
- Dados de cartão nunca transitam pelos nossos Controllers — o SDK do MercadoPago processa o card tokenizado diretamente.

## Variáveis de Ambiente e Secrets
```json
// appsettings.Development.json — valores locais (nunca commitar secrets de prod)
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=3306;Database=ecocloset;Uid=root;Pwd=;"
  },
  "MercadoPago": {
    "AccessToken": "SEU_TOKEN_AQUI",
    "WebhookSecret": "SEU_SECRET_AQUI"
  }
}
```
- Em desenvolvimento: usar a ferramenta `User Secrets` do .NET (`dotnet user-secrets`) para dados realmente sensíveis.
- Em produção (Azure/Railway): configurar como Variáveis de Ambiente no painel (o .NET as mapeia automaticamente para o `IConfiguration`).

## O que nunca pode ser exposto
```
❌ Hash de senha em qualquer resposta HTTP / serialização JSON.
❌ JWT secret ou chaves de API no código fonte (GitHub).
❌ Stack trace completo em resposta de erro em produção (Middleware global de erros deve retornar JSON genérico).
❌ Qual campo está errado no login — retornar apenas "Usuário ou senha inválidos".
```

## Checklist de segurança por PR
- [ ] Nenhuma string de conexão de produção hardcoded ou no appsettings.
- [ ] Endpoints privados usam o atributo `[Authorize]`.
- [ ] Endpoints de admin usam `[Authorize(Roles = "Administradora")]`.
- [ ] Webhook valida a requisição antes de mudar o status do pagamento.
- [ ] Senhas sendo salvas via Identity (não texto plano).
