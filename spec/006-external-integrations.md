# 006 — External Integrations

> Contratos com as duas APIs externas do EcoCloset.
> Ambas são encapsuladas pelo `GatewayIntegracao` (padrão Facade).
> Nunca chamar estas APIs diretamente em Controllers ou Components.

---

## Arquitetura de Integração

```
API Route (Controller)
    ↓
GatewayIntegracao (Facade)
    ├── FreteGateway      → Melhor Envio API
    └── PagamentoGateway  → MercadoPago SDK
            ├── PixStrategy
            └── CartaoStrategy
```

---

## 1. Melhor Envio — Frete

**Documentação oficial:** https://melhorenvio.com.br/api/

### Variável de ambiente
```env
MELHOR_ENVIO_TOKEN=Bearer {token}
```

### Endpoint utilizado
```
POST https://melhorenvio.com.br/api/v2/me/shipment/calculate
Authorization: Bearer {token}
Content-Type: application/json
```

### Request (enviado pelo FreteGateway)
```json
{
  "from": { "postal_code": "70000000" },   // CEP fixo do brechó — variável de ambiente
  "to": { "postal_code": "{cepDestino}" },
  "package": {
    "height": 10,
    "width": 20,
    "length": 30,
    "weight": 0.5
  },
  "services": "1,2"   // 1=PAC, 2=SEDEX
}
```

### Response esperada
```json
[
  {
    "name": "PAC",
    "price": "18.50",
    "delivery_time": 8
  },
  {
    "name": "SEDEX",
    "price": "35.90",
    "delivery_time": 3
  }
]
```

### Tratamento de falha (FE02 — UC06)
```typescript
// FreteGateway.ts
try {
  const response = await fetch(MELHOR_ENVIO_URL, { signal: AbortSignal.timeout(10000) });
  if (!response.ok) throw new Error('Frete indisponível');
  return await response.json();
} catch {
  throw new FreteIndisponivelError(MESSAGES.MSG16);
}
```

---

## 2. MercadoPago — Pagamento

**Documentação oficial:** https://www.mercadopago.com.br/developers

### Variáveis de ambiente
```env
MERCADOPAGO_ACCESS_TOKEN=APP_USR-...
MERCADOPAGO_WEBHOOK_SECRET=...   # para validar assinatura do webhook
```

### Inicialização (uma vez, em `src/lib/mercadopago.ts`)
```typescript
import { MercadoPagoConfig } from 'mercadopago';

export const mp = new MercadoPagoConfig({
  accessToken: process.env.MERCADOPAGO_ACCESS_TOKEN!,
});
```

---

### 2.1 PixStrategy — Gerar QR Code

```typescript
// src/strategies/PixStrategy.ts
import { Payment } from 'mercadopago';
import { mp } from '@/lib/mercadopago';

export class PixStrategy {
  async processar(pedidoId: number, valor: number) {
    const payment = new Payment(mp);
    const result = await payment.create({
      body: {
        transaction_amount: valor,
        payment_method_id: 'pix',
        description: `Pedido EcoCloset #${pedidoId}`,
        payer: { email: 'cliente@email.com' },  // email do cliente autenticado
      },
    });

    return {
      qrCode: result.point_of_interaction?.transaction_data?.qr_code_base64,
      copiaColaPix: result.point_of_interaction?.transaction_data?.qr_code,
      mercadoPagoId: result.id,
    };
  }
}
```

### 2.2 CartaoStrategy — Autorizar Cartão

```typescript
// src/strategies/CartaoStrategy.ts
export class CartaoStrategy {
  async processar(pedidoId: number, valor: number, token: string) {
    const payment = new Payment(mp);
    const result = await payment.create({
      body: {
        transaction_amount: valor,
        token,                       // token gerado pelo SDK do MP no frontend
        payment_method_id: 'visa',   // detectado automaticamente pelo token
        installments: 1,
        description: `Pedido EcoCloset #${pedidoId}`,
        payer: { email: 'cliente@email.com' },
      },
    });

    if (result.status === 'rejected') {
      throw new CartaoRecusadoError(MESSAGES.MSG18);
    }

    return { mercadoPagoId: result.id, status: result.status };
  }
}
```

---

### 2.3 Webhook — Confirmação de Pagamento

**Rota:** `POST /api/checkout/webhook`

#### Validação de assinatura (obrigatório — nunca pular)
```typescript
import crypto from 'crypto';

function validarAssinaturaMercadoPago(
  req: Request,
  xSignature: string,
  xRequestId: string
): boolean {
  const manifest = `id:${xRequestId};request-id:${xRequestId};`;
  const hash = crypto
    .createHmac('sha256', process.env.MERCADOPAGO_WEBHOOK_SECRET!)
    .update(manifest)
    .digest('hex');
  return hash === xSignature;
}
```

#### Fluxo do webhook
```typescript
// /api/checkout/webhook/route.ts
export async function POST(req: Request) {
  const xSignature = req.headers.get('x-signature') ?? '';
  const xRequestId = req.headers.get('x-request-id') ?? '';

  // 1. SEMPRE validar assinatura antes de qualquer processamento
  if (!validarAssinaturaMercadoPago(req, xSignature, xRequestId)) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }

  const body = await req.json();
  const paymentId = body.data?.id;

  // 2. Buscar status atualizado na API do MercadoPago
  const payment = new Payment(mp);
  const mpPayment = await payment.get({ id: paymentId });

  // 3. Processar conforme status
  if (mpPayment.status === 'approved') {
    // APROVADO → atualiza Pagamento, Pedido e marca Produto indisponível
    await PagamentoRepository.aprovar(paymentId);
    await ProdutoRepository.marcarIndisponivel(produtoId);
  }

  if (mpPayment.status === 'cancelled' || mpPayment.date_of_expiration) {
    // EXPIRADO → cancela Pedido e devolve Produto ao estoque (RN-02)
    await PedidoRepository.cancelar(pedidoId);
    await ProdutoRepository.marcarDisponivel(produtoId);
  }

  return Response.json({ received: true }, { status: 200 });
}
```

---

## 3. AWS S3 — Armazenamento de Imagens

### Variáveis de ambiente
```env
AWS_BUCKET_NAME=ecocloset-imagens
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=sa-east-1
```

### Fluxo de upload (UC08 — Cadastrar Produto)
```
1. Administradora envia foto via formulário
2. API Route `/api/admin/produtos` recebe o arquivo
3. Valida formato (JPG/PNG) e tamanho (≤ 5MB) — FE02
4. Faz upload para S3 via AWS SDK
5. Salva a URL pública no banco (FotoProduto.url)
6. NUNCA expõe credenciais AWS no frontend
```

### Proxy de imagens (padrão Proxy)
```typescript
// src/proxy/ImagemProxy.ts
// Miniatura (no catálogo): ?w=300&h=300&fit=cover
// Alta resolução (na página de produto): URL original do S3
// Implementar com next/image para otimização automática
```
