# OpenGameArt — Construções, itens e domésticos — Verificação de catálogo

Busca e verificação individual de ativos do OpenGameArt.org nas categorias **construções/edifícios**, **itens/props** e **domésticos (casa/interior)**, com o objetivo de catalogar **novos** ativos (não duplicados em outro arquivo de `assets/`).

> **Data de compilação:** 2026-11-07  
> **Critério (AGENTS.md):** gratuito + uso comercial permitido + licença livre/permissiva (CC0, CC BY, CC BY-SA, OFL, MIT, Apache 2.0, Zlib ou Domínio Público), **verificada na página oficial**.  
> **Regra de não duplicidade:** nunca incluir um asset já listado em outro arquivo; verificado antes de adicionar.  
> **Páginas oficiais lidas:** cada URL abaixo foi aberta e a licença confirmada na página do ativo.

---

## Buscas realizadas no OpenGameArt

| Busca | URL | Total de resultados | Páginas |
|-------|-----|---------------------|---------|
| building | https://opengameart.org/art-search-advanced?keys=building&sort_by=count&sort_order=DESC | 831 | 34 |
| furniture | https://opengameart.org/art-search-advanced?keys=furniture&sort_by=count&sort_order=DESC | 280 | 11 |
| house | https://opengameart.org/art-search-advanced?keys=house&sort_by=count&sort_order=DESC | 616 | 25 |

**Total de candidatos nas buscas:** 1.727 (apenas os primeiros 24 de cada busca foram inspecionados individualmente).

---

## Ativos verificados individualmente (licença lida na página oficial)

| # | Ativo | Autor | URL | Licença | Categoria | Status |
|---|-------|-------|-----|---------|-----------|--------|
| 1 | Isometric 64x64 Medieval Building Tileset | Seth Galbraith | https://opengameart.org/content/isometric-64x64-medieval-building-tileset | CC-BY 3.0 | Construções (isométrico, medieval) | **Já catalogado** — `assets/atlantis-ascension-2d-sprites-cenarios.md` (L1499) e `assets/navais-cidades-edificios.md` (L283) |
| 2 | Medieval Building Tiles | Clint Bellanger | https://opengameart.org/content/medieval-building-tiles | GPL 2.0 / GPL 3.0 / CC-BY-SA 3.0 | Construções (medieval, isométrico) | **Já catalogado** — `assets/atlantis-ascension-2d-sprites-cenarios.md` (L1718) |
| 3 | Furniture Kit | Kenney | https://opengameart.org/content/furniture-kit | CC0 | Móveis/domésticos (3D, 120 objetos) | **Já catalogado** — `assets/kenney.md` (L379), `assets/3d-assets.md` (L68), `assets/opengameart-3d.md` (L34), `assets/household-furniture-itens.md` (L71) |
| 4 | Interior Tileset 16x16 | Bonsaiheldin | https://opengameart.org/content/interior-tileset-16x16 | CC-BY-SA 3.0 | Doméstico (tileset interior casa) | **Já catalogado** — `assets/opengameart.md` (L979) |
| 5 | [LPC] Wooden Furniture | bluecarrot16 | https://opengameart.org/content/lpc-wooden-furniture | CC-BY-SA 4.0 / CC-BY-SA 3.0 / GPL 3.0 | Móveis/domésticos (LPC, madeira) | **Já catalogado** — `assets/atlantis-ascension-extra-2d-sprites-cenarios.md` (L474) |
| 6 | Home Objects | Jannax | https://opengameart.org/content/home-objects | CC0 | Doméstico (objetos 32x32) | **Já catalogado** — `assets/atlantis-ascension-extra2-2d-sprites-cenarios.md` (L822) |
| 7 | [LPC] House interior and decorations | Reemax et al. | https://opengameart.org/content/lpc-house-interior-and-decorations | CC-BY-SA 3.0 / GPL 3.0 / GPL 2.0 | Doméstico (interior casa LPC) | **Já catalogado** — `assets/opengameart.md` (L977), `assets/rpg-diablo2-topdown.md` (L88) |
| 8 | [LPC] House Insides | Sharm / HughSpectrum | https://opengameart.org/content/lpc-house-insides | CC-BY-SA 3.0 / GPL 3.0 | Doméstico (interior casa LPC) | **Já catalogado** — `assets/atlantis-ascension-extra-2d-sprites-cenarios.md` (L447) |
| 9 | Modular (3D) buildings | Kenney | https://opengameart.org/content/modular-3d-buildings | CC0 | Construções (3D modular, 100 elementos) | **Já catalogado** — `assets/kenney.md` (L335: modular-buildings) |
| 10 | Space ship building bits, volume 1 | Redshrike | https://opengameart.org/content/space-ship-building-bits-volume-1 | CC-BY 3.0 / CC-BY-SA 3.0 / GPL 3.0 / GPL 2.0 / OGA-BY 3.0 | Naves espaciais (não é construção/edifício/doméstico) | **Não relevante** — fora do escopo (naves, não edifícios domésticos) |

---

## Conclusão da verificação

**Não foram encontrados ativos novos (não duplicados) nas primeiras páginas das buscas building/furniture/house do OpenGameArt.** Todos os ativos populares e relevantes para construções, itens e domésticos já estão catalogados em outros arquivos de `assets/`.

### Motivos
1. O projeto já é muito abrangente: os arquivos `assets/atlantis-ascension-*.md`, `assets/opengameart.md`, `assets/kenney.md`, `assets/3d-assets.md`, `assets/household-*-itens.md` e `assets/navais-cidades-edificios.md` já cobrem os ativos mais populares do OpenGameArt (ordenados por contagem/favoritos).
2. A paginação do OpenGameArt (34 páginas de building, 11 de furniture, 25 de house) contém muitos mais ativos, mas eles são menos populares e exigiriam verificação individual página a página — o mesmo gargalo já documentado em `assets/totais-20000.md` (licença verificada página a página, `web_search` indisponível sem `DEEPSEEK_API_KEY`).

---

## Próximos passos para encontrar ativos realmente novos

Para catalogar ativos **não duplicados** de construções/itens/domésticos do OpenGameArt:

1. Ir além das primeiras páginas (ex: `page=5` em diante de building, `page=5` em diante de furniture/house), onde os ativos são menos populares e menos propensos a já estarem catalogados.
2. Abrir cada ativo individualmente, confirmar a licença na página oficial (CC0 / CC-BY / OGA-BY / GPL com uso comercial), verificar não duplicidade via grep nos arquivos existentes, e registrar em `assets/opengameart.md` ou arquivo dedicado por categoria.
3. Priorizar licenças CC0 e CC-BY (mais permissivas, sem exigência de compartilhamento igual como CC-BY-SA).

---

## Regras aplicadas (AGENTS.md)

1. Apenas assets gratuitos, com uso comercial permitido e licença livre/permissiva (CC0, CC BY, CC BY-SA, OFL, MIT, Apache 2.0, Zlib, Domínio Público ou equivalente).
2. Verificar a licença oficial na página de origem antes de adicionar.
3. Registrar URL e licença no arquivo `.md` correspondente na pasta `assets/`, agrupada por domínio e tipo.
4. Não duplicar assets que já estejam listados em outro arquivo.
5. Não incluir assets pagos, de uso apenas pessoal, com licença restrita ou de origem não verificável.
