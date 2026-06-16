# CLAUDE.md — EcoCloset

## Leia obrigatoriamente antes de qualquer ação
1. `constitution.md` — regras arquiteturais e proibições
2. `spec/[dominio]/UC-XX.md` — spec da feature antes de implementar
3. Use APENAS os nomes canônicos do Glossário (seção 5 da constitution)

## Stack definida (não negociável)
Next.js 14 + MySQL + Prisma + NextAuth + MercadoPago + Vercel

## Fluxo obrigatório
SPEC → CONFIRMAR CONTRATO COM HUMANO → CODIFICAR → TESTAR

## Regras de ouro (memorize)
- Entity nunca chama Entity diretamente
- Controller nunca acessa banco sem Repository
- Pagamento sempre via Strategy (Pix ou Cartão — classes separadas)
- API externa sempre via Gateway — nunca direto no Controller
- Soft delete em produto com histórico de vendas (RN-03)
- Senha sempre bcrypt, nunca texto plano (RN-06)

## Antes de codificar, confirme em voz alta
1. Qual UC estou implementando?
2. Quais entidades canônicas estou tocando?
3. Alguma RN (RN-01 a RN-06) é afetada?

## Quando ler cada rule
| Situação | Arquivo |
|----------|---------|
| Criando qualquer código | `.claude/rules/code-standards.md` |
| Lidando com auth, senha ou token | `.claude/rules/security.md` |
| Criando ou editando migration | `.claude/rules/database.md` |
| Escrevendo testes | `.claude/rules/testing.md` |
| Instalando pacote | `.claude/rules/dependencies.md` |
| Em dúvida se pode fazer algo | `.claude/rules/forbidden.md` |
| Propondo mudança arquitetural | `.claude/rules/change-management.md` |