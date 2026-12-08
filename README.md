# Bot de atendimento para pousadas (n8n + Evolution API)

Atendente de WhatsApp para pousadas de Fortim/Aracati. Ele responde em PT, EN, FR e ES, consulta a disponibilidade dos quartos, envia o link de reserva e passa a conversa para um humano quando não sabe responder.

> **Status:** ambiente de teste. No teste, o WhatsApp é conectado por QR code (canal não oficial, com risco de banimento), **sempre com um chip de teste**. Em produção, a instância passa a usar a WhatsApp Cloud API oficial, e o workflow continua o mesmo.

## Arquitetura

```
Hóspede (WhatsApp)
   → Evolution API  (recebe a mensagem e dispara o webhook)
   → n8n            (Webhook → IA → consulta disponibilidade → resposta)
   → Evolution API  (envia a resposta)
   → Hóspede
```

## Estrutura

| Pasta/arquivo | O que é |
| --- | --- |
| `docker-compose.yml` | Sobe n8n, Evolution API, painel, Postgres e Redis |
| `.env.example` | Modelo de variáveis (copiar para `.env`) |
| `workflows/` | Workflows do n8n exportados em JSON |
| `dados/` | Planilha de exemplo de disponibilidade |

## Como rodar

1. Instale o [Docker Desktop](https://www.docker.com/products/docker-desktop/) e o Git.
2. Copie `.env.example` para `.env` e troque as senhas e chaves.
3. Suba o ambiente: `docker compose up -d`
4. Acesse:
   - n8n: http://localhost:5678
   - Evolution API: http://localhost:8080
   - Painel da Evolution: http://localhost:3000 (Server URL `http://localhost:8080` + a sua `EVOLUTION_API_KEY`)

## Roteiro

- [x] Etapa 1: repositório e ambiente local
- [ ] Etapa 2: conectar o WhatsApp de teste e receber mensagens no n8n
- [ ] Etapa 3: planilha de disponibilidade + agente de IA
- [ ] Etapa 4: idiomas, transferência para humano e testes
- [ ] Etapa 5: deploy em VPS + Cloud API oficial
