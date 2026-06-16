# [UC-XX] — Nome do Caso de Uso

## Metadados
- **UC:** UC-XX
- **HU Relacionada:** HU-XX
- **Ator Principal:** [Cliente | Administradora | Sistema]
- **Domínio:** [auth | catalogo | carrinho | checkout | admin]
- **API Route:** `MÉTODO /api/[rota]`
- **Status:** [RASCUNHO | REVISADO | APROVADO]
- **Aprovado por:** [Mariana]

---

## 1. Objetivo
> Uma frase descrevendo o que esta feature entrega ao usuário final.

## 2. Pré-condições
> Liste as condições que devem ser verdadeiras antes da execução.

## 3. Pós-condições
> Liste o estado do sistema após execução bem-sucedida.

## 4. Contrato da API

### Endpoint Principal
```
MÉTODO /api/rota
Authorization: Bearer {token}  (se rota privada)
```

**Request Body:**
```json
{
  "campo": "tipo"
}
```

**Response (200 OK):**
```json
{
  "campo": "tipo"
}
```

**Responses de Erro:**
| Status | Quando | Mensagem |
|--------|--------|----------|
| 400 | Dados inválidos | MSG-XX |
| 401 | Não autenticado | MSG-XX |
| 403 | Sem permissão | MSG-XX |
| 404 | Recurso não encontrado | MSG-XX |

## 5. Regras de Negócio Aplicáveis
> Liste as RNs (RN-01 a RN-06) que este UC deve respeitar.

- [ ] RN-01: estoque máximo = 1 por produto
- [ ] RN-02: Pix expirado cancela e devolve ao estoque
- [ ] RN-03: soft delete em produto com histórico
- [ ] RN-04: rastreamento obrigatório ao marcar ENVIADO
- [ ] RN-05: endereço registrado no Pedido
- [ ] RN-06: senha sempre bcrypt

## 6. Fluxo Principal (resumo técnico)
> Espelha o diagrama de sequência BCE.

1. `[Boundary]` recebe request do ator
2. `[Controller/API Route]` valida entrada com Zod — retorna `[FE-XX]` se inválido
3. `[Controller]` chama `[Repository].método()`
4. `[Repository]` via Prisma persiste/consulta e retorna entidade
5. `[Controller]` retorna resposta formatada

## 7. Fluxos de Exceção
| Código | Condição | HTTP | Mensagem |
|--------|----------|------|----------|
| FE-01 | [condição] | 4XX | MSG-XX |

## 8. Entidades Envolvidas
> Nomes canônicos do Glossário (constitution.md seção 5)

| Entidade | Operação |
|----------|----------|
| `Entidade1` | leitura / escrita |
| `Entidade2` | leitura |

## 9. Critérios de Aceitação (base para testes)
> Copiar dos critérios Dado/Quando/Então da HU correspondente.

```
Dado que [contexto]
Quando [ação]
Então [resultado esperado]
```

## 10. Arquivos a criar/modificar
> Lista exata — Claude implementa apenas o que está aqui.

- [ ] `src/repositories/NomeRepository.ts` — criar
- [ ] `src/app/api/rota/route.ts` — criar
- [ ] `src/app/pagina/page.tsx` — criar (se necessário)
- [ ] `src/repositories/NomeRepository.test.ts` — criar
- [ ] `src/app/api/rota/route.test.ts` — criar

## 11. Notas para o Agente de IA
> Pegadinhas do domínio, decisões de design, o que não fazer.

⚠️ [Exemplo: "Lembre-se: estoque máximo = 1 por produto (RN-01). ItemPedido tem multiplicidade 0..1 para Produto."]
