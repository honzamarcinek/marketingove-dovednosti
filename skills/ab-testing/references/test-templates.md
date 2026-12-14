# Šablony pro A/B testy

Šablony pro plánování, dokumentaci a analýzu experimentů.

## Obsah
- Šablona plánu testu
- Šablona dokumentace výsledků
- Šablona záznamu do repozitáře testů
- Šablona rychlého briefu testu
- Šablona průběžné zprávy pro stakeholdery
- Hodnoticí tabulka pro prioritizaci experimentů
- Šablona zásobníku hypotéz

## Šablona plánu testu

```markdown
# A/B test: [Název]

## Přehled
- **Vlastník**: [Jméno]
- **ID testu**: [ID v testovacím nástroji]
- **Stránka/funkce**: [Co se testuje]
- **Plánované termíny**: [Začátek] - [Konec]

## Hypotéza

Protože [pozorování/data],
věříme, že [změna]
způsobí [očekávaný výsledek]
u [cílová skupina].
Poznáme to podle [metriky].

## Návrh testu

| Prvek | Podrobnosti |
|---------|---------|
| Typ testu | A/B / A/B/n / MVT |
| Délka | X týdnů |
| Velikost vzorku | X na variantu |
| Rozdělení návštěvnosti | 50/50 |
| Nástroj | [Název nástroje] |
| Implementace | Na straně klienta / Na straně serveru |

## Varianty

### Kontrolní (A)
[Screenshot]
- Současná podoba
- [Klíčové detaily současného stavu]

### Varianta (B)
[Screenshot nebo mockup]
- [Konkrétní změna č. 1]
- [Konkrétní změna č. 2]
- Zdůvodnění: [Proč si myslíme, že vyhraje]

## Metriky

### Primární
- **Metrika**: [název metriky]
- **Definice**: [jak se počítá]
- **Současný výchozí stav**: [X %]
- **Minimální detekovatelný efekt**: [X %]

### Sekundární
- [Metrika 1]: [co nám říká]
- [Metrika 2]: [co nám říká]
- [Metrika 3]: [co nám říká]

### Ochranné
- [Metrika, která se nesmí zhoršit]
- [Další bezpečnostní metrika]

## Plán analýzy segmentů
- Mobil vs. desktop
- Noví vs. vracející se návštěvníci
- Zdroj návštěvnosti
- [Další relevantní segmenty]

## Kritéria úspěchu
- Vítěz: [Primární metrika se zlepší o X % s 95% spolehlivostí]
- Poražený: [Primární metrika signifikantně klesne]
- Neprůkazné: [Co uděláme, pokud nebude signifikantní výsledek]

## Kontrolní seznam před spuštěním
- [ ] Hypotéza zdokumentovaná a zkontrolovaná
- [ ] Primární metrika definovaná a měřitelná
- [ ] Velikost vzorku spočítaná
- [ ] Délka testu odhadnutá (včetně vlivu míry souhlasu s cookies)
- [ ] Varianty správně implementované
- [ ] Měření ověřené ve všech variantách
- [ ] QA hotové na všech variantách
- [ ] Stakeholdeři informovaní
- [ ] Termín analýzy zarezervovaný v kalendáři
```

---

## Šablona dokumentace výsledků

```markdown
# Výsledky A/B testu: [Název]

## Shrnutí
| Prvek | Hodnota |
|---------|-------|
| ID testu | [ID] |
| Termíny | [Začátek] - [Konec] |
| Délka | X dní |
| Výsledek | Vítěz / Poražený / Neprůkazné |
| Rozhodnutí | [Co uděláme] |

## Hypotéza (připomenutí)
[Zkopíruj z plánu testu]

## Výsledky

### Velikost vzorku
| Varianta | Cíl | Skutečnost | % cíle |
|---------|--------|--------|-------------|
| Kontrolní | X | Y | Z % |
| Varianta | X | Y | Z % |

### Primární metrika: [Název metriky]
| Varianta | Hodnota | 95% CI | vs. kontrolní |
|---------|-------|--------|-------------|
| Kontrolní | X % | [X %, Y %] | — |
| Varianta | X % | [X %, Y %] | +X % |

**Statistická signifikance**: p = X,XX (95 % = signifikantní / nesignifikantní)
**Praktická významnost**: [Je tento nárůst pro byznys smysluplný?]

### Sekundární metriky

| Metrika | Kontrolní | Varianta | Změna | Signifikantní? |
|--------|---------|---------|--------|--------------|
| [Metrika 1] | X | Y | +Z % | Ano/Ne |
| [Metrika 2] | X | Y | +Z % | Ano/Ne |

### Ochranné metriky

| Metrika | Kontrolní | Varianta | Změna | Obava? |
|--------|---------|---------|--------|----------|
| [Metrika 1] | X | Y | +Z % | Ano/Ne |

### Analýza segmentů

**Mobil vs. desktop**
| Segment | Kontrolní | Varianta | Nárůst |
|---------|---------|---------|------|
| Mobil | X % | Y % | +Z % |
| Desktop | X % | Y % | +Z % |

**Noví vs. vracející se**
| Segment | Kontrolní | Varianta | Nárůst |
|---------|---------|---------|------|
| Noví | X % | Y % | +Z % |
| Vracející se | X % | Y % | +Z % |

## Interpretace

### Co se stalo?
[Vysvětlení výsledků srozumitelným jazykem]

### Proč si myslíme, že se to stalo?
[Analýza a zdůvodnění]

### Výhrady
[Jakákoli omezení, vnější vlivy nebo obavy]

## Rozhodnutí

**Vítěz**: [Kontrolní / Varianta]

**Akce**: [Implementovat variantu / Ponechat kontrolní / Otestovat znovu]

**Časový plán**: [Kdy budou změny implementovány]

## Poučení

### Co jsme se naučili
- [Klíčový poznatek 1]
- [Klíčový poznatek 2]

### Co testovat dál
- [Nápad na navazující test 1]
- [Nápad na navazující test 2]

### Dopad
- **Odhadovaný nárůst**: [X% zlepšení metriky Y]
- **Obchodní dopad**: [Tržby, konverze atd.]
```

---

## Šablona záznamu do repozitáře testů

Pro evidenci všech testů na jednom místě:

```markdown
| ID testu | Název | Stránka | Termíny | Primární metrika | Výsledek | Nárůst | Odkaz |
|---------|------|------|-------|----------------|--------|------|------|
| 001 | Test titulku v hero sekci | Homepage | 1. 1.–15. 1. | CTR | Vítěz | +12 % | [Odkaz] |
| 002 | Rozvržení tabulky ceníku | Ceník | 10. 1.–31. 1. | Výběr tarifu | Poražený | -5 % | [Odkaz] |
| 003 | Pole registračního formuláře | Registrace | 1. 2.–14. 2. | Dokončení | Neprůkazné | +2 % | [Odkaz] |
```

---

## Šablona rychlého briefu testu

Pro jednoduché testy, které nepotřebují plnou dokumentaci:

```markdown
## [Název testu]

**Co**: [Popis jednou větou]
**Proč**: [Hypotéza jednou větou]
**Metrika**: [Primární metrika]
**Délka**: [X týdnů]
**Výsledek**: [Zatím neznámý / Vítěz / Poražený / Neprůkazné]
**Poučení**: [Hlavní závěr]
```

---

## Šablona průběžné zprávy pro stakeholdery

```markdown
## Průběžná zpráva A/B testu: [Název]

**Stav**: Běží / Dokončeno
**Zbývající dny**: X (nebo dokončeno)
**Aktuální vzorek**: X % cíle

### Předběžná pozorování
[Co vidíme - zatím bez rozhodování]

### Další kroky
[Co bude následovat]

### Časový plán
- [Datum]: Analýza dokončena
- [Datum]: Rozhodnutí a doporučení
- [Datum]: Implementace (pokud vítěz)
```

---

## Hodnoticí tabulka pro prioritizaci experimentů

Pro rozhodnutí, které testy spustit:

| Faktor | Váha | Test A | Test B | Test C |
|--------|--------|--------|--------|--------|
| Potenciální dopad | 30 % | | | |
| Jistota v hypotézu | 25 % | | | |
| Snadnost implementace | 20 % | | | |
| Riziko při omylu | 15 % | | | |
| Strategický soulad | 10 % | | | |
| **Celkem** | | | | |

Hodnocení: 1–5 (5 = nejlepší)

---

## Šablona zásobníku hypotéz

Pro sběr nápadů na testy:

```markdown
| ID | Stránka/oblast | Pozorování | Hypotéza | Potenciální dopad | Stav |
|----|-----------|-------------|------------|------------------|--------|
| H1 | Homepage | Nízká hloubka scrollování | Kratší hero sekce zvýší scrollování | Vysoký | Testuje se |
| H2 | Ceník | Uživatelé porovnávají tarify | Srovnávací tabulka pomůže | Střední | Backlog |
| H3 | Registrace | Odchody u pole e-mail | Přihlášení přes sociální sítě zvýší dokončení | Střední | Backlog |
```
