# 🧪 API Troubleshooting Lab — Diagnóstico de Integrações & HTTP

Este repositório reúne estudos de caso e simulações baseadas em incidentes reais de **Suporte Técnico Nível 2 (N2)** envolvendo APIs REST, Webhooks, autenticação e comunicação entre sistemas.

O objetivo é demonstrar uma metodologia estruturada de **investigação, isolamento de falhas, análise de payloads (JSON) e resolução** sem exposição de dados sensíveis ou proprietários.

---

### 🔍 Metodologia de Investigação Aplicada

Para cada incidente de integração analisado neste laboratório, sigo um fluxo padronizado de troubleshooting:

1. **Coleta de Evidências:** Identificação do endpoint, método HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), headers enviados, timestamp exato e payload da requisição/resposta.
2. **Análise de Status Code & Headers:** Verificação se a falha ocorreu na camada de transporte/rede, autenticação (`401`/`403`), validação de contrato (`400`/`422`), limite de requisições (`429`) ou erro interno do servidor (`500`/`502`/`504`).
3. **Reprodução Isolada:** Simulação da chamada fora da plataforma (via Postman/Insomnia/cURL) para isolar se o problema está no sistema emissor, no middleware ou na API receptora.
4. **Identificação da Causa-Raiz (RCA) & Solução:** Correção da configuração/payload ou abertura de evidência técnica estruturada para o time de Engenharia (N3).

---

### 📂 Cenários Documentados

| Cenário | Status HTTP | Sintoma Relatado | Causa-Raiz Identificada |
| :--- | :--- | :--- | :--- |
| **[01. Falha na Criação de Lead via Webhook](./cenarios/01-erro-422-tipagem-payload.md)** | `422 Unprocessable Entity` | Integração parou de enviar contatos para o CRM após atualização de formulário. | Divergência de tipagem de dados (`string` enviada no lugar de `integer`) e campo obrigatório ausente. |
| **[02. Expiração Silenciosa de Token OAuth](./cenarios/02-erro-401-autenticacao-token.md)** | `401 Unauthorized` | Sincronização de pedidos funciona pela manhã, mas falha todas as tardes. | Ausência de rotina de *refresh token* e envio de header `Authorization` malformado. |
| **[03. Timeout e Duplicidade em Webhooks](./cenarios/03-erro-504-timeout-webhook.md)** | `504 Gateway Timeout` | Clientes recebendo mensagens duplicadas no fluxo automatizado/chatbot. | Servidor receptor demorando >10s para responder `200 OK`, disparando retentativas automáticas do emissor. |
| **[04. Bloqueio por Rate Limit em Sincronização em Lote](./cenarios/04-erro-429-rate-limit.md)** | `429 Too Many Requests` | Falha intermitente ao importar listas grandes de clientes via API. | Disparo simultâneo acima do limite de 60 req/min sem tratamento do header `Retry-After`. |

---

### 🧰 Coleção Postman / Insomnia

Na pasta [`/collections`](./collections) está disponível um arquivo `.json` no padrão **Postman Collection v2.1** pronto para ser importado, contendo os exemplos de requisições para reprodução dos cenários.
