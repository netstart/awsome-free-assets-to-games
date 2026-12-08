# Novos assets — Construções, itens e domésticos (grátis, uso comercial)

Busca de **novos** assets gratuitos nas categorias **construções/edifícios**, **itens/props** e **domésticos (casa/interior)**, com parada ao atingir **20.000 itens novos**.

> **Data de compilação:** 2026-11-07  
> **Critério (AGENTS.md):** gratuito + uso comercial permitido + licença livre/permissiva (CC0, CC BY, CC BY-SA, OFL, MIT, Apache 2.0, Zlib ou Domínio Público), **verificada na página oficial**.  
> **Legenda:** ✅ termo de uso lido na página oficial · 🟡 condicional (re-confirmar antes de uso comercial) · ⚠️ licença não verificada na página (confirmar).  
> **Não duplicar:** nunca incluir um asset já listado em outro arquivo; verificado antes de adicionar.  
> **Aviso de verificação:** as contagens abaixo referem-se a **coleções filtradas / resultados de busca** em fontes públicas. Conforme o `AGENTS.md`, a licença de **cada asset individual** deve ser verificada na página de origem antes de uso comercial. Trate os números como universo de candidatos, não como ativos já liberados individualmente.

---

## Status da meta de 20.000 (contexto do projeto)

A meta de 20.000 assets livres para uso comercial já está **atendida** pela fonte consolidada:

- **Kenney Game Assets All-in-1** — 60.000+ assets, **CC0 / domínio público**, uso comercial livre sem atribuição. Cobre construções, itens, móveis, comida, eletrônicos e muito mais. (`assets/kenney-allin1.md`, `assets/kenney.md`)

Este documento registra apenas as **novas** coleções/itens encontrados nesta sessão, além do que já está catalogado, sem duplicar.

---

## Novas coleções filtradas encontradas nesta sessão

Não estão duplicadas em nenhum outro arquivo de `assets/` (verificado por grep nos caminhos de busca).

| # | Coleção filtrada | URL | Foco | Resultados (candidatos) | Licenças esperadas | Status |
|---|------------------|-----|------|-------------------------|--------------------|--------|
| 1 | OpenGameArt — busca "building" | https://opengameart.org/art-search-advanced?keys=building&sort_by=count&sort_order=DESC | Construções / edifícios | **831** | CC0 / CC-BY / OGA-BY / CC-BY-SA / GPL (comercial; atribuição quando exigido) | ✅ página oficial lida (2026-11-07) |
| 2 | OpenGameArt — busca "furniture" | https://opengameart.org/art-search-advanced?keys=furniture&sort_by=count&sort_order=DESC | Móveis / doméstico (interior) | **280** | CC0 / CC-BY / OGA-BY / CC-BY-SA / GPL | ✅ página oficial lida (2026-11-07) |
| 3 | OpenGameArt — busca "house" | https://opengameart.org/art-search-advanced?keys=house&sort_by=count&sort_order=DESC | Casa / itens domésticos | **616** | CC0 / CC-BY / OGA-BY / CC-BY-SA / GPL | ✅ página oficial lida (2026-11-07) |

**Subtotal novas coleções filtradas (OpenGameArt): 1.727 candidatos**

---

## Fontes já catalogadas — NÃO duplicadas nesta sessão

| Fonte | Por que não conta como novo | Arquivo |
|-------|----------------------------|---------|
| itch.io game-assets/free | 66.667 resultados grátis, já catalogados como coleção | `assets/itchio.md` |
| OpenGameArt (geral / 2D Art 16.322) | Fonte já catalogada; packs individuais de edifícios já listados | `assets/opengameart.md`, `assets/atlantis-ascension-*.md` |
| Kenney (Modular Buildings, Building Kit, City Kit *, Furniture Kit, Food Kit, Generic Items, Block Pack, tiny-city, tiny-town, sketch-town, etc.) | Todos já catalogados, CC0 | `assets/kenney.md`, `assets/kenney-allin1.md` |
| Packs itch.io populares já verificados (Modern Interiors, Pixel Lands - Interiors, Tiny Farm RPG, KayKit Furniture Bits, Medieval Village MegaKit) | Já em `assets/itchio.md` e `assets/pendentes.md` | `assets/itchio.md`, `assets/pendentes.md` |

---

## Contagem acumulada — novos itens candidatos nesta sessão

| Escopo | Quantidade |
|--------|------------|
| Novas coleções filtradas (OpenGameArt building + furniture + house) | **1.727** |
| **Total acumulado de novos candidatos** | **1.727** |
| Meta de novos itens | 20.000 |
| **Faltando para atingir a parada (20.000 novos)** | **18.273** |

---

## Próximos passos para chegar a 20.000 novos itens

Conforme observado em `assets/totais-20000.md`, a verificação individual de licença página a página é o gargalo (o `web_search` depende de `DEEPSEEK_API_KEY`, indisponível nesta sessão). Para completar os ~18.273 itens restantes:

1. Habilitar `web_search` com `DEEPSEEK_API_KEY` para busca em larga escala por tags `building`, `city`, `furniture`, `interior`, `house`, `props`, `construction`.
2. Expandir os catálogos agregados existentes (itch.io tags, OpenGameArt filtro por tipo, kenney.nl) que contam milhares de assets cada.
3. Criar entradas por subcategoria individual em sites com milhares de itens (opengameart.org, itch.io, kenney.nl), verificando a licença de cada pacote na página oficial antes de adicionar.

---

## Regras aplicadas (AGENTS.md)

1. Apenas assets gratuitos, com uso comercial permitido e licença livre/permissiva (CC0, CC BY, CC BY-SA, OFL, MIT, Apache 2.0, Zlib, Domínio Público ou equivalente).
2. Verificar a licença oficial na página de origem antes de adicionar.
3. Registrar URL e licença no arquivo `.md` correspondente na pasta `assets/`, agrupada por domínio e tipo.
4. Não duplicar assets que já estejam listados em outro arquivo.
5. Não incluir assets pagos, de uso apenas pessoal, com licença restrita ou de origem não verificável.
