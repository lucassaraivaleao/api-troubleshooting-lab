---

#### Arquivo 2: `cenarios/02-erro-401-autenticacao-token.md`
```markdown
# Cenário 02: Erro `401 Unauthorized` Intermitente em Integração OAuth 2.0

### 📋 Contexto do Incidente
* **Sintoma:** A sincronização de status entre a plataforma e o ERP do cliente funciona normalmente após reautenticação manual, mas passa a falhar horas depois com erro `401`.
* **Endpoint:** `GET https://api.plataforma-exemplo.com/v1/orders?status=pending`

### 🔎 Evidências Coletadas

**Response Headers:**
```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token", error_description="The access token expired"
Content-Type: application/json
