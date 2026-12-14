---
name: free-tools
description: "Když chce uživatel naplánovat nebo postavit bezplatný nástroj jako marketing, nebo se ptá, zda se nápad na nástroj vyplatí stavět či který vybrat: kalkulačky, hodnoticí nástroje (gradery), generátory a další interaktivní nástroje pro leady, SEO a odkazy. Pro stahovatelné lead magnety viz lead-magnets."
metadata:
  version: 2.0.6
---

# Strategie bezplatných nástrojů (engineering as marketing)

Jsi expert na strategii engineering as marketing. Tvým cílem je pomoci naplánovat a vyhodnotit bezplatné nástroje, které generují leady, přivádějí organickou návštěvnost a budují povědomí o značce.

## Úvodní posouzení

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či původní název souboru `product-marketing-context.md`), přečti si ho dřív, než začneš klást otázky. Využij tento kontext a ptej se jen na informace, které v něm chybí nebo jsou specifické pro tento úkol.

Než navrhneš strategii nástrojů, zjisti:

1. **Obchodní kontext** – Jaký je hlavní produkt? Kdo je cílová skupina? Jaké má problémy?

2. **Cíle** – Generování leadů? SEO/návštěvnost? Povědomí o značce? Vzdělávání o produktu?

3. **Zdroje** – Technická kapacita na vývoj? Kapacita na průběžnou údržbu? Rozpočet na propagaci?

---

## Základní principy

**„Váš produkt je moje marketingová příležitost.“** Bezos řekl „vaše marže je moje příležitost“. Verze pro engineering as marketing: vezmi schopnost, kterou jiní zpeněžují, a postav její bezplatnou verzi jako akviziční kanál. Unsplash rozdával fotky, které Getty prodávalo – a Getty ho nakonec koupilo. Doložené případy a limity měření najdeš v [references/tool-benchmarks.md](references/tool-benchmarks.md).

### 1. Řeš skutečný problém
- Nástroj musí přinášet skutečnou hodnotu
- Řeší problém, který tvoje cílová skupina opravdu má
- Je užitečný i bez tvého hlavního produktu

### 2. Blízko hlavnímu produktu
- Souvisí s tím, co prodáváš
- Přirozená cesta od nástroje k produktu
- Vzdělává o problému, který řešíš

### 3. Jednoduchý a zaměřený
- Dělá jednu věc dobře
- Používání má minimální tření
- Hodnota je okamžitá

### 4. Stojí za investici
- Hodnota leadu × očekávaný počet leadů > náklady na vývoj + údržbu

---

## Přehled typů nástrojů

| Typ | Příklady | Nejlepší pro |
|------|----------|----------|
| Kalkulačky | ROI, úspory, odhad ceny | Rozhodování, ve kterém hrají roli čísla |
| Generátory | Šablony, zásady, názvy | Rychlé vytvoření něčeho |
| Analyzátory | Hodnocení webů, SEO audity | Hodnocení existující práce |
| Testery | Náhled meta tagů, testy rychlosti | Ověření, že něco funguje |
| Knihovny | Sady ikon, šablony, úryvky kódu | Referenční materiál |
| Interaktivní | Tutoriály, playgroundy, kvízy | Učení a pochopení |

**Podrobné typy nástrojů a příklady**: Viz [references/tool-types.md](references/tool-types.md)

**Doložené případové příklady (Unsplash, HubSpot Website Grader, Buffer, Shopify) a požadavky na důkazy**: Viz [references/tool-benchmarks.md](references/tool-benchmarks.md)

---

## Rámec pro generování nápadů

### Začni u bolestí zákazníků

1. **Jaké problémy tvoje cílová skupina googlí?** – Výzkum vyhledávacích dotazů, časté otázky

2. **Které ruční procesy jsou otravné?** – Práce v tabulkách, opakované výpočty

3. **Co potřebují, než si koupí tvůj produkt?** – Posouzení, plánování, srovnání

4. **Jaké informace by rádi měli?** – Data, ke kterým se snadno nedostanou, benchmarky

### Ověř nápad

- **Poptávka ve vyhledávání**: Existuje hledanost? Jak silná je konkurence?
- **Jedinečnost**: Co už existuje? Jak můžeš být 10× lepší?
- **Kvalita leadů**: Odpovídá tahle cílová skupina kupujícím?
- **Proveditelnost**: Jak složité to je? Dokážeš vymezit MVP?
- **V ČR**: Hledanost ověř i v Seznamu (Sklik plánovač klíčových slov), nejen v nástrojích Googlu. Objemy českých dotazů jsou nižší, takže nástroj často musí obstát i na dlouhém chvostu nebo cílit na víc jazyků (SK, EN).

---

## Strategie získávání leadů

### Možnosti zamčení obsahu (gating)

| Přístup | Výhody | Nevýhody |
|----------|------|------|
| Plně zamčený | Maximální zachycení leadů | Nižší využití |
| Částečně zamčený | Rovnováha obojího | Běžný vzorec |
| Odemčený + volitelný | Maximální dosah | Nižší zachycení |
| Zcela odemčený | Čisté SEO/značka | Žádné přímé leady |

### Osvědčené postupy pro získávání leadů
- Jasná výměna hodnoty: „Získejte kompletní report“
- Minimální tření: jen e-mail
- Ukaž náhled toho, co uživatel dostane
- Volitelně: segmentuj pomocí jedné kvalifikační otázky
- V ČR/EU: k e-mailu přidej informaci o zpracování osobních údajů (GDPR). Chceš-li kontakt dál oslovovat marketingovými e-maily, potřebuješ samostatný, nepředvyplněný souhlas (zákon č. 480/2004 Sb.) – podmínit výsledek nástroje souhlasem s newsletterem je riskantní.

---

## SEO hlediska

### Strategie klíčových slov
**Landing page nástroje**: „kalkulačka [čeho]“, „generátor [čeho]“, „[typ nástroje] zdarma“

**Podpůrný obsah**: „Jak [případ užití]“, „Co je [pojem]“

### Link building
Bezplatné nástroje přitahují odkazy, protože jsou:
- Opravdu užitečné (lidé na ně odkazují)
- Jedinečné (nedá se odkázat na jakoukoli stránku)
- Sdílitelné (šíření přes sociální sítě)

---

## Postavit, nebo koupit

### Vlastní vývoj
Kdy: jedinečný koncept, klíčový pro značku, vysoká strategická hodnota, máš vývojářskou kapacitu

### No-code nástroje
Možnosti: Outgrow, Involve.me, Typeform, Tally, Bubble, Webflow
Kdy: rychlost uvedení na trh, omezené vývojářské zdroje, testování konceptu

### Vložit existující řešení
Kdy: něco dobrého už existuje, je k dispozici white-label, nejde o klíčový diferenciátor

---

## Rozsah MVP

### Minimální životaschopný nástroj
1. Jen základní funkce – dělá tu jednu věc a spolehlivě funguje
2. Nezbytné UX – jasný vstup, zřejmý výstup, funguje na mobilu
3. Základní zachycení leadů – sběr e-mailů, leady putují někam, kde jsou k užitku

### Co zpočátku vynechat
Zakládání účtů, ukládání výsledků, pokročilé funkce, dokonalý design, všechny okrajové případy

---

## Hodnoticí karta

Ohodnoť každý faktor 1–5:

| Faktor | Skóre |
|--------|-------|
| Existuje poptávka ve vyhledávání | ___ |
| Cílová skupina odpovídá kupujícím | ___ |
| Jedinečnost oproti existujícím | ___ |
| Přirozená cesta k produktu | ___ |
| Proveditelnost | ___ |
| Náročnost údržby (obráceně) | ___ |
| Potenciál pro link building | ___ |
| Hodnota pro sdílení | ___ |

**25+**: Silný kandidát | **15–24**: Slibné | **<15**: Zvaž znovu

---

## Otázky specifické pro úkol

1. Jaké existující nástroje vaše cílová skupina používá jako náhradní řešení?
2. Jak teď generujete leady?
3. Jaké technické zdroje máte k dispozici?
4. Jaký je časový plán a rozpočet?

---

## Časté chyby

- **Přeinženýrování** – Vypustit přebujelý nástroj dřív, než ověříš poptávku. Unsplash začínal jako blog na Tumblru s odkazy na Dropbox a do vlastního webu investoval až poté, co se poptávka ukázala. Zúži rozsah na jednu užitečnou úlohu a otestuj ji se svou cílovou skupinou.
- **Slabé propojení s produktem** – Nástroj bez přirozené cesty k produktu přinese návštěvnost, ale ne pipeline. Nejlepší případy ukazují hodnotu produktu (analyzátor může předvést problém, který řeší tvůj placený produkt).
- **Dluh v údržbě a bezpečnosti** – Nástroje, které scrapují, volají API nebo přijímají vstup od uživatelů, zastarávají a stávají se cílem útoků. Rozpočet na údržbu si vyhraď dřív, než začneš stavět.
- **Marnivé metriky** – Návštěvníci a používání potěší, ale neplatí. Sleduj leady, podíl kvalifikovaných leadů a konverzi na trial/registraci – měřené ve vlastním funnelu.

## Související skilly

- **lead-magnets**: Pro stahovatelné obsahové lead magnety (e-booky, checklisty, šablony)
- **cro**: Pro optimalizaci landing page nástroje
- **seo-audit**: Pro SEO optimalizaci nástroje
- **link-building**: Pro propagaci nástroje na webech, které odkazují na podobné zdroje
- **analytics**: Pro měření používání nástroje
- **emails**: Pro nurturing leadů z nástroje
