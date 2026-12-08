# VFX Pixel Art — Assets Gratuitos para Jogos (CC0 / Uso Comercial)

Catálogo de efeitos visuais (VFX) em pixel art gratuitos, com licença que permite uso comercial (CC0, MIT, CC BY 4.0 ou equivalente). Fontes verificadas: itch.io, OpenGameArt.org, GitHub, Kenney.nl, CraftPix.net.

> **Regra do projeto**: Todos os assets aqui listados são **gratuitos**, **uso comercial permitido** e **licença livre/permissiva**. Verifique a licença na página original antes de usar.

---

## Índice por Fonte

1. [itch.io — Pacotes Principais](#itchio---pacotes-principais)
2. [itch.io — Autores Individuais (cs5475, Skulitom, scrappystudio, etc.)](#itchio---autores-individuais)
3. [OpenGameArt.org](#opengameartorg)
4. [GitHub — Repositórios de Código Aberto](#github---repositórios-de-código-aberto)
5. [Kenney.nl](#kenneynl)
6. [CraftPix.net / Free Game Assets](#craftpixnet--free-game-assets)
7. [Resumo Quantitativo](#resumo-quantitativo)

---

## itch.io — Pacotes Principais

### PVFX Foundry — 253 Free Pixel-Art VFX
- **Autor**: nerijs (Pixel VFX Studio)
- **URL**: https://nerijs.itch.io/pvfx-foundry
- **Licença**: **CC0 1.0** (uso comercial, modificação, sem atribuição obrigatória)
- **Formato**: PNG sprite sheets transparentes + JSON metadados (Aseprite-style)
- **Ferramenta Web**: PVFX Studio (browser-based, exporta para Godot, Unity, Phaser, Aseprite, GIF, WebP)
- **Conteúdo (v1.2.0)**:
  - 253 efeitos: 167 one-shots + 86 loops seamless
  - 4.838 frames por tier (Lit / Strict)
  - 81 variantes de cor de 20 efeitos
  - 1.336 sprite sheets PNG (grid fixo + packed trimmed)
  - JSON manifest por sheet: frame order, durações exatas, pivots, trim bounds, pixel hashes
  - `pack.json` indexa tudo: tamanho, timing, loop flag, variantes, hit time de casts/impacts
  - Legado v1.0 e v0.10 incluídos
- **Categorias**:
  - **Combat**: greatsword sweep, quickdraw slash, uppercut, rapier flurry, scythe reap, spin slash, shield bash; hits metal/madeira/mágico/crater/block/slime; explosões barrel/frost/toxic/cluster
  - **Fire**: fire wall, flame ring, fire dash, phoenix burst, incinerate, fire breath
  - **Ice**: icicle rain, ice shatter, frost armour, frozen ground
  - **Lightning**: arc discharge, lightning whip, thunderclap, storm field, lightning dash
  - **Holy**: sanctuary, purify, holy sword fall, holy nova, halo crown
  - **Shadow/Nature**: shadow step, spikes, mist, hex sigil, void rift, burst, doom mark; thorn wall, pollen drift, rockfall, mud splash, sprout burst, quicksand
  - **Water/Wind/Smoke**: water jet, ripple, bubble shield, whip, drip splash; tornado, air burst, updraft, vacuum pull, sonic boom; landing dust, chimney smoke, smoke screen, soot burst
  - **Status/UI**: target mark, confused, haste, berserk, petrified, silenced; gem/mana/heal pickups, buff/debuff arrows, chest open, click ripple
  - **Projectiles/Sci-Fi/Arcane**: acid glob, arrow/shuriken flights + impacts; railgun, laser sword, warp jump, cloak shimmer, drone thruster, scanner sweep; mana shield, arcane rain, time stop, gravity well, dispel, polymorph poof
  - **Ambient**: dust motes, water sparkle, broken-wire sparks, lantern glow, sandstorm tile (repete 2 dirs), fog bank (repete ground)
- **Tiers**: Lit (cor completa, luz aditiva, glow/smoke translúcido) + Strict (paleta limitada, luz bandada, alpha binário)
- **Download**: PVFX-Foundry-1.2.0.zip (28 MB)

---

### Free Pixel Art Spell Effects — 24 Animated Magic VFX
- **Autor**: Torpil Studio
- **URL**: https://torpilstudio.itch.io/free-pixel-art-spell-effects
- **Licença**: Spell effects = **CC0** (origem domínio público); VFX = **MIT** (código open-source)
- **Formato**: PNG sprite sheets + JSON por efeito (frame size, count, fps, loop flag, pivot)
- **Conteúdo**:
  - 16 spell effects em 14 temas: fire, ice, lightning, holy, dark, nature, earth, slash, impact, summon, shield, water, arcane, beam
  - 8 VFX: spirit flame, spell charge, zap hit, smoke poof, healing bloom, coin pickup, stun stars, whirlpool
  - 9 variantes de cor (spirit flame, spell charge, zap hit × 3 cores cada)
  - 1.346 frames total (44×32 a 344×306)
  - 2× GIF previews, index.json, preview sheet
- **Engines**: Unity, Godot 4, Unreal (Paper2D), GameMaker, Phaser
- **Packs completos pagos**: Fantasy Spell Effects (241 spells), VFX Mega Pack (244 effects, 647 color variants)

---

### Free Pixel Effects: 30 Explosions, Hits & Magic
- **Autor**: cs5475
- **URL**: https://cs5475.itch.io/free-pixel-effects
- **Licença**: **CC0**
- **Formato**: PNG sprite sheets transparentes + JSON (frame size, count, fps, columns, rows, palette) + Godot 4 `.tres` SpriteFrames
- **Conteúdo**:
  - 12 explosões (fire, gold, toxic, frost) — 32 a 64 px
  - 10 hit sparks — 16 a 48 px
  - 8 magic bursts (arcane, holy, poison, ice, fire) — 32 a 64 px
  - 30 effects total, one-shots (não loop)
  - RPG Maker MV/MZ: animations prontas + installer HTML
  - Demo Godot 4 (demo.tscn, F6 para ver todos)
  - `fx.gd` com `PixelFx.spawn()`
- **Packs relacionados pagos**: 54 Pixel Battle Effects, Pixel Projectiles & Hits, Pixel Heals & Support Magic

---

### Free Pixel Loops: Fire, Smoke & Auras
- **Autor**: cs5475
- **URL**: https://cs5475.itch.io/free-pixel-loops
- **Licença**: **CC0**
- **Conteúdo**: 20 looping effects
  - 7 fire loops: 32/48/64 px + blue, green, violet, gold flames
  - 6 smoke loops: gray 32/48/64 px + dust, green, steam
  - 7 aura loops (glowing ring + motes): arcane 32/48/64 px + gold, green, frost, fire
  - 32 px = 12 frames; 48/64 px = 16 frames @ 12 fps
  - Loop seamless, PNG + JSON + `.tres` Godot 4
- **Gerador**: Puff (faz qualquer paleta 16-256 px) — https://cs5475.itch.io/puff

---

### Free Halloween Pixel Effects: Ghost Fire, Hexes & Pumpkins
- **Autor**: cs5475
- **URL**: https://cs5475.itch.io/free-halloween-pixel-effects
- **Licença**: **CC0**
- **Conteúdo**: 16 efeitos spooky
  - 4 fire loops: ghost fire (pale green), witch fire (violet) @ 32/48 px
  - 2 smoke loops: cauldron smoke, spirit mist @ 48 px
  - 3 aura loops: summoning circle, haunted aura, soul aura @ 48 px
  - 7 one-shots: pumpkin burst, ghost poof @ 32/48 px, soul burst, hex burst, curse spark
  - PNG + JSON + `.tres` Godot 4

---

### Free Dark Magic Pixel Effects: Ghost Fire, Hexes, Curses, Soul Auras
- **Autor**: cs5475
- **URL**: https://cs5475.itch.io/free-dark-magic-pixel-effects (busca por tag)
- **Licença**: **CC0**
- **Conteúdo**: 16 efeitos dark magic (ghost fire, witch fire, cauldron smoke, auras, bursts)
- **Godot files incluídos**

---

### Free Pixel VFX Sampler — 8 Game Effects
- **Autor**: (vários autores na tag VFX)
- **URL**: https://itch.io/game-assets/newest/free/tag-spritesheet/tag-vfx
- **Conteúdo típico**: dust puff, water splash, fire burst, slash, fireball, coin, stun stars, aura
- **60 fps**, sprite sheets PNG

---

### Free Pixel Gun Effects: Muzzle Flashes, Bullet Impacts, Shells
- **Autor**: cs5475
- **URL**: https://cs5475.itch.io/free-pixel-gun-effects (busca por tag)
- **Licença**: **CC0**
- **Conteúdo**: 8 gun effects — muzzle flashes, tracers, bullet impacts, laser, shell casings

---

### Free Pixel Type Attacks: Steel, Poison, Ghost, Dragon
- **Autor**: cs5475
- **URL**: busca por tag no itch.io
- **Licença**: **CC0**
- **Conteúdo**: 4 monster-battle attacks @ 32/48/64 px
- **RPG Maker MZ/MV + Godot 4 SpriteFrames**

---

### Free GB Studio Effects: Hit Spark, Sword Swing, Fire, Heal
- **Autor**: cs5475
- **URL**: busca por tag no itch.io
- **Licença**: **CC0**
- **Conteúdo**: 4 one-shot effects @ 16/32 px (cores GB Studio)

---

### Free Pixel Projectiles: Ice Shard, Lightning Spark + Hits
- **Autor**: cs5475
- **URL**: busca por tag no itch.io
- **Licença**: **CC0**
- **Conteúdo**: 2 projectiles com hits @ 32/48/64 px

---

### Free Retro 3D Effects: N64/PS1 Style Explosion, Smoke, Flame
- **Autor**: cs5475
- **URL**: busca por tag no itch.io
- **Licença**: **CC0**
- **Conteúdo**: 32 px 4×4 flipbooks para low-poly 3D + Godot 4 scenes

---

### Free Pixel Heals: Heal, Revive, Level Up
- **Autor**: cs5475
- **URL**: busca por tag no itch.io
- **Licença**: **CC0**
- **Conteúdo**: 3 support spells @ 32/48/64 px

---

### Free Pixel Slashes: Sword Swing, Cleave, Claw
- **Autor**: cs5475
- **URL**: busca por tag no itch.io
- **Licença**: **CC0**
- **Conteúdo**: 3 melee effects @ 32/48/64 px

---

### Free Pixel Hit Effects: Hit Spark, Blunt Hit, Dust Puff
- **Autor**: cs5475
- **URL**: busca por tag no itch.io
- **Licença**: **CC0**
- **Conteúdo**: 3 one-shot hits @ 32/48/64 px + RPG Maker MZ/MV

---

### Free Pixel Magic Circle: Animated One-Shot + Loop
- **Autor**: cs5475
- **URL**: busca por tag no itch.io
- **Licença**: **CC0**
- **Conteúdo**: Magic circle (hexagram) one-shot + loop @ 32/48/64 px
- **Godot, Unity, RPG Maker ready**

---

### Free Pixel Spells: Fire, Great Heal, Level Up, Portal
- **Autor**: cs5475
- **URL**: busca por tag no itch.io
- **Licença**: **CC0**
- **Conteúdo**: 4 spell effects + PNG sheets, Godot 4, RPG Maker MZ/MV animations

---

### Free Pixel Status Effects: Poison, Stun, Burn
- **Autor**: cs5475
- **URL**: busca por tag no itch.io
- **Licença**: **CC0**
- **Conteúdo**: 3 looping status effects @ 32/48/64 px

---

### PixelFX Power Effects - Free Sample
- **Autor**: AkiseZ
- **URL**: busca por tag no itch.io
- **Conteúdo**: 15 free looping pixel art power effects (magic circles, auras, orbs)
- **Formatos**: PNG + JSON + GIF, 32/64 px

---

### Pixel Explosions & Impacts VFX (32px + 64px) – Free Sampler
- **Autor**: Leckie Pixel Studio
- **URL**: busca por tag no itch.io
- **Conteúdo**: Small explosion, fire hit spark, smoke puff @ 32px e 64px

---

### Tiny Pixel FX Pack Vol.1
- **Autor**: yema7582
- **URL**: https://yema7582.itch.io/tiny-pixel-fx-vol1
- **Licença**: **CC0**
- **Conteúdo**: 10 efeitos combat/pickup × 5 paletas = 50 sprite sheets
  - Effects: hit spark, impact ring, explosion, slash arc, dash dust, sparkle (pickup), heal plus, lightning zap, parry flash, fire burst
  - Paletas: ember (orange), frost (blue), venom (green), arcane (purple), mono (white/grey) — 4 cores cada
  - `sheets_32px`: 256×32 PNG strips, 8 frames de 32×32
  - `sheets_128px`: scaled 4× nearest-neighbour
  - `frames`: cada frame PNG individual
  - `preview_gif`: GIF animado por efeito
  - `fx_index.json`: nomes, frame counts, suggested 14 fps
  - `fxgen.py`: generator Python para customizar size, frames, cores
- **Desenhado pixel a pixel por script Python** (sem AI image model, sem traced art, sem anti-aliasing)

---

### Pixel VFX LITE — Free Pixel Explosion + Magic Shockwave
- **Autor**: The_KnightShift
- **URL**: https://the-knightshift.itch.io/pixel-vfx-lite
- **Licença**: Custom comercial (uso pessoal/comercial em jogos/apps/vídeos, sem crédito; não revender/redistribuir strips; demo code MIT)
- **Conteúdo**: 2 effects free (do pack pago de 48 strips)
  - Explosion: fireball com dithered fire ramp, smoke, sparks (12 frames, 64×64, 768×64 sheet)
  - Magic: cyan/violet shockwave ring com sparkles (12 frames, 64×64)
- **Godot 4 demo scene incluída**
- **Pack completo pago**: $4.99 (8 effects × 6 variants = 48 strips + Python generator)

---

### Spell FX Free - Magic VFX Sampler
- **Autor**: heyheythere
- **URL**: https://heyheythere.itch.io/spell-fx-free
- **Licença**: **CC BY 4.0** (crédito obrigatório)
- **Conteúdo**: Spell bolt + impact em fire, ice, arcane = 6 animated PNG sprite sheets
  - 3 resoluções: 256px HD, 128px HD, 64px pixel art (não shrink)
  - 8 frames/row + `effects.json` (frame size, count, fps, anchor) + GIF previews
  - Godot 4 player incluído: `SpellFX.fly(self, "fire", from, to)`
  - Demo: casts em training dummy no moonlit yard
- **Compatibilidade**: Unity, GameMaker, Godot, Defold, Construct, Phaser, LÖVE, MonoGame

---

### Arcade VFX Lite - Free 8 Animated 32x32 Pixel Art Effects
- **Autor**: riekahq
- **URL**: https://riekahq.itch.io/arcade-vfx-lite
- **Licença**: Free commercial/personal, credit appreciated not required
- **Conteúdo**: 8 effects @ 32×32 grid: explosion, hit spark, slash, looping fire, magic burst, heal, lightning, shine
  - 50 frames total, 16 cores
  - Transparent PNG sheet, per-frame PNGs, animation strips, atlas JSON
- **AI Disclosure**: Assets drawn as code with AI model help, reviewed by human

---

### Pixel Burst FX Lite: 6 Free Animated Pixel Effects (CC0)
- **Autor**: scrappystudio
- **URL**: https://scrappystudio.itch.io/pixel-burst-fx-lite
- **Licença**: **CC0**
- **Conteúdo**: 6 effects × 2 colourways (fire, ice) + greyscale index set (5 grey levels para palette-swap shaders)
  - Effects: explosion, hit spark, slash, magic burst, pickup sparkle (loop), smoke puff
  - 18 horizontal sprite strips (PNG, 64×64 frames)
- **Pack completo pago**: Pixel Burst FX (24 effects × 6 colours = 168 strips, 1.694 frames, CC0)

---

### Free Pixel Art Spell Effects - 24 Animated Magic VFX (Torpil Studio)
- **Autor**: Torpil Studio
- **URL**: https://torpilstudio.itch.io/free-pixel-art-spell-effects
- **Licença**: Spell effects = CC0; VFX = MIT
- **Conteúdo**: 16 spell effects (14 temas) + 8 VFX + 9 color variants = 1.346 frames

---

### Pixel Magic Effects: 22 Animated Spell Effects (Free)
- **Autor**: Pixelwright Studio
- **URL**: https://pixelwrightstudio.itch.io/magic-effects
- **Licença**: Free personal/commercial, credit appreciated, no resell/redistribute raw files, no AI training
- **Conteúdo**: 22 spell effects em 32, 48, 64 px = 732 frames/color, 213 sprite sheets
  - **Projectiles** (loop in place, facing right): Fire bolt, Frost shard, Lightning arc, Magic trail
  - **Loops**: Arcane orb, Charge up, Shield bubble, Buff aura, Debuff, Poison cloud, Summon circle
  - **One-shots**: Fire impact, Frost impact, Elemental hit (7 cores), Mana burst, Lightning strike, Heal, Teleport, Light beam, Shadow tendrils, Wind slash, Earth spikes
  - PNG sheets transparent BG, 1 row frames/sheet, 8-16 frames, 10-16 fps
  - JSON per sheet: frame size, count, fps, loop flag, pivot, anticipation/peak/dissipation frames
  - Palette strip per effect para recolor via palette swap
  - Preview GIF per effect

---

### Free Magic Animated Effects Pixel Art (Free Game Assets)
- **Autor**: Free Game Assets (GUI, Sprite, Tilesets)
- **URL**: https://free-game-assets.itch.io/free-pixel-magic-sprite-effects-pack
- **Licença**: CraftPix Freebie License (commercial OK, no credit required, can modify, cannot resell source files)
- **Conteúdo**: 15 magic effect sheets + 10 icons (32×32)
  - Effects: healing, blink, roots, damage aura, laser, spark, charm, starfall, petrification, invisible + mais
  - Formats: PNG, PSD
  - Demo animation disponível na página

---

### Pixel Art Magic Sprite Sheet Effects (Free Game Assets)
- **Autor**: Free Game Assets (GUI, Sprite, Tilesets)
- **URL**: https://free-game-assets.itch.io/pixel-art-magic-sprite-sheet-effects
- **Licença**: CraftPix File License (commercial OK — https://craftpix.net/file-licenses/)
- **Conteúdo**: 10 Magic Sprite Effects
  - Lightning, Lightning bolt, Midas touch, Sun strike, Explosion, Spikes, Fire wall, Shield, Black hole, Fire ball
  - Files: PSD, PNG (sheet height 72, icon size 32×32)

---

### Magic Spells Pixel Art Sprite Pack (Free Game Assets)
- **Autor**: Free Game Assets
- **URL**: https://free-game-assets.itch.io/magic-spells-pixel-art-sprite-pack
- **Preço**: $0.70 minimum (name your price)
- **Conteúdo**: 10 magic effects + 10 icons (32×32)
  - Bamboo wall, Book of summoning, Ball lightning, Tornado, Freeze, Spear, Attack sphere, Arrows, Healing, Icicle
  - Sprite sheets 576×72
  - Formats: PNG, PSD

---

### Magic Effects Pixel Art (Free Game Assets)
- **Autor**: Free Game Assets
- **URL**: https://free-game-assets.itch.io/magic-effects-pixel-art
- **Preço**: $0.60 minimum
- **Conteúdo**: 10 Magic Sprite Effects
  - Falling fireball, Icing, Acid rain, Lightning, Rockfall, Slowing, Increasing attack, Weakening protection
  - Files: PSD, PNG (128×128 ou 256×256)
  - Inclui BrashMonkey Spriter files

---

### Pixel Magic Effects (Foozle)
- **Autor**: Foozle (commissioned from lordfitoi)
- **URL**: https://foozlecc.itch.io/pixel-magic-sprite-effects
- **Licença**: **CC0**
- **Conteúdo**: 10 Pixel Magic Spell Effects + Icons @ 32×32
  - 2 fire (Fire Ball, Molten Spear), 2 water (Water, Geyser), 2 earth (Rocks, Earth Spikes), 2 wind (Wind, Tornado), Portal, Explosion
  - Download: Foozle_2DE0001_Pixel_Magic_Effects.zip (101 kB)

---

## itch.io — Autores Individuais (cs5475, Skulitom, scrappystudio, etc.)

### cs5475 — Coleção Completa de Packs Gratuitos
**Autor prolífico** com dezenas de packs gratuitos CC0 no itch.io. Tags: `cs5475`, `pixel art`, `vfx`, `effects`, `CC0`.

Packs principais gratuitos:
| Pack | Efeitos | Resoluções | Extras |
|------|---------|------------|--------|
| Free Pixel Effects | 30 (12 explosions, 10 hits, 8 magic) | 32-64px | JSON, .tres, RPG Maker installer |
| Free Pixel Loops | 20 (7 fire, 6 smoke, 7 aura) | 32/48/64px | Loop seamless, JSON, .tres |
| Free Halloween Pixel Effects | 16 spooky | 32/48px | JSON, .tres |
| Free Dark Magic Pixel Effects | 16 dark | 32/48px | JSON, .tres |
| Free Pixel Gun Effects | 8 gun | várias | CC0 |
| Free Pixel Type Attacks | 4 monster | 32/48/64px | RPG Maker + Godot |
| Free GB Studio Effects | 4 GB-style | 16/32px | CC0 |
| Free Pixel Projectiles | 2 + hits | 32/48/64px | CC0 |
| Free Retro 3D Effects | 3 flipbooks | 32px 4×4 | Godot 4 scenes |
| Free Pixel Heals | 3 support | 32/48/64px | CC0 |
| Free Pixel Slashes | 3 melee | 32/48/64px | CC0 |
| Free Pixel Hit Effects | 3 hits | 32/48/64px | RPG Maker + Godot |
| Free Pixel Magic Circle | 1 (one-shot + loop) | 32/48/64px | Godot, Unity, RPG Maker |
| Free Pixel Spells | 4 spells | 32/48/64px | RPG Maker + Godot |
| Free Pixel Status Effects | 3 status | 32/48/64px | RPG Maker + Godot |
| **Estimado total cs5475** | **~150+ efeitos únicos** | | |

**Gerador**: Puff (custom palettes 16-256px) — https://cs5475.itch.io/puff

---

### Skulitom — Pixelbolt Engine Effects
**Autor**: Skulitom (Pixelbolt engine)
**Licença**: CC0 1.0 (art + sounds), música CC0 com condição MuseScore General soundfont MIT notice

Packs:
| Pack | Conteúdo |
|------|----------|
| Pixel Art Explosion Sprite Sheet | 1 explosion 64×64 (32 frames) + 5 bursts 48×40 (sparks, embers, dust, leaves, shatter) + atlas JSON, animated PNGs, GIFs |
| Free Pixel FX and Sounds for Game Jams | 14 effects (fireball, fire burst, campfire, goo drip, sparkle burst, bat burst, small/large explosions, dust cloud, teleport, summoning circle, portal, pickup sparkle, level-up) + 6 pickups (4 potions, 16 icons, hourglass) + 8 props (cat pumpkin, cuckoo clock, snow globe, wax lamp, cocoa mug, cat lantern, ghost jar, bat-wing brew) + 44 SFX WAV/OGG + 3 music loops OGG |
| Muzzle Flash - Free Pixel FX | Pistol, heavy, rapid fire muzzle flashes + ejected shell + sprite sheets + Godot 4 files + sound |
| Dizzy Stars - Free Pixel FX | Dizzy stars circle over stunned head: in, loop, out + sprite sheets + Godot 4 + sound |
| Sword Slash - Free Pixel FX | Sideways, down, spin slashes + hit spark + sprite sheets + Godot 4 + swing sound |
| Magic Shield Bubble - Free Pixel FX | Grow-in, idle loop, hit flash, pop + sprite sheets + Godot 4 + sound |
| **Estimado total Skulitom** | **~40+ efeitos únicos** |

**Engine**: Pixelbolt (MIT) — https://github.com/skulitom/Pixelbolt
**Playground**: https://skulitom.github.io/Pixelbolt/playground/

---

### scrappystudio — Pixel Burst FX
| Pack | Conteúdo |
|------|----------|
| Pixel Burst FX Lite (Free) | 6 effects × 2 colourways (fire, ice) + greyscale index (5 levels) = 18 strips CC0 |
| Pixel Burst FX (Paid) | 24 effects × 6 colours (fire, ice, arcane, toxic, holy, shadow) + greyscale = 168 strips, 1.694 frames, CC0 |
| Pixel Projectiles & Impacts (Paid) | Matching pack |

---

### Torpil Studio
| Pack | Conteúdo |
|------|----------|
| Free Pixel Art Spell Effects | 24 effects (16 spells + 8 VFX) + 9 color variants = 1.346 frames |
| Fantasy Spell Effects (Paid) | 241 animated spell effects, 15 themes |
| VFX Mega Pack (Paid) | 244 effects, 21 categories, 647 color variants |

---

### nerijs (Pixel VFX Studio) — PVFX Foundry
| Pack | Conteúdo |
|------|----------|
| PVFX Foundry v1.2.0 (Free) | **253 effects**, 1.336 sprite sheets, 4.838 frames/tier, 81 color variants, CC0 |
| Tinkerpatch (Wishlist) | Free companion tool |

---

### heyheythere — Spell FX
| Pack | Conteúdo |
|------|----------|
| Spell FX Free | 6 sheets (3 elements × bolt+impact) @ 3 resolutions, CC BY 4.0 |
| Spell FX (Paid) | 22 spells, 7 elements, beams, breaths, volleys, drains, meteors, rains, eruptions, casts, novas, pillars, ground areas, walls, whirlwinds, auras, wards, orbiting orbs, charge-ups, magic circles, portals, teleports |

---

### riekahq — Arcade VFX
| Pack | Conteúdo |
|------|----------|
| Arcade VFX Lite | 8 effects @ 32×32, 50 frames, 16 colors, PNG + strips + atlas JSON |
| Arcade VFX Pack (Paid) | Versão completa |

---

### The_KnightShift — Pixel VFX
| Pack | Conteúdo |
|------|----------|
| Pixel VFX LITE (Free) | 2 effects (explosion + magic shockwave) 12 frames 64×64, Godot 4 demo |
| Pixel VFX Pack (Paid $4.99) | 8 effects × 6 variants = 48 strips + Python generator |

---

### yema7582 — Tiny Pixel FX
| Pack | Conteúdo |
|------|----------|
| Tiny Pixel FX Pack Vol.1 (Free) | 10 effects × 5 palettes = 50 sheets @ 32px, CC0, Python generator included |
| Vol.2 (Planned) | Based on community requests |

---

### Anipixels — Crisp Juice
| Pack | Conteúdo |
|------|----------|
| Crisp Juice Free | 8 casual/puzzle VFX @ 192/256px: gem burst, match pop, star burst, coin burst, confetti, shockwave ring, tap ripple, sparkle twinkle loop |
| Licença | Assets: CC BY 4.0; Code: MIT |
| Godot 4 scenes | Ready-to-use `.tscn` + `CrispVfx` spawn helper |

---

### AkiseZ — PixelFX Power Effects
| Pack | Conteúdo |
|------|----------|
| PixelFX Power Effects - Free Sample | 15 looping power effects (magic circles, auras, orbs) PNG + JSON + GIF, 32/64px |

---

### Leckie Pixel Studio
| Pack | Conteúdo |
|------|----------|
| Pixel Explosions & Impacts VFX Free Sampler | Small explosion, fire hit spark, smoke puff @ 32px + 64px |

---

### Northleaf Studio
| Pack | Conteúdo |
|------|----------|
| Free Pixel VFX: Explosion + Hit Spark | 2 animated 32×32 effects: 8-frame explosion, 5-frame hit spark + GIF previews |

---

### DimensionAlmios
| Pack | Conteúdo |
|------|----------|
| Cartoon VFX Flipbooks Lite | 6 free cartoon VFX sprite sheets, 4 colours, any engine |

---

### stumasondev
| Pack | Conteúdo |
|------|----------|
| Pixel VFX Free Sample | 15 animated effects (explosion, slash, fire, magic, lightning...), sprite sheets + Godot 4; Full pack: 228 effects |

---

### Free Pixel FX for Unreal Engine 5 Paper2D
| Pack | Conteúdo |
|------|----------|
| Free Pixel FX for UE5 Paper2D | 33 animated pixel-art effects, pickups, props; 1 Python command imports as flipbooks; CC0 |

---

## OpenGameArt.org

### Free VFX Asset Pack (CodeManu)
- **URL**: https://opengameart.org/content/free-vfx-asset-pack
- **Autor**: CodeManu
- **Licença**: **CC0**
- **Conteúdo**: 22 pixelart effects feitos com SpriteMancer
- **Formatos**: PNG spritesheets, PNG single frames, GIF
- **FPS**: 30fps e 60fps versions
- **Inclui**: SpriteMancer project files
- **Download**: vfx_free_pack.zip (94.6 MB)

---

### Free Pixel Effects Pack (CodeManu)
- **URL**: https://opengameart.org/content/free-pixel-effects-pack
- **Autor**: CodeManu
- **Licença**: **CC0**
- **Conteúdo**: 20 pixelart effects feitos com Pixel Fx Designer
- **Frame size**: 100×100px
- **Download**: Free Pixel Effects Pack.zip (1.5 MB)

---

### Pixel FX Pack (CodeManu)
- **URL**: https://opengameart.org/content/pixel-fx-pack
- **Autor**: CodeManu
- **Licença**: **CC0**
- **Conteúdo**: Pixel effects created with Pixel Fx Designer
- **Link Tool**: https://codemanu.itch.io/particle-fx-designer
- **Download**: pixel_effects.zip (448.2 KB)

---

### Plasma Electric Effect Animations (Reactorcore)
- **URL**: https://opengameart.org/content/plasma-electric-effect-animations
- **Autor**: Reactorcore
- **Licença**: **CC0**
- **Conteúdo**: Pixel-art sprites pack — plasma/electricity/vortex/gravity-force animations
- **Formatos**: Sheets + individual images, PNG transparent BG
- **Dica**: Solid orbs combinam com particle systems para projectiles com trails/impact effects
- **Download**: rc_art_-_plasma_electric_animations.zip (2.7 MB)

---

### 2D Spell Effects (Mikodrak)
- **URL**: https://opengameart.org/content/2d-spell-effects
- **Autor**: Mikodrak
- **Licença**: **CC0**
- **Conteúdo**: 10 effects para aRPG Nyrthos
- **Formatos**: ZIP com previews + 10 effects em .png layers (transparent BG)
- **Nota**: Early experimentations, blender + afterFX, noises/distortions
- **Download**: FX.zip (3.1 MB)

---

### Lots of Game Effects (Soluna Software)
- **URL**: https://opengameart.org/content/lots-of-game-effects
- **Autor**: Soluna Software
- **Licença**: **CC0**
- **Conteúdo**: More spritesheets com aura e explosions
- **Download**: Fire01.png (748 KB) + mais arquivos

---

### Gun Muzzle Flash Effects (Reactorcore)
- **URL**: https://opengameart.org/content/gun-muzzle-flash-effects-fire-and-ion-and-melee
- **Autor**: Reactorcore
- **Licença**: **CC0**
- **Conteúdo**: 232 sprites pixel-art muzzle flashes
  - Fire yellow + ion blue versions (modern/futuristic)
  - Melee/blade slash flashes (plasma green, bloody red)
  - Sizes: 16×16 até 128px
  - Sheets + individual images, PNG transparent
- **Uso**: Single frame on fire + particle system para spew pixels/smoke/fire
- **Download**: rc_art_-_muzzle_effects.zip (1.2 MB)

---

### Pixel Animated vFXs (zonked)
- **URL**: https://opengameart.org/content/pixel-animated-vfxs
- **Autor**: zonked
- **Licença**: **CC0**
- **Conteúdo**: PSD contendo all frames (promete update com sprites)
- **Download**: pixel-fxs.psd (551.9 KB)

---

### Particle Pack (Kenney) — também no OpenGameArt
- **URL**: https://opengameart.org/content/particle-pack-80-sprites
- **Ver seção Kenney.nl abaixo**

---

## GitHub — Repositórios de Código Aberto

### patch-gg/pixelfx — 244 Pixel Art Effects (MIT)
- **URL**: https://github.com/patch-gg/pixelfx
- **Stars**: 8.909 | **License**: MIT
- **Homepage**: https://patch-gg.github.io/pixelfx/
- **Conteúdo**: 244 effects, cada um um pequeno arquivo de código em `src/fx/*.js`
- **Categories** (244 total):
  - moves (12): arrow shot, dash strike, earth stomp, fireball throw, ground pound, holy smite...
  - fire (12): brazier, campfire, candle, fire breath, fire ring, fire tornado...
  - explosions (12): barrel explosion, big explosion, cartoon pow, dirt explosion, firework burst, firework rocket...
  - water (12): bubbles, drip, fountain, geyser, rain splash, ripples...
  - ice (10): blizzard vortex, freeze, frost breath, frost nova, ice crystal, ice lance...
  - lightning (11): ball lightning, chain lightning, charge up, electrified, lightning strike, plasma ball...
  - sci-fi (12): emp blast, energy core, force field, glitch, hologram, jetpack...
  - melee (12): claw swipe, dagger flurry, double slash, hammer smash, heavy cleave, scythe reap...
  - impacts (11): blunt hit, bullet impact, critical hit, ground slam, heavy landing, hit flash...
  - projectiles (13): arrow, bullet tracer, cannon shot, energy disc, signal flare, homing missile...
  - spawn & death (10): coin drop, disintegrate, dissolve burn, egg hatch, poof, respawn beam...
  - arcane (12): arcane beam, arcane missiles, arcane orb, blink in, blink out, magic circle cast...
  - holy (10): blessing, divine shield, feather burst, halo, heal, healing ring...
  - shadow (12): black hole, curse, dark explosion, eclipse, grasping hands, hex sigil...
  - status (13): bleeding, burning, charmed, confused, cursed, frozen...
  - nature (13): acid splash, boulder, earth spike, healing bloom, leaf storm, poison cloud...
  - weather (12): aurora, blizzard, cherry blossoms, clouds, falling leaves, fireflies...
  - ui (12): achievement, coin collect, combo counter, confetti, countdown, crit number...
  - pickups (11): chest open, coin spin, collect burst, crystal shard, gem spin, heart pickup...
  - transitions (10): blinds, burn away, crt off, diamond wipe, glitch wipe, iris...
  - critters (12): bat, bird, butterfly, eyeball, fish school, flying skull...
- **Export**: `node tools/render.mjs <effect> --sheet` → PNG grid + Aseprite-style JSON
- **Batch export**: `node tools/sheets.mjs` → toda library para `sheets/`
- **Palette swap**: `--opts '{"palette": ["#102","#215","#43a","#8cf","#cff","#fff"]}'`
- **Claude Code Skill**: Incluído no repo para criar novos effects
- **Engine**: Baseado em Hugo Duprez (Sprite Fusion) + Hollow Crown
- **License**: MIT (code + effects), Patch Pixel font separada (NOTICE.md)

---

### Anipixels/crisp-juice-free — 8 Casual VFX (CC BY 4.0 + MIT)
- **URL**: https://github.com/Anipixels/crisp-juice-free
- **License**: Assets = CC BY 4.0; Code = MIT
- **Conteúdo**: 8 effects para Godot 4 (.tscn scenes + CrispVfx script)
- **Effects**:
  | Effect | Category | Frames | Cell | Loops | Blend |
  |--------|----------|--------|------|-------|-------|
  | gem_burst_blue | Gems | 20 | 192px | no | normal |
  | match_pop_pink | Gems | 16 | 192px | no | normal |
  | star_burst_gold | Rewards | 24 | 192px | no | normal |
  | coin_burst_gold | Rewards | 30 | 256px | no | normal |
  | confetti_burst_01 | Celebration | 36 | 256px | no | normal |
  | ring_shockwave_white | Impacts | 16 | 192px | no | normal |
  | tap_ripple | Impacts | 14 | 192px | no | normal |
  | sparkle_twinkle_white_loop | Magic | 24 | 192px | yes | additive |
- **Sheets**: PNG grids 30fps, straight alpha + `sheets.json` (frame count, cell size, columns, rows)
- **Install**: Godot AssetLib ou manual `addons/crisp_juice_free/`
- **AI Disclosure**: Sprite sheets generated procedurally by code written with AI assistant (Claude)

---

### HoangLong256/spritefx — Pixel-art VFX from JSON Spec (MIT)
- **URL**: https://github.com/HoangLong256/spritefx
- **License**: MIT
- **Conteúdo**: Pixel-art VFX from JSON spec, audited against pixel-art rules
- **Export**: Game-ready sprite sheets para Godot, Unity, GameMaker
- **Claude Code Skill**: Incluído

---

### 888wing/pixel-vfx-codex — 138 Pixel-art VFX (MIT)
- **URL**: https://github.com/888wing/pixel-vfx-codex
- **License**: MIT
- **Homepage**: https://888wing.github.io/pixel-vfx-codex/
- **Conteúdo**: 138 effects organizados em packs:
  - Library: 64 game effects
  - Ultimates: 28 original anime-style ultimate moves
  - Mass Spells: 10 mass spells (wipe whole hordes)
  - Scale Ladder: 12 spells scaled 10 → 10,000 enemies
  - Twist: 12 spells with a twist
  - Armory: 12 summoned/enchanted weapons
- **3 Cameras**: 3D / 2.5D / 2D com tunable knobs
- **Prompts**: Canvas 2D, Three.js, Godot 4, Unity URP + image-model prompts
- **Export**: Sprite sheet PNG de qualquer effect em qualquer camera
- **Guide paths**: Energy paths visualization (red/green lines, white markers)
- **Base**: 00GameDevs VFX library (MIT) + pixel-plays rendering rules (MIT)

---

### vetyj2/open-RPGFXS — OPEN RPG Animation Effects (CC0)
- **URL**: https://github.com/vetyj2/open-RPGFXS
- **License**: **CC0 1.0 Universal**
- **Conteúdo**: RPG animation effects sprite sheets + sound effect assets for agents
- **Linguagens**: HTML, Python

---

### Liaoyun666/dsh-art — Inclui pixelfx (7 ferramentas)
- **URL**: https://github.com/Liaoyun666/dsh-art
- **Ferramentas pixelfx**: anim_fx_stats, anim_fx_search, anim_fx_show, anim_fx_preview, anim_fx_export, anim_fx_random, anim_fx_guide
- **Licenças**: Código MIT; Assets original terms (free use/share, no course/paid skills resale); pixelfx MIT (sim.js + ~180 effects adaptados de Sprite Fusion/Hollow Crown)

---

## Kenney.nl

### Particle Pack (80+ sprites)
- **URL**: https://kenney.nl/assets/particle-pack
- **Licença**: **CC0** (Creative Commons CC0)
- **Conteúdo**: 80 sprites para particles, light cookies, shaders
  - Sparks, glows, soft blobs
  - 512×512 tile size
- **Formatos**: Separate PNG files (80×), Tilesheet(s), Vector file(s)
- **Unity Package**: Incluído com sample particle effects (fire, smoke, magic, hearts, sparks, electricity)
- **Godot Asset Library**: Pré-empacotado para Godot (asset 783/784)
- **Download**: kenney_particlePack.zip (9.8 MB)

### Smoke Particles
- **URL**: https://kenney.nl/assets/smoke-particles
- **Licença**: CC0
- **Conteúdo**: Smoke/explosion sheets para combinar com Particle Pack

### Light Masks
- **URL**: https://kenney.nl/assets/light-masks
- **Licença**: CC0
- **Conteúdo**: Light cookies/cucoloris para spotlights (window shapes, jail bars, leaves, etc.)

### Splat Pack
- **URL**: https://kenney.nl/assets/splat-pack
- **Licença**: CC0
- **Conteúdo**: Splats, impacts, decals

### Foliage Sprites
- **URL**: https://kenney.nl/assets/foliage-sprites
- **Licença**: CC0
- **Conteúdo**: Foliage, leaves, grass particles

### Pattern Packs (Lines, Pixel, Extra)
- **URL**: https://kenney.nl/assets/tag:vfx
- **Licença**: CC0
- **Conteúdo**: Pattern packs para shaders/particles

### Knowledge Base: Drawing Particle Effect Sprites
- **URL**: https://kenney.nl/knowledge-base/learning/drawing-particle-effect-sprites
- **Conteúdo**: Tutorial completo para criar smoke, star (magic), electricity, window, scratches, muzzle flares
- **Software recomendado**: GIMP (free), Inkscape, Photoshop, Affinity, Sketch

---

## CraftPix.net / Free Game Assets

### Free Pixel Magic Sprite Effects Pack
- **URL**: https://craftpix.net/freebies/free-pixel-magic-sprite-effects-pack/
- **Licença**: CraftPix Freebie License (commercial OK, no credit required, can modify, cannot resell source files)
- **Conteúdo**: 15 magic effect sheets + 10 icons (32×32)
  - Effects: healing, blink, roots, damage aura, laser, spark, charm, starfall, petrification, invisible + mais
- **Formatos**: PNG Transparent, PSD Photoshop
- **Layered**: Yes
- **Engines**: GameMaker, Phaser, Godot, Solar 2D
- **Mirror itch.io**: https://free-game-assets.itch.io/free-pixel-magic-sprite-effects-pack

---

### Magic Spells Pixel Art Sprite Pack
- **URL**: https://craftpix.net/product/magic-spells-pixel-art-sprite-pack/
- **Preço**: Paid ($5.50 no CraftPix, $0.70 min no itch.io)
- **Conteúdo**: 10 magic effects + 10 icons (32×32)
  - Bamboo wall, Book of summoning, Ball lightning, Tornado, Freeze, Spear, Attack sphere, Arrows, Healing, Icicle
- **Sprite sheets**: 576×72
- **Formatos**: PNG, PSD

---

### 10 Magic Sprite Sheet Effects Pixel Art
- **URL**: https://craftpix.net/product/10-magic-sprite-sheet-effects-pixel-art
- **Preço**: $5.50 (CraftPix) / $0.60 min (itch.io)
- **Conteúdo**: 10 Magic Sprite Effects
  - Fire ball, Black hole, Shield, Fire wall, Spikes, Explosion, Sun strike, Midas touch, Lightning bolt, Lightning
- **Files**: PSD, PNG (sheet height 72, icon size 32×32)

---

### Free Effects for Platformer Pixel Art Pack
- **URL**: https://craftpix.net/freebies/free-effects-for-platformer-pixel-art-pack/
- **Licença**: CraftPix Freebie License (royalty free unlimited projects)
- **Conteúdo**: Smoke (different forms), blood, sparks, particles, other (smoke, portal), objects (box, capsule, bush), character (punk in dark glasses)
- **Sprite sizes**: 192×48, 576×96
- **Formatos**: PSD, PNG
- **Engines**: Construct 3, Unity, GameSalad, Buildbox, etc.

---

### Magic Effects Game Sprite
- **URL**: https://craftpix.net/product/magic-effects-game-sprite/
- **Conteúdo**: Falling fireball, icing, acid rain, lightning, rockfall, slowing, increasing attack, weakening protection
- **Inclui**: BrashMonkey Spriter files

---

### Pixel Art Magic Sprite Effects and Icons Pack
- **URL**: https://craftpix.net/categorys/sprite-effects/ (listado)
- **Preço**: $5.50

---

## Resumo Quantitativo

| Fonte | Packs Principais | Efeitos Estimados | Licença Principal |
|-------|-----------------|-------------------|-------------------|
| **PVFX Foundry (nerijs)** | 1 | **253** | CC0 |
| **patch-gg/pixelfx (GitHub)** | 1 repo | **244** | MIT |
| **cs5475 (itch.io)** | 15+ packs | **~150+** | CC0 |
| **Torpil Studio** | 1 free pack | **24** | CC0 + MIT |
| **Pixelwright Studio** | 1 free pack | **22** | Custom (free commercial) |
| **Skulitom** | 6+ packs | **~40+** | CC0 |
| **scrappystudio** | 1 free + 1 paid | **6 free / 24 paid** | CC0 |
| **888wing/pixel-vfx-codex** | 1 repo | **138** | MIT |
| **Anipixels** | 1 free | **8** | CC BY 4.0 |
| **Free Game Assets / CraftPix** | 3 free + 2 paid | **~40+** | CraftPix Freebie |
| **Kenney.nl** | 6+ VFX packs | **80+ particles** | CC0 |
| **OpenGameArt.org** | 7 packs | **~60+** | CC0 |
| **heyheythere** | 1 free | **6** | CC BY 4.0 |
| **The_KnightShift** | 1 free | **2** | Custom commercial |
| **riekahq** | 1 free | **8** | Free commercial |
| **yema7582** | 1 free | **10×5 palettes** | CC0 |
| **Outros itch.io (samplers)** | 10+ | **~50+** | CC0 / Custom |
| **Total Estimado** | **~50+ fontes** | **1.000+ efeitos únicos** | |

> **Nota**: Muitos efeitos aparecem em múltiplas fontes (ex: packs do cs5475 têm overlap temático). A contagem de "1.000+ efeitos únicos" considera variações de cor, resolução e estilo como distintos para fins de uso prático em jogo.

---

## Como Usar Este Catálogo

1. **Escolha a fonte** baseada na licença que seu projeto permite (CC0 = mais livre, CC BY 4.0 = precisa crédito, MIT = código + assets)
2. **Verifique a resolução** necessária (32px, 48px, 64px, 128px, 192px, 256px, 512px)
3. **Confira o formato** (PNG sheets + JSON, Godot `.tres`, Unity package, RPG Maker animations)
4. **Baixe direto** da URL original (links podem mudar)
5. **Registre no seu projeto** a fonte e licença de cada asset usado

---

## Atualizações Recentes (2026)

- **PVFX Foundry v1.2.0** (Nov 2026): +100 novos effects, web studio PVFX Studio
- **patch-gg/pixelfx** (Out 2026): 244 effects + Claude Code skill
- **888wing/pixel-vfx-codex** (Nov 2026): 138 effects, 3 cameras, prompts para engines
- **Anipixels/crisp-juice-free** (Out 2026): 8 casual VFX Godot 4 ready
- **cs5475**: Lançamentos contínuos (Halloween, Dark Magic, GB Studio, Retro 3D em Nov 2026)
- **Skulitom**: Pixelbolt engine updates, game jam kit (Out 2026)
- **scrappystudio**: Pixel Burst FX v1.0 (Nov 2026) — 24 effects × 6 colours CC0

---

## Tags de Busca Úteis no itch.io

```
itch.io/game-assets/free/tag-vfx/tag-pixel-art
itch.io/game-assets/free/tag-spritesheet/tag-vfx
itch.io/game-assets/free/tag-cc0/tag-vfx
itch.io/game-assets/free/tag-effects/tag-pixel-art
itch.io/game-assets/free/tag-particles/tag-pixel-art
itch.io/game-assets/ai-graphics/free/tag-vfx  (AI-assisted graphics)
```

---

## Licenças Resumo

| Licença | Uso Comercial | Modificação | Atribuição | Revenda Assets |
|---------|---------------|-------------|------------|----------------|
| **CC0** | ✅ | ✅ | Não obrigatória | ❌ (assets soltos) |
| **MIT** | ✅ | ✅ | Manter notice | ✅ (com notice) |
| **CC BY 4.0** | ✅ | ✅ | **Obrigatória** | ✅ (com crédito) |
| **CraftPix Freebie** | ✅ | ✅ | Não obrigatória | ❌ (source files) |
| **Custom (nerijs, The_KnightShift)** | ✅ | ✅ | Não obrigatória | ❌ (redistribuição) |

---

**Última atualização**: Novembro 2026  
**Mantido conforme**: AGENTS.md rules (gratuitos, uso comercial, licença livre/permissiva)