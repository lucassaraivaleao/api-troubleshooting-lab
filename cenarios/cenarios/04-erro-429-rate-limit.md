---

#### Arquivo 4: `cenarios/04-erro-429-rate-limit.md`
```markdown
# Cenário 04: Erro `429 Too Many Requests` em Carga de Dados

### 📋 Contexto do Incidente
* **Sintoma:** Durante a importação diária de 500 contatos via API, cerca de 40% dos registros não são cadastrados.
* **Endpoint:** `POST https://api.plataforma-exemplo.com/v1/contacts`

### 🔎 Evidências Coletadas

**Response Headers:**
```http
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 0
Retry-After: 45
Content-Type: application/json
