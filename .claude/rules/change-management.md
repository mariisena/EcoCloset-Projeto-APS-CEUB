# change-management.md — Gestão de Mudanças EcoCloset

## Como propor alterações na constitution ou nas rules
1. Abrir uma **Issue no GitHub** descrevendo a mudança e a justificativa
2. Se envolver mudança de stack ou padrão arquitetural: criar ADR em `docs/adr/`
3. Claude pode sugerir rascunho — Mariana revisa, aprova e commita
4. Commit com mensagem padronizada:
   ```
   docs: atualiza constitution.md — [resumo da mudança]
   docs: adiciona rule de [assunto]
   ```

## Quem tem autoridade para mudar
| Tipo de mudança | Autoridade |
|----------------|-----------|
| Correção de typo ou clareza | Mariana — direto |
| Novo pacote aprovado | Mariana — após análise |
| Nova rule em `.claude/rules/` | Mariana — após análise |
| Mudança de padrão arquitetural | Mariana — obrigatório ADR antes |
| Mudança de stack tecnológica | Mariana — obrigatório ADR + revisão dos diagramas |
| Qualquer alteração | Claude — apenas sugere, nunca decide |

## Template de ADR
```markdown
# ADR-00X — [Título da Decisão]

## Status
[PROPOSTO | ACEITO | SUBSTITUÍDO por ADR-00Y]

## Contexto
Por que esta decisão precisou ser tomada?

## Decisão
O que foi decidido?

## Consequências
Quais são os trade-offs desta decisão?

## Alternativas consideradas
O que foi descartado e por quê?
```
