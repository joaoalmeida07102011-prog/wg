# WG Multimarcas — Loja

Loja em Node.js, Express e PostgreSQL. As páginas e o visual ficam em `public/`.

## Variáveis de ambiente

Defina no painel da hospedagem (Vercel ou outro). Não há valores padrão para senha ou banco.

| Variável | Uso |
| --- | --- |
| `DATABASE_URL` | URL do PostgreSQL (Neon ou equivalente). Sem ela, a loja abre com a vitrine vazia. |
| `JWT_SECRET` | Texto com 24 ou mais caracteres. Necessário para login e painel. |
| `ADMIN_PASSWORD` | Senha do painel administrativo. |
| `WHATSAPP` | Número com DDI, por exemplo `5516999999999`. |
| `PIX_KEY` | Chave Pix exibida após o pedido. |
| `CORS_ORIGIN` | Origem extra permitida, se o frontend estiver em outro domínio. |
| `STORE_LOGIN_NAME` | Nome usado no login da conta da loja. |

O servidor inicia mesmo sem `JWT_SECRET`, `ADMIN_PASSWORD` ou `DATABASE_URL`. Nesse caso as páginas carregam, a vitrine fica vazia e o login/painel respondem como indisponíveis até as variáveis existirem.

Quando `DATABASE_URL` estiver definido, o próprio servidor cria as tabelas se ainda não existirem.

## Local

```bash
npm install
npm start
```

Loja: `/` ou `/loja.html` · Painel: `/admin.html`

## Vercel

O ponto de entrada é `server.js`, que exporta o app Express. Os arquivos estáticos continuam em `public/`.

1. Importe este repositório na Vercel.
2. Framework Preset: Express.
3. Cadastre as variáveis acima em Environment Variables.
4. Publique. Não é necessário comando de build além da instalação das dependências.

Frontend em outro domínio: edite `public/config.js` com a URL pública da API.
