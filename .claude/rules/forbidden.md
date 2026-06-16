# forbidden.md — Proibições Explícitas EcoCloset

## O que a IA nunca pode fazer
```
❌ Instalar pacotes autonomamente sem aprovação humana
❌ Fazer merge ou commit direto na branch main
❌ Alterar arquivos de migration já aplicados em produção
❌ Criar endpoints não especificados nos arquivos spec/
❌ Inventar regras de negócio não documentadas — perguntar ao humano
❌ Usar localStorage para armazenar JWT ou dados sensíveis
❌ Fazer chamada direta a API de frete ou pagamento fora do Gateway
❌ Hardcodar qualquer valor que deveria estar em .env
❌ Gerar código que viole RN-01 a RN-06
❌ Remover ou alterar MSG01-MSG26 sem aprovação
❌ Criar abstração não prevista nos diagramas UML sem confirmar com humano
```

## O que está fora do escopo do MVP
```
🚫 Sistema de Pontos Verdes (Onda 2+)
🚫 Funcionalidade Doe & Ganhe (Onda 2+)
🚫 Rastreabilidade sustentável da peça (Onda 4)
🚫 Chat de atendimento em tempo real (Onda 5)
🚫 Login social — Google, Facebook (Onda 2+)
🚫 Boleto bancário como forma de pagamento (Onda 1 — previsão futura)
🚫 App mobile nativo ou PWA avançado (Onda 5)
🚫 Moderação automática de conteúdo
🚫 Autenticação de produtos de luxo
🚫 Suporte a múltiplas moedas ou pagamentos internacionais
🚫 Relatórios avançados com gráficos e exportação
🚫 Leaderboard público de usuários sustentáveis
```

## Funcionalidades proibidas permanentemente
```
⛔ Marketplace aberto — qualquer usuário vendendo para outro sem Administradora
⛔ Sistema de leilão
⛔ Gerenciamento de logística própria de entrega
⛔ Publicação automática em redes sociais
⛔ Moderação automática de conteúdo impróprio
⛔ Suporte a múltiplas moedas
```

## Se tiver dúvida se pode fazer algo
> Antes de implementar qualquer coisa não especificada nos arquivos `spec/`,
> perguntar a Mariana. Nunca assumir que está implicitamente permitido.
