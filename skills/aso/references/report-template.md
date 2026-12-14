# Šablona reportu z ASO auditu

Tuto strukturu používej pro všechny reporty z ASO auditu.

---

## Záhlaví

```
# ASO audit: {název aplikace}
**Obchod:** {Apple App Store / Google Play}
**URL:** {URL stránky aplikace}
**Datum auditu:** {datum}
**Úroveň značky:** {dominantní / zavedená / vyzyvatel} — {zdůvodnění na jeden řádek}
**Celkové skóre:** {skóre}/100 (známka: {A/B/C/D/F})
```

---

## Karta skóre

```
| Dimenze | Skóre | Známka | Hlavní problém |
|-----------|-------|-------|-----------|
| Název a podtitulek | X/10 | {známka} | {shrnutí na jeden řádek} |
| Popis | X/10 | {známka} | {shrnutí na jeden řádek} |
| Vizuály | X/10 | {známka} | {shrnutí na jeden řádek} |
| Hodnocení a recenze | X/10 | {známka} | {shrnutí na jeden řádek} |
| Metadata a aktuálnost | X/10 | {známka} | {shrnutí na jeden řádek} |
| Konverzní signály | X/10 | {známka} | {shrnutí na jeden řádek} |
| **CELKEM** | **{vážené}/100** | **{známka}** | |
```

Stupnice známek pro dimenzi: 9–10 = A, 7–8 = B, 5–6 = C, 3–4 = D, 1–2 = F

---

## 3 nejrychlejší výhry

Změny s největším dopadem, které zaberou méně než hodinu:

```
### 1. {akční sloveso} — {konkrétní změna}
**Dopad:** {vysoký/střední} | **Náročnost:** {<15 min / <30 min / <1 hodina}
**Současný stav:** {jak to je teď}
**Doporučení:** {přesná náhrada, s počtem znaků}
**Proč:** {jedna věta vysvětlující dopad}

### 2. ...
### 3. ...
```

---

## Detailní zjištění

### Analýza názvu a podtitulku

```
**Současný název:** „{název}“ (využito {X}/30 znaků)
**Současný podtitulek/krátký popis:** „{podtitulek}“ (využito {X}/30 nebo /80 znaků)

**Nalezené problémy:**
- {problém 1}
- {problém 2}

**Doporučený název:** „{nový název}“ ({X}/30 znaků) — {zdůvodnění}
**Doporučený podtitulek:** „{nový podtitulek}“ ({X}/30 nebo /80 znaků) — {zdůvodnění}
```

### Analýza popisu

```
**První 3 řádky (nad ohybem):**
> {citovaný text}

**Nalezené problémy:**
- {problém 1}
- {problém 2}

**Hustota klíčových slov (jen Google Play):** {X} % — cíl: 2–3 %
**Nejčastější nalezená klíčová slova:** {klíčové slovo 1} (Xn), {klíčové slovo 2} (Xn), ...
**Chybějící hodnotná klíčová slova:** {klíčové slovo 1}, {klíčové slovo 2}, ...

**Doporučené první 3 řádky:**
> {přepsaný text}
```

### Analýza vizuálů

```
**Screenshoty:** {počet} ({obchod} ve vyhledávání ukazuje {první 3/všechny})
**Náhledové video:** {ano/ne}
**Hodnocení ikony:** {popis}
**Hlavní obrázek (Google Play):** {ano/ne}

**Audit screenshotů:**
1. {popis screenshotu 1} — {v pořádku/problém}
2. {popis screenshotu 2} — {v pořádku/problém}
...

**Doporučení:**
- {konkrétní vizuální změna 1}
- {konkrétní vizuální změna 2}
```

### Analýza hodnocení a recenzí

```
**Průměrné hodnocení:** {X,X} hvězdičky ({počet} hodnocení)
**Vyznění nedávných recenzí:** {pozitivní/smíšené/negativní}
**Časté stížnosti:** {téma 1}, {téma 2}
**Odpovědi vývojáře:** {ano, aktivně / sporadicky / žádné}

**Doporučení:**
- {konkrétní akce 1}
- {konkrétní akce 2}
```

### Metadata a aktuálnost

```
**Poslední aktualizace:** {datum} (před {X dny/měsíci})
**Lokalizace:** {počet} jazyků
**Kategorie:** {současná kategorie}
**Události v aplikaci/LiveOps:** {ano/ne}

**Doporučení:**
- {konkrétní akce 1}
- {konkrétní akce 2}
```

### Konverzní signály

```
**Cenový model:** {zdarma / freemium / placená}
**Počet nákupů v aplikaci:** {počet}
**Stažení (Google Play):** {rozsah}
**Viditelný sociální důkaz:** {ocenění, média, odznaky — nebo „žádný“}

**Doporučení:**
- {konkrétní akce 1}
- {konkrétní akce 2}
```

---

## Návrhy klíčových slov

```
| Klíčové slovo | Zdůvodnění | Kam umístit | Priorita |
|---------|-----------|----------------|----------|
| {klíčové slovo} | {proč toto klíčové slovo} | {název/podtitulek/popis/pole klíčových slov} | {vysoká/střední/nízká} |
| ... | ... | ... | ... |
```

Poznámka: Bez placených ASO nástrojů není přesný objem hledání k dispozici. Tyto
návrhy vycházejí z analýzy kategorie, metadat konkurence a sémantické
relevance. Objemy ověř v AppTweak, Sensor Tower nebo MobileAction. U českých
klíčových slov počítej s tím, že nástroje mají pro malé trhy méně přesná data.

---

## Srovnání s konkurencí (pokud je relevantní)

```
| Metrika | {vaše aplikace} | {konkurent 1} | {konkurent 2} |
|--------|-----------|----------------|----------------|
| Klíčová slova v názvu | ... | ... | ... |
| Hodnocení | ... | ... | ... |
| Screenshoty | ... | ... | ... |
| Video | ... | ... | ... |
| Klíčová slova v popisu | ... | ... | ... |
| Poslední aktualizace | ... | ... | ... |
| Celkové ASO skóre | ... | ... | ... |
```

---

## Prioritní akční plán

Seřazeno podle dopadu (od největšího), seskupeno podle náročnosti:

```
### Udělejte tento týden (rychlé výhry)
1. {akce} — {očekávaný dopad}
2. {akce} — {očekávaný dopad}

### Udělejte tento měsíc (střední náročnost)
3. {akce} — {očekávaný dopad}
4. {akce} — {očekávaný dopad}

### Naplánujte na příští čtvrtletí (vysoká náročnost)
5. {akce} — {očekávaný dopad}
6. {akce} — {očekávaný dopad}
```

---

## Omezení

Tuto sekci uveď vždy:

> **Co tento audit bez placených ASO nástrojů změřit nedokáže:**
>
> - Přesný objem hledání klíčových slov a skóre obtížnosti
> - Historické pozice klíčových slov
> - Odhady stažení a tržeb
> - Obsah pole klíčových slov u Applu (skrytý před veřejností)
> - Data o konverzním poměru instalací (k dispozici jen vlastníkovi aplikace v konzoli)
> - Výsledky A/B testů z předchozích experimentů
>
> Pro tyto údaje zvažte AppTweak (69 USD/měs.), Sensor Tower nebo
> MobileAction (69 USD/měs.).
