# Design system e identidade visual

## Paleta (tokens CSS)

| Token | Valor | Uso |
|---|---|---|
| `--electric` | `#0866FF` | Ações primárias, botões |
| `--cyan` | `#25D9FF` | Títulos e destaques |
| `--deep` | `#061B49` | Gradiente do cabeçalho |
| `--navy` | `#07132E` | Fundo principal |
| `--surface` | `#0E1B3D` | Cartões |
| `--graphite` | `#171D2A` | Gradiente do cabeçalho |
| `--neutral` | `#8792A6` | Texto secundário |
| Texto | `#E6ECF5` / `#CFDAEA` | Corpo |

## Ativos oficiais

- Originais preservados no repositório do software em `assets/brand/original/` (logotipo 1536×1024 e monograma 1254×1254, RGBA).
- Cópias para o site em `public/brand/logo-full.png` e `public/brand/monogram.png`; favicon em `public/favicon.png`.
- Nenhum redesenho ou alteração de geometria/cores.

## Componentes CSS

- `.hero`, `.btn`, `.btn.ghost`, `.card`, `.grid`, `.muted`, `.support`, tabelas e `code`.
- Layout responsivo com `clamp()` e grid auto-fit.
- Suporte a leitores de tela: `lang="pt-BR"`, `aria-label` em navegação e seção de apoio, contraste alto.
