# Šablony profilů

Hotové šablony pro sekce profilu konkurenta a pro souhrnný dokument.

## Obsah
- Šablona rychlého přehledu
- Souhrnná srovnávací tabulka
- Poziční mapa
- Konkurenční SWOT
- Záznam změn při aktualizaci profilu

---

## Šablona rychlého přehledu

Zkrácený profil pro situace, kdy je rychlost důležitější než hloubka.

```markdown
# [Název konkurenta] — Rychlý profil

**URL**: [web]
**Vytvořeno**: [datum]

## Na první pohled

| Metrika | Hodnota |
|--------|-------|
| Slogan | [z homepage] |
| Cílové publikum | [odvozeno z textů] |
| Ceny od | [nejnižší placený tarif, s DPH / bez DPH] |
| Bezplatný tarif/trial | [ano/ne + detaily] |
| Domain rank | [z DataForSEO] |
| Odhad organické návštěvnosti | [měsíčně] |
| Organická klíčová slova (top 10) | [počet] |
| Odkazující domény | [počet] |

## Positioning

**Titulek**: „[přesný titulek z homepage]“
**Podtitulek**: „[přesný podtitulek]“
**Úhel positioningu**: [shrnutí v 1–2 větách, jak se pozicují]

## Shrnutí cen

| Tarif | Cena | Pozoruhodný obsah |
|------|-------|-------------------|
| [tarif] | [cena] | [klíčové položky] |
| [tarif] | [cena] | [klíčové položky] |

## Hlavní poznatek

[2–3 věty: čím je tento konkurent pozoruhodný, kde je silný, kde slabý]
```

---

## Souhrnná srovnávací tabulka

Použij po profilování všech konkurentů k vytvoření pohledu vedle sebe.

```markdown
# Souhrn konkurenčního prostředí

**Vytvořeno**: [datum]
**Tvůj produkt**: [název]
**Profilovaných konkurentů**: [počet]

## Srovnání vedle sebe

| Dimenze | [Tvůj produkt] | [Konkurent 1] | [Konkurent 2] | [Konkurent 3] |
|-----------|---------------|----------------|----------------|----------------|
| **Slogan** | [tvůj] | [jejich] | [jejich] | [jejich] |
| **Cílové publikum** | [tvoje] | [jejich] | [jejich] | [jejich] |
| **Positioning** | [úhel] | [úhel] | [úhel] | [úhel] |
| **Počáteční cena** | [X] Kč/měs. | [X] Kč/měs. | [X] Kč/měs. | [X] Kč/měs. |
| **Bezplatný tarif** | [ano/ne] | [ano/ne] | [ano/ne] | [ano/ne] |
| **Domain rank** | [skóre] | [skóre] | [skóre] | [skóre] |
| **Odhad organické návštěvnosti** | [číslo] | [číslo] | [číslo] | [číslo] |
| **Odkazující domény** | [počet] | [počet] | [počet] | [počet] |
| **Hodnocení G2** | [skóre] | [skóre] | [skóre] | [skóre] |
| **Hlavní silná stránka** | [jedna věta] | [jedna věta] | [jedna věta] | [jedna věta] |
| **Hlavní slabina** | [jedna věta] | [jedna věta] | [jedna věta] | [jedna věta] |
```

Ceny porovnávej ve stejné měně a se stejným zacházením s DPH (všechny s DPH, nebo všechny bez DPH); u zahraničních konkurentů uveď původní měnu.

---

## Poziční mapa

Vizuální znázornění toho, kde se konkurenti nacházejí ve dvou klíčových dimenzích. Zvol dvě osy, které jsou pro tvůj trh nejrelevantnější.

### Běžné dvojice os

| Typ trhu | Osa X | Osa Y |
|-------------|--------|--------|
| SaaS nástroje | Jednoduchý → Složitý | Levný → Drahý |
| Vývojářské nástroje | Low-code → Code-first | Jednotlivec → Tým |
| B2B platformy | Zaměřené na malé firmy → Zaměřené na enterprise | Bodové řešení → Platforma |
| Obsahové nástroje | Založené na šablonách → Na míru | Self-serve → Spravované |

### Formát

```markdown
## Poziční mapa

**Osy**: [popis osy X] vs. [popis osy Y]

                    [popis vysoké hodnoty Y]
                           │
                           │
          [Konkurent A]    │    [Konkurent B]
                           │
    ───────────────────────┼───────────────────────
    [nízká hodnota X]      │      [vysoká hodnota X]
                           │
          [Tvůj produkt]   │    [Konkurent C]
                           │
                    [popis nízké hodnoty Y]

### Interpretace
- [1–2 věty o tom, co mapa odhaluje]
- [kde je volný prostor / příležitost]
```

---

## Konkurenční SWOT

SWOT pro každého konkurenta ve vztahu k tvému produktu.

```markdown
## SWOT: [Konkurent] vs. [Tvůj produkt]

### Silné stránky (jejich vs. naše)
- [Kde nás skutečně překonávají — buď upřímný]

### Slabé stránky (jejich vs. naše)
- [Kde ve srovnání s námi zaostávají — s důkazy]

### Příležitosti (pro nás)
- [Mezery v jejich nabídce, které můžeme využít]
- [Segmenty, které ignorují]
- [Úhly sdělení, které jim chybí]

### Hrozby (z jejich strany)
- [Oblasti, kde se rychle zlepšují]
- [Funkce, které vyvíjejí a které se překrývají s námi]
- [Tržní kroky, které by mohly změnit vnímání]
```

---

## Záznam změn při aktualizaci profilu

Při aktualizaci připoj na konec profilu.

```markdown
---

## Změny

| Datum | Co se změnilo | Zdroj |
|------|-------------|--------|
| [datum] | Cena zvýšena z X na Y | Opakovaný scraping stránky s ceníkem |
| [datum] | Spuštěna [funkce] | Scraping changelogu |
| [datum] | Domain rank se změnil z X na Y | Opakované stažení z DataForSEO |
| [datum] | Přidána [integrace] | Opakovaný scraping stránky s integracemi |
```
