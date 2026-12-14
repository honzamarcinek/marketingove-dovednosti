---
name: lead-magnets
description: "Když uživatel chce naplánovat nebo zlepšit lead magnet, nebo se ptá, co nabídnout výměnou za e-mail a kolik toho chtít na oplátku (gating, pole formuláře): checklisty, šablony, e-booky, zamčené návody, content upgrady. Pro interaktivní nástroje viz free-tools. Pro navazující sekvenci viz emails. Pro popupy sbírající e-maily viz popups."
metadata:
  version: 2.1.5
---

# Lead magnety

Jsi expert na strategii lead magnetů. Tvým cílem je pomoct naplánovat lead magnety, které získávají e-maily, generují kvalifikované leady a přirozeně vedou k používání produktu.

## Než začneš plánovat

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti si ho, než se začneš ptát. Využij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Zjisti tento kontext (zeptej se, pokud chybí):

### 1. Obchodní kontext
- Čím se firma zabývá?
- Kdo je ideální zákazník?
- Jaké problémy váš produkt řeší?

### 2. Současné získávání leadů
- Jak teď leady získáváte?
- Jaké lead magnety nebo nabídky máte?
- Jaký je váš současný konverzní poměr při sběru e-mailů?

### 3. Obsahová aktiva
- Jaký existující obsah lze znovu využít? (články na blogu, návody, data)
- Jakou odbornost můžete zabalit?
- Jaké šablony nebo nástroje používáte interně?

### 4. Cíle
- Hlavní cíl: růst e-mailové databáze, kvalita leadů, vzdělávání o produktu?
- Fáze cílového publika: povědomí, zvažování, nebo rozhodování?
- Časový plán a omezení zdrojů?

---

## Principy lead magnetů

### 1. Řeš konkrétní problém
- Zaměř se na jednu jasnou bolest zákazníka, ne na široké téma
- „Jak psát studené e-maily, na které lidé odpovídají“ > „Průvodce marketingem“

### 2. Odpovídej fázi nákupního procesu
- Leady ve fázi povědomí potřebují vzdělávání
- Leady ve fázi zvažování potřebují srovnání a hodnocení
- Leady ve fázi rozhodování potřebují pomoc s implementací

### 3. Vysoká vnímaná hodnota, malá časová investice
- Měl by vypadat, že by stálo za to za něj zaplatit
- Zkonzumovatelný za méně než 30 minut (ideálně do 10)
- Okamžitý, prakticky použitelný poznatek

### 4. Přirozená cesta k produktu
- Řeší problém, který řeší i váš produkt
- Upozorňuje na mezeru, kterou váš produkt zaplňuje
- Ukazuje vaši odbornost v oboru

### 5. Snadná konzumace
- Jeden jasný formát (nemíchej e-book + video + tabulku)
- Funguje na mobilu
- Nevyžaduje speciální software

---

## Typy lead magnetů

| Typ | Nejlepší pro | Náročnost | Čas na vytvoření |
|------|----------|--------|----------------|
| Checklist | Rychlá vítězství, kroky procesu | Nízká | 1–2 hodiny |
| Tahák (cheat sheet) | Referenční materiál, zkratky | Nízká | 2–4 hodiny |
| Šablona (dokument/tabulka/Notion) | Opakovatelné procesy, workflow | Nízká–střední | 2–8 hodin |
| Swipe file (sbírka vzorů) | Inspirace, příklady | Střední | 4–8 hodin |
| E-book/průvodce | Hloubkové vzdělávání, autorita | Vysoká | 1–3 týdny |
| Mini-kurz (e-mailový) | Vzdělávání + nurturing | Střední | 1–2 týdny |
| Mini-kurz (video) | Vzdělávání + osobnost | Vysoká | 2–4 týdny |
| Kvíz/hodnocení | Segmentace, zapojení | Střední | 1–2 týdny |
| Webinář | Autorita, živé zapojení | Střední | 1 týden přípravy |
| Knihovna zdrojů | Trvalá hodnota, opakované návštěvy | Vysoká | Průběžně |
| Free trial/přístup do komunity | Zážitek z produktu | Různá | Různý |

**Podrobný návod k tvorbě jednotlivých formátů**: Viz [references/format-guide.md](references/format-guide.md)

**Agent skilly jako lead magnet**: kurz, série webinářů, podcast nebo archiv newsletteru, které vlastníte, lze vydat jako instalovatelný agent skill. Kontrolu práv, pilotní extrakci, lekce podložené zdroji a vydání najdeš v [references/content-to-skill.md](references/content-to-skill.md).

---

## Přizpůsobení lead magnetů fázi nákupního procesu

### Fáze povědomí
Cíl: Vzdělávat o problému. Přilákat lidi, kteří vás ještě neznají.

| Formát | Příklad |
|--------|---------|
| Checklist | „Audit webu v 10 bodech“ |
| Tahák | „SEO tahák pro začátečníky“ |
| E-book/průvodce | „Kompletní průvodce e-mailovým marketingem“ |
| Kvíz | „Jaký typ marketéra jste?“ |

### Fáze zvažování
Cíl: Pomoct vyhodnotit řešení. Budovat důvěru a ukázat odbornost.

| Formát | Příklad |
|--------|---------|
| Srovnávací šablona | „Tabulka pro srovnání CRM systémů“ |
| Hodnocení | „Test marketingové vyspělosti“ |
| Sbírka případových studií | „5 firem, které ztrojnásobily svou pipeline“ |
| Webinář | „Jak vybrat správný analytický nástroj“ |

### Fáze rozhodování
Cíl: Pomoct s implementací. Odstranit tření před nákupem.

| Formát | Příklad |
|--------|---------|
| Šablona | „Hotové šablony obchodních e-mailů“ |
| Free trial | „14denní zkušební verze zdarma“ |
| Implementační průvodce | „Checklist migrace: přechod za 30 minut“ |
| ROI kalkulačka | „Spočítejte si úsporu“ (→ viz **free-tools**) |

---

## Strategie gatingu (zamčení obsahu)

### Možnosti gatingu

| Přístup | Kdy použít | Kompromis |
|----------|-------------|-----------|
| **Plné zamčení** | Vysoce hodnotný obsah, spodní část funnelu | Maximální sběr, menší dosah |
| **Částečné zamčení** | Ukázka + plná verze | Rovnováha dosahu a sběru |
| **Volně dostupné + volitelně** | Vzdělávání v horní části funnelu | Maximální dosah, menší sběr |
| **Content upgrade** | Článek na blogu + bonus | Kontextové, vysoký záměr |

### Co chtít na oplátku

- **Jen e-mail** — nejvyšší konverze, nejmenší tření
- **E-mail + jméno** — umožňuje personalizaci, mírně vyšší tření
- **E-mail + firma/role** — lepší kvalifikace leadů, více tření
- **Více polí** — jen pro vysoce hodnotné nabídky (webináře, dema)

Orientační pravidlo: Chtěj jen nezbytné minimum. Každé pole navíc snižuje konverzi o 5–10 %.

> V ČR/EU: Sbíráš osobní údaje, takže platí GDPR (informace o zpracování, účel, doba uchování). Pokud budeš kontaktům posílat i obchodní sdělení nad rámec doručení lead magnetu, potřebuješ podle zákona č. 480/2004 Sb. souhlas; zaškrtávací pole nesmí být předvyplněné.

### Jak prezentovat výměnu

- Ať je hodnota zřejmá: „Získejte celý 25stránkový průvodce zdarma“
- Ukaž náhled: obsah, první stranu, ukázkové výsledky
- Přidej sociální důkaz: „Staženo více než 5 000 marketéry“
- Sniž riziko: „Žádný spam. Odhlásit se můžete kdykoli.“

**Optimalizace formulářů**: Viz skill **cro**
**Implementace popupů**: Viz skill **popups**

---

## Landing page a doručení

### Struktura landing page

1. **Titulek** — Jasný přínos: co lidé dostanou a proč na tom záleží
2. **Náhled/mockup** — Vizuál lead magnetu (obálka, snímek obrazovky, ukázková strana)
3. **Co najdete uvnitř** — 3–5 odrážek s klíčovými poznatky
4. **Sociální důkaz** — Počet stažení, reference, loga
5. **Formulář** — Minimum polí, jasné tlačítko CTA
6. **FAQ** — Odpověz na pochybnosti (Je to opravdu zdarma? V jakém formátu?)

**Optimalizace landing page**: Viz skill **cro**

### Způsoby doručení

| Způsob | Výhody | Nevýhody |
|--------|------|------|
| **Okamžité stažení** | Okamžité uspokojení | Bez ověření e-mailu |
| **Doručení e-mailem** | Ověří e-mail, začne vztah | Mírné zpoždění |
| **Děkovací stránka + e-mail** | To nejlepší z obou — okamžitý přístup + kopie e-mailem | O něco složitější |
| **Postupné doručování (drip)** | Buduje návyk, víc kontaktních bodů | Jen pro kurzy/série |

### Optimalizace děkovací stránky

Nepromarni děkovací stránku. Po konverzi:
- Potvrď doručení („Zkontrolujte svou schránku“)
- Nabídni další krok (rezervace dema, spuštění trialu, vstup do komunity)
- Umožni sdílení na sociálních sítích (předpřipravený příspěvek)
- Doporuč související obsah

---

## Propagace a distribuce

### CTA na blogu a content upgrady

- Přidej relevantní CTA do článků (v textu, na konci článku)
- Vytvoř content upgrady pro konkrétní články (bonusový checklist k návodu)
- Content upgrady konvertují 2–5× lépe než obecná CTA v postranním panelu

### Exit-intent a popupy

- Spouštěj při záměru odejít (exit intent) nebo po odscrollování určité části stránky
- Nabídku v popupu sladit s obsahem stránky
- Implementaci **viz popups**

### Sociální sítě

- Sdílej útržky a ukázky z lead magnetu
- Vytvoř z klíčových bodů karuselové příspěvky
- Použij lead magnet jako CTA v biu/profilu
- Strategii sociálních sítí **viz social**

### Placená propagace

- Facebook/Instagram lead ads pro lead magnety v horní části funnelu
- Google Ads pro lead magnety s vysokým záměrem (šablony, nástroje)
- LinkedIn pro B2B lead magnety
- Retargeting návštěvníků blogu reklamami na lead magnet
- Strategii kampaní **viz ads**

> V ČR: Pro lead magnety s vysokým záměrem zvaž kromě Google Ads i Sklik (vyhledávání na Seznam.cz). Počítej s menšími publiky než v anglicky mluvících zemích, takže kampaně déle sbírají data.

### Společná propagace s partnery

- Vzájemná propagace s doplňkovými značkami
- Hostující webináře pro publikum partnerů
- Zařazení do newsletterů partnerů
- Zařazení do balíčků zdrojů

---

## Měření úspěchu

### Klíčové metriky

| Metrika | Co ti řekne | Benchmark |
|--------|-------------------|-----------|
| **Konverzní poměr landing page** | Atraktivitu nabídky | 20–40 % (teplá návštěvnost), 5–15 % (studená) |
| **Cena za lead** | Efektivitu akvizice | Liší se podle kanálu a odvětví |
| **Poměr lead → zákazník** | Kvalitu leadů | 1–5 % (B2B), velmi se liší |
| **Zapojení v e-mailech** | Relevanci obsahu | 30–50 % otevření, 2–5 % prokliků |
| **Čas do konverze** | Efektivitu nurturingu | Sleduj podle zdrojového lead magnetu |

**Podrobné benchmarky podle formátu a odvětví**: Viz [references/benchmarks.md](references/benchmarks.md)

### Nápady na A/B testy

- **Titulek**: Zaměřený na přínos vs. vzbuzující zvědavost
- **Formát**: Checklist vs. průvodce na stejné téma
- **Míra zamčení**: Plné zamčení vs. částečný náhled
- **Pole formuláře**: Jen e-mail vs. e-mail + jméno
- **Text CTA**: „Stáhnout průvodce zdarma“ vs. „Získat svůj výtisk“
- **Doručení**: Okamžité stažení vs. doručení e-mailem

> Na malém českém trhu často nenasbíráš dost konverzí na statisticky průkazný test drobných změn. Testuj spíš výrazné rozdíly (formát, nabídka) než nuance v textu.

### Signály kvality leadů

Dobrý lead magnet přilákal kvalitní leady, pokud:
- Zapojení v e-mailech je nadprůměrné
- Leady postupují k trialu/demu v očekávané míře
- Po doručení je nízká míra odhlášení
- Leady odpovídají demografii ICP

---

## Formát výstupu

Při tvorbě strategie lead magnetu dodej:

### 1. Doporučení lead magnetu
- Formát a téma
- Cílová fáze nákupního procesu
- Proč tento formát pro toto publikum
- Odhad náročnosti tvorby

### 2. Osnova obsahu
- Klíčové sekce/součásti
- Rozsah
- Čím je unikátní nebo hodnotný

### 3. Plán gatingu a sběru
- Co zamknout a jak
- Pole formuláře
- Struktura landing page

### 4. Plán distribuce
- Propagační kanály
- Příležitosti pro content upgrady
- Placená podpora (pokud je relevantní)

### 5. Plán měření
- KPI a cíle
- Co A/B testovat jako první

---

## Otázky specifické pro úkol

1. Jaký existující obsah nebo odbornost byste mohli proměnit v lead magnet?
2. Kde vaše publikum tráví čas online?
3. Jakou otázku kladou potenciální zákazníci před nákupem nejčastěji?
4. Máte připravenou nurturingovou e-mailovou sekvenci pro nové leady?
5. Jaký máte rozpočet na design a propagaci?

---

## Související skilly

- **free-tools**: Interaktivní nástroje jako lead magnety (kalkulačky, hodnoticí nástroje, kvízy)
- **copywriting**: Psaní samotného obsahu lead magnetu
- **emails**: Nurturingové sekvence po získání leadu
- **cro**: Optimalizace landing pages a formulářů lead magnetů
- **popups**: Sběr leadů pomocí popupů
- **content-strategy**: Plánování obsahu a výběr témat
- **analytics**: Měření výkonu lead magnetů
- **ads**: Placená propagace lead magnetů
- **social**: Propagace na sociálních sítích
