# Florisa: site

Site estático, publicado na Cloudflare (Workers) a partir deste repositório.

- `public/`: tudo o que vai para o ar (página, fotos, 404, robots, sitemap, imagem de compartilhamento)
- `public/_headers`: segurança e cache
- `wrangler.jsonc`: configuração da Cloudflare

Na Cloudflare: Build command vazio, Deploy command `npx wrangler deploy`, nome do projeto `florisacloud` (igual ao `name` do `wrangler.jsonc`), ramo `main`.

Preços: conferidos no Agora Menu em 23/12/2026. Se mudar lá, mude na lista `PRODUTOS` do `public/index.html`.
