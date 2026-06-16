# /review — Validar PR contra constitution.md

## Uso
```
/review
```

## Checklist executado automaticamente

### Arquitetura
- [ ] Nenhuma Entity chamando Entity diretamente
- [ ] Nenhuma API Route acessando Prisma sem Repository
- [ ] Nenhuma lógica de negócio em componentes React

### Regras de Negócio
- [ ] RN-01: produto com estoque máximo 1 respeitado
- [ ] RN-02: Pix expirado cancela pedido e devolve ao estoque
- [ ] RN-03: soft delete aplicado em produto com histórico de vendas
- [ ] RN-04: código de rastreamento obrigatório ao mudar para ENVIADO
- [ ] RN-05: endereço referenciado no Pedido
- [ ] RN-06: senha sempre bcrypt

### Segurança
- [ ] Nenhuma variável sensível hardcoded
- [ ] JWT em cookie httpOnly
- [ ] Rotas privadas validam sessão
- [ ] Rotas de Administradora validam perfil

### Padrões
- [ ] Mensagens de erro usando exatamente MSG01-MSG26
- [ ] Nomes canônicos do Glossário respeitados
- [ ] Prettier e ESLint sem warnings

### Testes
- [ ] Arquivo de teste criado para cada nova API Route
- [ ] Critérios das HUs cobertos (Dado/Quando/Então)
