# Manutenção e atualização

- Conteúdo de cada página fica em `src/pages/*.astro`; o layout e os tokens em `src/layouts/Base.astro`.
- Ao lançar nova versão do software:
  1. Atualizar `src/pages/downloads.astro` com os links reais dos novos artefatos.
  2. Atualizar `historico.astro`, `requisitos.astro` e `plataformas.astro` conforme o status validado.
  3. Atualizar `src/pages/documentacao.astro` para a nova tag.
  4. Rodar `npm run build`, commit e push.
- O bloco de apoio (`support`) deve permanecer idêntico ao fornecido; a imagem do Pix está em `public/assets/support/pix.png` e `assets/support/pix.png`.
- O repositório do site é independente do repositório do software.
