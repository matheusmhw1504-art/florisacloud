# Florisa: site

Site estático, publicado na Cloudflare (Workers) a partir deste repositório.

- `public/`: tudo o que vai para o ar (página, fotos, 404, robots, sitemap, imagem de compartilhamento)
- `public/img`, `public/fotos`, `public/fontes`: imagens e fontes (OFL) servidas pelo próprio site
- `public/_headers`: segurança e cache
- `wrangler.jsonc`: configuração da Cloudflare

Na Cloudflare: Build command vazio, Deploy command `npx wrangler deploy`, nome do projeto `florisacloud` (igual ao `name` do `wrangler.jsonc`), ramo `main`.

Preços: conferidos no Agora Menu em 23/12/2026. Se mudar lá, mude na lista `PRODUTOS` do `public/index.html`.

Medição (Google Analytics, Meta Pixel): o `Content-Security-Policy` do `_headers` bloqueia scripts de fora. Antes de ligar uma tag, libere os domínios dela ali e revise a política de privacidade e o aviso de cookies.
