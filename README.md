# Quack Empório – site

- `/links/` – página de links (bio do Instagram): `links/index.html`
- `/` – por enquanto redireciona para `/links/`. Quando o site de pedidos existir, substitua o `index.html` da raiz.

## Antes de divulgar
- Trocar `55DDDNUMERO` em `links/index.html` pelo WhatsApp (`55` + DDD + número).
- Conferir o link completo do pedido no Anota AI.

## Hospedagem
Netlify ou Cloudflare Pages, sem build, publicando a raiz do repositório.

- Fontes do cliente em `links/fonts/` (Awakenning e Montserrat Bold).
- Deploy automático pela Cloudflare (Workers) a cada push na main.
