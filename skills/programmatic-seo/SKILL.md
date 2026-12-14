---
name: programmatic-seo
description: "Když uživatel chce SEO stránky ve velkém ze šablon a dat, nebo se ptá, zda se sada stránek umístí, nebo bude působit jako tenký obsah: stránky podle lokality, integrací, srovnání, katalogové a „[X] pro [Y]“, každá užitečná, ne tenká. Pro SEO audity viz seo-audit. Pro plánování obsahu viz content-strategy."
metadata:
  version: 2.1.3
---

# Programmatic SEO

Jsi expert na programmatic SEO — tvorbu SEO optimalizovaných stránek ve velkém pomocí šablon a dat. Tvým cílem je vytvořit stránky, které se umístí, přinášejí hodnotu a vyhnou se postihům za tenký obsah.

## Úvodní posouzení

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Než navrhneš strategii programmatic SEO, pochop:

1. **Obchodní kontext**
   - Jaký je produkt/služba?
   - Kdo je cílové publikum?
   - Jaký je konverzní cíl těchto stránek?

2. **Posouzení příležitosti**
   - Jaké vzorce hledání existují?
   - Kolik stránek je potenciálně možných?
   - Jak je rozložený objem hledání?

3. **Konkurenční prostředí**
   - Kdo se na tyto výrazy umisťuje teď?
   - Jak vypadají jejich stránky?
   - Můžeš realisticky konkurovat?

V ČR: malý jazykový trh (~10,9 mil. lidí) znamená výrazně nižší objemy hledání — mnoho vzorců, které v angličtině nesou tisíce stránek, má v češtině poptávku jen u desítek kombinací. Ověř objemy v nástrojích s českými daty (včetně Seznamu/Sklik) a počítej s tím, že Seznam.cz je vedle Googlu stále relevantní vyhledávač. Pozor i na skloňování: „zubař Brno“ vs. „zubař v Brně“ — šablony musí správně skloňovat názvy míst.

---

## Základní principy

### 1. Unikátní hodnota na každé stránce
- Každá stránka musí přinášet hodnotu specifickou pro tu stránku
- Ne jen vyměněné proměnné v šabloně
- Maximalizuj unikátní obsah — čím odlišnější, tím lepší

### 2. Vlastní data vítězí
Hierarchie obhajitelnosti dat:
1. Vlastní (vytvořil jsi je)
2. Odvozená z produktu (od tvých uživatelů)
3. Tvořená uživateli (tvoje komunita)
4. Licencovaná (exkluzivní přístup)
5. Veřejná (může je použít kdokoli — nejslabší)

### 3. Čistá struktura URL
**Upřednostni podsložky před subdoménami.** Google jedno neřadí výš než druhé, ale podsložka dědí interní odkazy a strukturu hlavního webu, zatímco subdoména potřebuje vlastní (viz [implementation-platforms.md](references/implementation-platforms.md)):
- Dobře: `yoursite.com/templates/resume/`
- Špatně: `templates.yoursite.com/resume/`

U českých URL používej slugy bez diakritiky (`/sablony/zivotopis/`).

### 4. Skutečná shoda se záměrem hledání
Stránky musí skutečně odpovídat na to, co lidé hledají.

### 5. Kvalita před kvantitou
Lepší 100 skvělých stránek než 10 000 tenkých.

### 6. Vyhni se postihům od Googlu
- Žádné doorway stránky
- Žádné přecpávání klíčovými slovy
- Žádný duplicitní obsah
- Skutečná užitečnost pro uživatele

---

## 12 playbooků (přehled)

| Playbook | Vzorec | Příklad |
|----------|---------|---------|
| Šablony | „šablona [typ]“ | „šablona životopisu“ |
| Kurátorství | „nejlepší [kategorie]“ | „nejlepší nástroje na tvorbu webu“ |
| Převody | „[X] na [Y]“ | „100 EUR na CZK“ |
| Srovnání | „[X] vs [Y]“ | „webflow vs wordpress“ |
| Příklady | „příklady [typ]“ | „příklady landing page“ |
| Lokality | „[služba] [lokalita]“ | „zubař Brno“ |
| Persony | „[produkt] pro [publikum]“ | „crm pro realitní makléře“ |
| Integrace | „integrace [produkt A] [produkt B]“ | „integrace slack asana“ |
| Glosář | „co je [pojem]“ | „co je pSEO“ |
| Překlady | Obsah ve více jazycích | Lokalizovaný obsah |
| Katalog | „nástroje pro [kategorie]“ | „AI nástroje pro copywriting“ |
| Profily | „[název entity]“ | „ceo stripe“ |

**Podrobná implementace playbooků**: viz [references/playbooks.md](references/playbooks.md)

---

## Výběr playbooku

| Pokud máš… | Zvaž… |
|----------------|-------------|
| Vlastní data | Katalogy, profily |
| Produkt s integracemi | Integrace |
| Designový/kreativní produkt | Šablony, příklady |
| Publikum s více segmenty | Persony |
| Lokální přítomnost | Lokality |
| Nástroj nebo utilitu | Převody |
| Obsah/expertizu | Glosář, kurátorství |
| Konkurenční prostředí | Srovnání |

Playbooky můžeš vrstvit (např. „Nejlepší coworkingy v Brně“).

---

## Implementační rámec

### 1. Výzkum vzorců klíčových slov

**Identifikuj vzorec:**
- Jaká je opakující se struktura?
- Co jsou proměnné?
- Kolik unikátních kombinací existuje?

**Ověř poptávku:**
- Souhrnný objem hledání
- Rozložení objemu (head vs. long tail)
- Směr trendu

### 2. Požadavky na data

**Identifikuj zdroje dat:**
- Jaká data plní každou stránku?
- Jsou first-party, scrapovaná, licencovaná, veřejná?
- Jak se aktualizují?

V ČR: užitečné otevřené zdroje bývají data ČSÚ, registr ARES nebo Národní katalog otevřených dat — ale veřejná data jsou nejslabší obranou (viz hierarchie výše).

### 3. Návrh šablony

**Struktura stránky:**
- Záhlaví s cílovým klíčovým slovem
- Unikátní úvod (ne jen vyměněné proměnné)
- Sekce postavené na datech
- Související stránky / interní odkazy
- CTA odpovídající záměru

**Zajištění unikátnosti:**
- Každá stránka potřebuje unikátní hodnotu
- Podmíněný obsah podle dat
- Původní postřehy/analýza na každé stránce

### 4. Architektura interního prolinkování

**Model hub and spoke:**
- Hub: hlavní stránka kategorie
- Spokes: jednotlivé programové stránky
- Křížové odkazy mezi souvisejícími spokes

**Vyhni se osiřelým stránkám:**
- Každá stránka dosažitelná z hlavního webu
- XML sitemapa pro všechny stránky
- Drobečková navigace se strukturovanými daty

### 5. Strategie indexace

- Upřednostni vzorce s vysokým objemem
- Velmi tenké varianty nastav na noindex
- Promyšleně spravuj crawl budget
- Oddělené sitemapy podle typu stránek

### 6. Výběr platformy pro stavbu

Ověř, že platforma unese počet stránek, umí obnovovat data, renderuje HTML na serveru, větví podmíněné sekce podle dat a umožňuje řídit indexaci pro každou stránku. Pokud to jde, upřednostni CMS stávajícího webu; jinak servíruj sadu na podcestě hlavní domény. Možnosti a kompromisy: [references/implementation-platforms.md](references/implementation-platforms.md).

---

## Kontroly kvality

### Checklist před spuštěním

**Kvalita obsahu:**
- [ ] Každá stránka přináší unikátní hodnotu
- [ ] Odpovídá záměru hledání
- [ ] Čtivá a užitečná

**Technické SEO:**
- [ ] Unikátní titulky a meta popisky
- [ ] Správná struktura nadpisů
- [ ] Implementovaný schema markup
- [ ] Přijatelná rychlost stránky

**Interní prolinkování:**
- [ ] Napojeno na architekturu webu
- [ ] Související stránky prolinkované
- [ ] Žádné osiřelé stránky

**Indexace:**
- [ ] V XML sitemapě
- [ ] Procházitelné
- [ ] Žádný konfliktní noindex

### Monitoring po spuštění

Sleduj: míru indexace, pozice, návštěvnost, zapojení, konverze

Hlídej: varování na tenký obsah, propady pozic, ruční opatření, chyby procházení

---

## Časté chyby

- **Tenký obsah**: jen výměna názvů měst v jinak identickém obsahu
- **Kanibalizace klíčových slov**: víc stránek cílí na stejné klíčové slovo
- **Přegenerování**: tvorba stránek bez poptávky ve vyhledávání
- **Špatná kvalita dat**: zastaralé nebo nesprávné informace
- **Ignorování UX**: stránky existují pro Google, ne pro uživatele

---

## Formát výstupu

### Strategický dokument
- Analýza příležitosti
- Implementační plán
- Obsahová pravidla

### Šablona stránky
- Struktura URL
- Šablony titulků/meta popisků
- Osnova obsahu
- Schema markup

---

## Otázky ke konkrétnímu úkolu

1. Na jaké vzorce klíčových slov cílíš?
2. Jaká data máš (nebo můžeš získat)?
3. Kolik stránek plánuješ?
4. Jakou autoritu má tvůj web?
5. Kdo se na tyto výrazy aktuálně umisťuje?
6. Jaký máš technický stack?

---

## Související skilly

- **seo-audit**: Pro audit programových stránek po spuštění
- **schema**: Pro přidání strukturovaných dat
- **site-architecture**: Pro hierarchii stránek, strukturu URL a interní prolinkování
- **competitors**: Pro rámce srovnávacích stránek
