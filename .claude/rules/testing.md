# testing.md — Testes EcoCloset

## O que é obrigatório ter teste
| O que | Tipo | Prioridade |
|-------|------|------------|
| Todas as API Routes | Integração | 🔴 Obrigatório |
| Strategies de pagamento (Pix e Cartão) | Unitário | 🔴 Obrigatório |
| Validações das RN-01 a RN-06 | Unitário | 🔴 Obrigatório |
| Webhook de pagamento MercadoPago | Integração | 🔴 Obrigatório |
| Componentes críticos (checkout, carrinho) | Componente | 🟡 Recomendado |
| Fluxo completo cadastro → checkout → confirmação | E2E | 🟡 Recomendado |

## Ferramentas
- **Unitário e Integração:** Jest + Supertest
- **Componentes:** React Testing Library
- **E2E (futuro):** Playwright

## Convenções
- Arquivo de teste ao lado do testado: `PedidoController.test.ts`
- Nomenclatura espelha UC e HU:
```typescript
describe('UC07 - Realizar Checkout e Pagamento', () => {
  it('HU07: deve gerar QR Code Pix quando forma de pagamento for PIX', async () => {
    // Dado / Quando / Então
  });

  it('HU07: deve manter pedido aberto quando cartão for recusado', async () => {
    // Dado / Quando / Então
  });
});
```
- Critérios de aceitação das HUs são os casos de teste — Dado/Quando/Então vira `it()`
- Cobertura mínima de **70% nas API Routes** antes de qualquer deploy em produção
- Mocks para: MercadoPago SDK, Melhor Envio API, AWS S3

