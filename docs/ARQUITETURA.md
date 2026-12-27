# Arquitetura do website — Korvetlia Prospect

Site institucional estático construído com **Astro 4** (sem backend, sem dependências remotas para conteúdo essencial), publicado via GitHub Pages.

## Estrutura

```text
korvetlia-prospect-website/
├── astro.config.mjs        site + base (/korvetlia-prospect-website)
├── public/                 favicon.png, brand/ (logo-full.png, monogram.png), assets/support/pix.png, robots.txt, sitemap.xml
├── assets/support/pix.png  imagem original de apoio (Pix) usada também no README
├── src/layouts/Base.astro  layout único com SEO, header, nav, footer e CSS global
├── src/pages/*.astro       páginas institucionais
├── docs/                   esta documentação
└── .github/workflows/deploy.yml  build + deploy GitHub Pages
```

## Decisões

- **Astro estático**: HTML/CSS/JS mínimo, sem runtime de servidor.
- **CSS embutido no layout** com tokens da identidade (azul elétrico `#0866FF`, ciano `#25D9FF`, azul profundo `#061B49`, azul-marinho `#07132E`).
- **Sem CDN/fontes remotas**; a única imagem externa é o botão oficial do Buy Me a Coffee exigido no bloco de apoio.
- **Links de download** apontam para os artefatos reais da release v1.0.0 no GitHub.
