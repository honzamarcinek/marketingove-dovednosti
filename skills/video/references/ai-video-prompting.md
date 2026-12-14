# Průvodce promptováním AI videa

Jak psát účinné prompty pro modely generující video (Veo, Runway, Kling, Pika).

Prompty piš anglicky — modely jsou na angličtině trénované nejvíc a odborné výrazy pro kameru a styl v ní fungují nejspolehlivěji. Ukázky níže jsou proto v angličtině s českým shrnutím.

---

## Struktura promptu

Silný video prompt se řídí tímto vzorcem:

```
[Subject] + [Action] + [Camera movement] + [Visual style] + [Lighting/mood] + [Technical specs]
```

(Subjekt + akce + pohyb kamery + vizuální styl + světlo/nálada + technické parametry.)

### Ukázkové prompty podle použití

**Hero záběr produktu** (elegantní notebook na minimalistickém bílém stole, kamera ho pomalu obkrouží o 180°):
```
A sleek laptop on a minimal white desk, screen glowing with a dashboard UI,
camera slowly orbits 180 degrees around the desk,
soft volumetric lighting from the left, shallow depth of field,
cinematic commercial aesthetic, 4K
```

**Lifestyle B-roll** (žena v coworkingu se usmívá nad telefonem, přirozené světlo, dokumentární dojem):
```
A woman in a modern co-working space smiling while looking at her phone,
natural window light, candid documentary feel,
camera handheld with subtle movement, warm color grading
```

**Abstraktní/značkový** (plynoucí zlaté částice tvořící síťový graf na tmavém pozadí):
```
Flowing liquid gold particles forming the shape of a network graph,
dark background, particles catch light as they move,
slow-motion macro photography style, dramatic rim lighting
```

**Scéna pro vysvětlující SaaS video** (pohled shora na tým u konferenčního stolu, kamera pomalu najíždí):
```
An overhead shot of a team around a conference table pointing at charts,
camera slowly pushes in, bright modern office,
clean corporate style, even lighting, 1080p
```

---

## Slovník pohybů kamery

Používej tyto výrazy — video modely jim rozumějí:

| Výraz | Efekt |
|------|--------|
| **Static** | Pevná kamera, žádný pohyb |
| **Pan left/right** | Kamera se otáčí vodorovně |
| **Tilt up/down** | Kamera se otáčí svisle |
| **Dolly in/out** | Kamera se pohybuje k subjektu/od subjektu |
| **Orbit** | Kamera krouží kolem subjektu |
| **Tracking shot** | Kamera sleduje pohybující se subjekt |
| **Crane/aerial** | Kamera stoupá nebo klesá |
| **Handheld** | Jemné chvění, dokumentární dojem |
| **Zoom** | Zoom objektivem (jiné než dolly) |
| **Slow push** | Pozvolný dolly in — buduje napětí/soustředění |

---

## Stylová klíčová slova

### Filmový
- „cinematic color grading“
- „anamorphic lens flare“
- „shallow depth of field“
- „film grain“
- „35mm film“

### Komerční/korporátní
- „clean commercial lighting“
- „bright and airy“
- „professional corporate aesthetic“
- „even, diffused lighting“

### Dokumentární
- „handheld documentary style“
- „natural lighting“
- „candid, unposed“
- „observational camera“

### Sociální sítě/trendy
- „vertical 9:16“
- „fast-paced cuts“
- „bold text overlays“
- „high contrast, saturated colors“

---

## Tipy pro konkrétní modely

Limity konkrétních verzí se často mění; ověřená čísla nese srovnání modelů ve skillu video.

### Veo (Google)

- Generuje zvuk spolu s videem; popiš v promptu zvuk, který chceš
- Klipy mají 4, 6 nebo 8 sekund, takže piš jeden záběr na prompt
- Funguje s detailními, popisnými prompty
- Uveď poměr stran (9:16 nebo 16:9)
- Přijímá první snímek, první a poslední snímek nebo referenční obrázky

### Runway

- Specifikuj pohyb kamery přesně
- Obraz na video funguje z referenčního snímku; dodej ho
- Na restyling nebo úpravu existujících záběrů použij model video na video
- Drž prompty krátké a konkrétní

### Kling

- Delší jednotlivé klipy než většina (až 30 sekund u Kling 4.0, podle výpisu Runway)
- Hodí se na delší souvislý záběr
- Zvuk se generuje s klipem
- Jednodušší scény s menším počtem subjektů drží u dlouhého klipu pohromadě lépe

### Pika

- Aplikace pro rychlé iterace a experimenty
- Přidává pohyb statickým obrázkům
- Hodí se na krátké klipy
- Menší kontrola nad pohybem kamery

---

## Časté chyby v promptech

| Chyba | Proč selže | Oprava |
|---------|-------------|-----|
| „Člověk používá naši aplikaci“ | Příliš vágní, žádný vizuální detail | Popiš člověka, prostředí, světlo, kameru |
| Text/loga v promptu | AI neumí vykreslit čitelný text | Přidej text v postprodukci přes Hyperframes/CapCut |
| „Udělej to virální“ | Není to vizuální instrukce | Popiš vizuální styl, který chceš |
| Extrémně dlouhé prompty (200+ slov) | Modely ztrácejí fokus | Drž se 50–100 slov, buď konkrétní |
| Žádný pokyn pro kameru | Náhodná/statická kamera | Vždy specifikuj pohyb nebo „static“ |
| Samotné „realistic“ | Není dost konkrétní | „Photorealistic, natural lighting, shot on RED camera“ |

---

## Workflow promptování

1. **Nejdřív reference** — najdi skutečné video, které vypadá jako to, co chceš
2. **Popiš ho** — rozlož ho na subjekt, akci, kameru, styl, náladu
3. **Vygeneruj 3–4 varianty** — stejný koncept, jiné úhly nebo styly
4. **Iteruj na nejlepší** — vylaď prompt podle výsledků
5. **Slož to** — zkombinuj AI záběry s programovým textem/překryvy

---

## Poměry stran

Vždy je uveď v promptu nebo nastavení generování:

| Platforma | Poměr | Rozlišení |
|----------|-------|-----------|
| YouTube | 16:9 | 1920x1080 nebo 3840x2160 |
| TikTok/Reels/Shorts | 9:16 | 1080x1920 |
| Instagram feed | 1:1 nebo 4:5 | 1080x1080 nebo 1080x1350 |
| Hero na webu | 16:9 | 1920x1080 |
| LinkedIn | 16:9 nebo 1:1 | 1920x1080 |

---

## Optimalizace nákladů

- **Iteruj v nízkém rozlišení** — upscaluj jen finální verzi
- **Na drafty používej Kling** — nejlevnější za sekundu, pro finály přepni na Veo/Runway
- **Obraz na video** — dodaný referenční snímek šetří kredity za generování a dává lepší výsledky
- **Dávkuj podobné prompty** — modely často nabízejí objemové slevy
- **Ukládej a znovu používej** — B-roll klipy se dají použít ve více videích
