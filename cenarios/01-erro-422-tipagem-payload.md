# Cenário 01: Erro `422 Unprocessable Entity` por Divergência de Contrato JSON

### 📋 Contexto do Incidente
* **Sintoma:** O sistema externo dispara um evento para criar um atendimento na plataforma, mas o registro não é criado. O log de integração retorna status `422`.
* **Endpoint:** `POST https://api.plataforma-exemplo.com/v1/tickets`

### 🔎 Evidências Coletadas

**Request Headers:**
```http
Content-Type: application/json
Authorization: Bearer <TOKEN_VALIDO>
