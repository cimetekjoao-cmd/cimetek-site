# cimetek.pt — código do site

Site estático de pedido de orçamento da CIMETEK, publicado na Netlify (projeto `cimetek`).

| Ficheiro | O que é |
|---|---|
| `index.html` | Página única: catálogo, pedido, orçamento, condições, privacidade, "Quem sou" e Área do João |
| `catalogo.js` | Catálogo: `FAM` (famílias) e `C` (artigos: `[id, família, categoria, subcategoria, nome, marca, código extra, tem_imagem]`) |
| `img/<ID>.webp` | Imagem de cada artigo (360×360). O nome é o ID do artigo (A/B/L = Allto, O = Onbit, W = WDMI, X/Y/Z = Amazon) |
| `robots.txt`, `sitemap.xml`, `site.webmanifest`, ícones, `partilha.jpg` | SEO, ícones e imagem de partilha |

## Regras
- **Nada é publicado sem aprovação do João.**
- Este repositório só guarda código e recursos públicos. **Sem** dados de clientes, faturas, folhas de cálculo, ZIPs ou credenciais (ver `.gitignore`).
- Ao mudar o `catalogo.js`, atualizar o parâmetro de versão em `index.html` (`catalogo.js?v=AAAAMMDD`).

## Falta
- `_headers` (4 regras de cabeçalhos da Netlify): só existe no ZIP original `cimetek-site-completo.zip`. **Tem de ser acrescentado antes de ligar este repositório à Netlify**, senão essas regras perdem-se.
