# /spec — Gerar rascunho de spec para um UC

## Uso
```
/spec UC07
```

## O que este comando faz
1. Abre `spec/000-template-spec.md` como base
2. Preenche o template com base no UC informado, usando:
   - Os fluxos da seção 6 do documento de projeto
   - As HUs da seção 7
   - As entidades do Diagrama de Classes (seção 8)
3. Salva em `spec/[dominio]/UC-XX-nome.md` com status `RASCUNHO`
4. Lista explicitamente para Mariana revisar antes de marcar como `APROVADO`

## Regras
- Nunca inventar regras de negócio não documentadas
- Usar exatamente os nomes canônicos do Glossário
- Perguntar ao humano se algum campo do template não puder ser preenchido com certeza
