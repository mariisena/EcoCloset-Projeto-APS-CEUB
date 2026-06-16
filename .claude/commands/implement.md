# /implement — Implementar um UC a partir da spec aprovada

## Uso
```
/implement UC07
```

## O que este comando faz
1. Abre `spec/[dominio]/UC-XX.md` e verifica se status = `APROVADO`
   - Se `RASCUNHO`: para e pede aprovação humana antes de continuar
2. Lê `.claude/rules/code-standards.md`
3. Identifica e lista em voz alta:
   - Entidades canônicas envolvidas
   - RNs afetadas (RN-01 a RN-06)
   - Arquivos que serão criados ou modificados
4. Aguarda confirmação de Mariana
5. Implementa na ordem:
   - Repository → Controller (API Route) → Componente (se necessário)
6. Cria arquivo de teste ao lado de cada arquivo implementado

## Regras
- Nunca implementar sem spec aprovada
- Nunca criar arquivo não listado na confirmação do passo 4
- Sempre usar nomes canônicos do Glossário
- Mensagens de erro: usar exatamente os textos de `spec/005-error-messages.md`
