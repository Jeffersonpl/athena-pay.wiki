<html><head></head><body><h1>📡 API Documentation</h1>
<p>Documentação completa da API do Athena Pay.</p>
<hr>
<h2>Base URL</h2>

Ambiente | URL
-- | --
Desenvolvimento | http://localhost:8080/api
Homologação | https://hml.athenapay.com.br/api
Produção | https://api.athenapay.com.br/api


<h3>Payload de Exemplo</h3>
<pre><code class="language-json">{
  "event": "pix.received",
  "timestamp": "2025-01-15T10:30:00Z",
  "data": {
    "id": "pix_abc123",
    "amount": 100.00,
    "payer": {
      "name": "João Silva",
      "document": "***456***"
    }
  },
  "signature": "sha256=abc123..."
}
</code></pre>
<h3>Verificar Assinatura</h3>
<pre><code class="language-python">import hmac
import hashlib

def verify_webhook(payload, signature, secret):
    expected = hmac.new(
        secret.encode(),
        payload.encode(),
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(f"sha256={expected}", signature)
</code></pre>
<hr>
<h2>Swagger / OpenAPI</h2>
<p>Documentação interativa disponível em:</p>
<ul>
<li><strong>Dev:</strong> http://localhost:8080/docs</li>
<li><strong>Prod:</strong> https://api.athenapay.com.br/docs</li>
</ul>
<hr>
<h2>SDKs (em breve)</h2>
<ul>
<li>[ ] Python</li>
<li>[ ] JavaScript/Node.js</li>
<li>[ ] PHP</li>
<li>[ ] Java</li>
</ul>
<hr>
<p><em>Dúvidas sobre a API?</em> Abra uma <a href="https://github.com/Jeffersonpl/athena-pay/discussions">Discussion</a></p></body></html># 📡 API Documentation

Documentação completa da API do Athena Pay.

---

## Base URL

| Ambiente | URL |
|----------|-----|
| Desenvolvimento | `http://localhost:8080/api` |
| Homologação | `https://hml.athenapay.com.br/api` |
| Produção | `https://api.athenapay.com.br/api` |

---

## Autenticação

Todas as requisições (exceto login) precisam do header:

```http
Authorization: Bearer <access_token>
```

### Obter Token

```http
POST /auth/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=user@email.com&password=senha123
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "refresh_token": "eyJhbGciOiJSUzI1NiIs...",
  "expires_in": 1800,
  "token_type": "Bearer"
}
```

### Refresh Token

```http
POST /auth/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=eyJhbGciOiJSUzI1NiIs...
```

---

## Rate Limiting

| Endpoint | Limite |
|----------|--------|
| `/auth/*` | 10 req/min |
| `/pix/*` | 100 req/min |
| `/accounts/*` | 200 req/min |
| Outros | 500 req/min |

Headers de resposta:
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1705320000
```

---

## Endpoints

### 🏦 Accounts (Contas)

#### Listar Contas
```http
GET /accounts
```

**Response:**
```json
{
  "data": [
    {
      "id": "acc_123",
      "type": "checking",
      "balance": 1500.00,
      "currency": "BRL",
      "status": "active"
    }
  ]
}
```

#### Obter Saldo
```http
GET /accounts/{account_id}/balance
```

**Response:**
```json
{
  "available": 1500.00,
  "pending": 50.00,
  "blocked": 0.00,
  "currency": "BRL"
}
```

#### Extrato
```http
GET /accounts/{account_id}/statement?start_date=2025-01-01&end_date=2025-01-31
```

**Response:**
```json
{
  "data": [
    {
      "id": "txn_456",
      "type": "pix_in",
      "amount": 100.00,
      "description": "PIX recebido",
      "date": "2025-01-15T10:30:00Z",
      "balance_after": 1600.00
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 45
  }
}
```

#### Transferência Interna
```http
POST /accounts/{account_id}/transfer
Content-Type: application/json

{
  "to_account_id": "acc_789",
  "amount": 50.00,
  "description": "Pagamento"
}
```

---

### 💸 PIX

#### Listar Chaves
```http
GET /pix/keys
```

**Response:**
```json
{
  "data": [
    {
      "key": "email@exemplo.com",
      "type": "email",
      "created_at": "2025-01-01T00:00:00Z"
    }
  ]
}
```

#### Cadastrar Chave
```http
POST /pix/keys
Content-Type: application/json

{
  "key": "11999999999",
  "type": "phone"  // cpf, cnpj, email, phone, evp
}
```

#### Transferência PIX
```http
POST /pix/transfer
Content-Type: application/json

{
  "pix_key": "email@destino.com",
  "amount": 150.00,
  "description": "Pagamento"
}
```

**Response:**
```json
{
  "id": "pix_abc123",
  "status": "completed",
  "amount": 150.00,
  "fee": 0.00,
  "e2e_id": "E12345678202501151030abc123",
  "created_at": "2025-01-15T10:30:00Z"
}
```

#### Gerar QR Code
```http
POST /pix/qrcode
Content-Type: application/json

{
  "amount": 100.00,
  "description": "Pedido #123"
}
```

**Response:**
```json
{
  "qr_code": "00020126...",
  "qr_code_base64": "data:image/png;base64,iVBORw0...",
  "expiration": "2025-01-15T11:30:00Z"
}
```

#### Decodificar QR/Copia e Cola
```http
POST /pix/decode
Content-Type: application/json

{
  "payload": "00020126..."
}
```

---

### 💳 Cards (Cartões)

#### Listar Cartões
```http
GET /cards
```

**Response:**
```json
{
  "data": [
    {
      "id": "card_123",
      "type": "physical",
      "last_four": "1234",
      "brand": "mastercard",
      "status": "active",
      "credit_limit": 5000.00,
      "available_limit": 3500.00
    }
  ]
}
```

#### Solicitar Cartão
```http
POST /cards
Content-Type: application/json

{
  "type": "physical",
  "delivery_address": {
    "street": "Rua Exemplo",
    "number": "123",
    "city": "São Paulo",
    "state": "SP",
    "zip": "01234-567"
  }
}
```

#### Criar Cartão Virtual
```http
POST /cards/{card_id}/virtual
Content-Type: application/json

{
  "label": "Compras online",
  "limit": 500.00,
  "single_use": false
}
```

#### Bloquear/Desbloquear
```http
PATCH /cards/{card_id}/block
Content-Type: application/json

{
  "blocked": true,
  "reason": "lost"  // lost, stolen, temporary
}
```

#### Fatura
```http
GET /cards/{card_id}/invoice?month=2025-01
```

---

### 📄 Boleto

#### Emitir Boleto
```http
POST /boletos
Content-Type: application/json

{
  "amount": 250.00,
  "due_date": "2025-01-30",
  "payer": {
    "name": "João Silva",
    "document": "12345678900",
    "email": "joao@email.com"
  },
  "description": "Mensalidade Janeiro"
}
```

**Response:**
```json
{
  "id": "bol_123",
  "barcode": "23793.38128...",
  "digitable_line": "23793.38128...",
  "pdf_url": "https://api.athenapay.com.br/boletos/bol_123/pdf",
  "amount": 250.00,
  "due_date": "2025-01-30",
  "status": "pending"
}
```

#### Pagar Boleto
```http
POST /boletos/pay
Content-Type: application/json

{
  "barcode": "23793.38128...",
  "source_account_id": "acc_123"
}
```

---

## Códigos de Erro

| Código | Significado |
|--------|-------------|
| 400 | Bad Request - Dados inválidos |
| 401 | Unauthorized - Token inválido/expirado |
| 403 | Forbidden - Sem permissão |
| 404 | Not Found - Recurso não encontrado |
| 409 | Conflict - Conflito (ex: chave PIX já existe) |
| 422 | Unprocessable - Validação falhou |
| 429 | Too Many Requests - Rate limit |
| 500 | Internal Error - Erro no servidor |

**Formato de Erro:**
```json
{
  "error": {
    "code": "INSUFFICIENT_BALANCE",
    "message": "Saldo insuficiente para esta operação",
    "details": {
      "available": 100.00,
      "required": 150.00
    }
  }
}
```

---

## Webhooks

Configure webhooks para receber notificações em tempo real.

### Eventos Disponíveis

| Evento | Descrição |
|--------|-----------|
| `pix.received` | PIX recebido |
| `pix.sent` | PIX enviado |
| `boleto.paid` | Boleto pago |
| `card.transaction` | Transação no cartão |
| `kyc.approved` | KYC aprovado |
| `kyc.rejected` | KYC rejeitado |

### Payload de Exemplo

```json
{
  "event": "pix.received",
  "timestamp": "2025-01-15T10:30:00Z",
  "data": {
    "id": "pix_abc123",
    "amount": 100.00,
    "payer": {
      "name": "João Silva",
      "document": "***456***"
    }
  },
  "signature": "sha256=abc123..."
}
```

### Verificar Assinatura

```python
import hmac
import hashlib

def verify_webhook(payload, signature, secret):
    expected = hmac.new(
        secret.encode(),
        payload.encode(),
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(f"sha256={expected}", signature)
```

---

## Swagger / OpenAPI

Documentação interativa disponível em:

- **Dev:** http://localhost:8080/docs
- **Prod:** https://api.athenapay.com.br/docs

---

## SDKs (em breve)

- [ ] Python
- [ ] JavaScript/Node.js
- [ ] PHP
- [ ] Java

---

*Dúvidas sobre a API?* Abra uma [[Discussion](https://github.com/Jeffersonpl/athena-pay/discussions)](https://github.com/Jeffersonpl/athena-pay/discussions)