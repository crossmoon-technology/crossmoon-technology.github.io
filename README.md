# Portfólio CrossMoon

Página estática (HTML + CSS + JS, sem build). Publicada pelo GitHub Pages.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `portfolio`).
2. Envie o conteúdo desta pasta para a branch `main`:

   ```
   git init
   git add .
   git commit -m "Portfólio CrossMoon"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/portfolio.git
   git push -u origin main
   ```

3. No repositório: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** / pasta **/ (root)** → Save
4. Em 1–2 minutos o site fica em `https://SEU-USUARIO.github.io/portfolio/`.

## Antes de enviar ao cliente

- Troque `https://wa.me/55SEUNUMERO` (2 ocorrências em `index.html`) pelo WhatsApp da CrossMoon.

## Estrutura

- `index.html` — a página
- `assets/` — logo e prints dos projetos
- `.nojekyll` — faz o GitHub Pages servir os arquivos como estão
