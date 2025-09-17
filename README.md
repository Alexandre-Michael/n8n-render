# n8n on Render

Repositório simples para rodar o [n8n](https://n8n.io) no Render de forma gratuita.

## Deploy no Render

1. Faça fork deste repositório.
2. Vá no [Render](https://render.com) → **New Web Service**.
3. Conecte ao GitHub e selecione este repositório.
4. Configure as variáveis de ambiente:
   - `N8N_BASIC_AUTH_ACTIVE=true`
   - `N8N_BASIC_AUTH_USER=admin`
   - `N8N_BASIC_AUTH_PASSWORD=senha_forte`
   - `N8N_ENCRYPTION_KEY=uma_chave_aleatoria`
   - `N8N_PORT=3000`
5. Deploy. O n8n estará disponível na URL gerada pelo Render.

## Comando local (opcional)
Para testar localmente:
```bash
npm install
npm start
```