---

#### Arquivo 3: `cenarios/03-erro-504-timeout-webhook.md`
```markdown
# Cenário 03: Erro `504 Gateway Timeout` e Duplicidade em Webhooks

### 📋 Contexto do Incidente
* **Sintoma:** Usuários finais relatam receber a mesma notificação automática 3 vezes seguidas no fluxo de atendimento.
* **Direção:** Plataforma (Emissor) $\rightarrow$ Servidor do Cliente (Receptor Webhook).

### 🔎 Evidências Coletadas

**Log de Disparo da Plataforma:**
```text
[14:02:10.112] POST [https://webhook.cliente.com.br/eventos](https://webhook.cliente.com.br/eventos) | Event-ID: evt_98231 | Status: 504 Gateway Timeout (10005ms)
[14:02:40.205] RETRY #1 Event-ID: evt_98231 | Status: 504 Gateway Timeout (10002ms)
[14:03:40.410] RETRY #2 Event-ID: evt_98231 | Status: 200 OK (9400ms)
