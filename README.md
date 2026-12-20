# Karaokê

Player de karaokê local para Windows: tela da TV com fila, mudança de tom e controle pelo celular (QR Code), com busca no catálogo `Dados_Ct.Ini` e no YouTube.

- `server.js` — servidor (vídeos por código, catálogo, fila, SSE, YouTube, atualização automática)
- `src/tv.html`, `src/m.html`, `src/base.css` — telas da TV e do celular (`build.sh` monta em `public/`)

## Como publicar uma versão nova
1. Aumente `version` em `package.json` (ex.: 1.1.0 → 1.2.0).
2. Faça push em `main`. O GitHub Actions gera o `Karaoke.exe` e publica a release `v1.2.0`.
3. Os computadores com o karaokê baixam a versão nova sozinhos e instalam quando a fila terminar.
