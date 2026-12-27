# Build e deploy

## Desenvolvimento
```bash
npm install
npm run dev
```

## Build
```bash
npm run build      # gera dist/
npm run preview
```

## GitHub Pages
- Workflow `.github/workflows/deploy.yml` roda em push para `main`: `npm ci`, `npm run build`, upload do artefato e deploy com `actions/deploy-pages`.
- `astro.config.mjs`: `site = https://korvetlia-labs.github.io`, `base = /korvetlia-prospect-website`.
- Pages configurado como `build_type=workflow` (feito via API).
- URL pública: https://korvetlia-labs.github.io/korvetlia-prospect-website/

## Validação manual
- `curl -sI` na URL pública retornando HTTP 200.
- Conferir links internos com `grep href` no `dist/` e acessar `/downloads/`.
- Links de download atuais: artefatos da release v1.0.0 compilados pelo workflow Release (Linux AppImage/DEB/RPM/tar.gz, Windows EXE/MSI, macOS arm64 DMG) e checksums `SHA256SUMS.txt`.
