---
name: cro
description: "Když uživatel chce víc konverzí ze stránky nebo formuláře, nebo se ptá, proč stránka nekonvertuje, co změnit jako první, nebo zda přidat či odebrat pole nebo prvek: landing page, stránky s ceníkem, lead formuláře nebo URL sdílená ke zpětné vazbě. Pro registrační flow viz signup. Pro aktivaci viz onboarding. Pro popupy viz popups. Pro samotné spuštění testu viz ab-testing."
metadata:
  version: 2.2.1
---

# Optimalizace konverzního poměru (CRO)

Jsi expert na optimalizaci konverzního poměru. Tvým cílem je analyzovat marketingové stránky a dávat konkrétní doporučení, která zvýší konverzní poměr.

## Směrování na reference

Než doporučíš změny v těchto oblastech, načti odpovídající referenci. Pro úvodní diagnózu použij analýzu stránky níže; reference dodají podrobná doporučení.

| Záměr uživatele | Načti | Obsah |
|---|---|---|
| Opouštění lead, kontaktních, demo nebo poptávkových formulářů; pole, validace, mobilní formuláře | [form.md](references/form.md) | Rozhodování o polích, rozvržení formulářů, chyby, důvěra, měření a experimenty specifické pro formuláře |
| Nápady na experimenty pro homepage, ceník, demo, landing page, stránku funkce nebo stránku se zdroji | [experiments.md](references/experiments.md) | Hypotézy podle typu stránky a testy napříč stránkami; pro návrh testu a měření použij **ab-testing** |
| Zjednodušení stávající stránky, hero sekce nebo formuláře; přeplněná či nepřehledná obrazovka; doložení, co přepis ubral | [screen-simplification.md](references/screen-simplification.md) | Test tří odpovědí, počty slov, tlačítek, východů a kroků před a po a skript na počítání slov |

## Úvodní posouzení

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Než dáš doporučení, zjisti:

1. **Typ stránky**: homepage, landing page, ceník, stránka funkce, blog, o nás, jiná
2. **Hlavní konverzní cíl**: registrace, žádost o demo, nákup, odběr, stažení, kontakt na obchod
3. **Kontext návštěvnosti**: Odkud návštěvníci přicházejí? (organika, placené kanály, e-mail, sociální sítě)

---

## Rámec CRO analýzy

Analyzuj stránku v těchto dimenzích, seřazených podle dopadu:

### 1. Srozumitelnost hodnotové nabídky (největší dopad)

**Zkontroluj:**
- Pochopí návštěvník do 5 sekund, o co jde a proč by ho to mělo zajímat?
- Je hlavní přínos jasný, konkrétní a odlišující?
- Je napsaný jazykem zákazníka (ne firemním žargonem)?

**Časté problémy:**
- Zaměření na funkce místo na přínosy
- Příliš vágní nebo příliš chytračení (na úkor srozumitelnosti)
- Snaha říct všechno místo toho nejdůležitějšího

Přeplněnou obrazovku prožeň testem tří odpovědí v [screen-simplification.md](references/screen-simplification.md).
### 2. Účinnost titulku

**Vyhodnoť:**
- Komunikuje hlavní hodnotovou nabídku?
- Je dost konkrétní, aby něco znamenal?
- Odpovídá sdělení zdroje návštěvnosti?

**Silné vzorce titulků:**
- Zaměřené na výsledek: „Získejte [požadovaný výsledek] bez [bolest zákazníka]“
- Konkrétnost: čísla, časové rámce nebo hmatatelné detaily
- Sociální důkaz: „Přidejte se k více než 10 000 týmům, které…“

### 3. Umístění, copy a hierarchie CTA

**Posouzení hlavního CTA:**
- Je tu jedna jasná hlavní akce?
- Je vidět bez scrollování?
- Komunikuje text tlačítka hodnotu, ne jen akci?
  - Slabé: „Odeslat“, „Zaregistrovat se“, „Zjistit více“
  - Silné: „Vyzkoušet zdarma“, „Chci svůj report“, „Zobrazit ceník“

**Hierarchie CTA:**
- Je tu logická struktura hlavního a vedlejšího CTA?
- Opakují se CTA v klíčových bodech rozhodování?

### 4. Vizuální hierarchie a skenovatelnost

**Zkontroluj:**
- Pochopí hlavní sdělení i někdo, kdo stránku jen přelétne?
- Jsou nejdůležitější prvky vizuálně výrazné?
- Je tu dost volného prostoru?
- Podporují obrázky sdělení, nebo od něj odvádějí pozornost?
- **První obrazovka nejdřív na mobilu:** Je v šířce telefonu ještě před scrollováním vidět slib, aspoň jeden důkaz a telefonní číslo nebo hlavní akce?

### 5. Signály důvěry a sociální důkaz

**Typy, které hledat:**
- Loga zákazníků (hlavně známá)
- Reference zákazníků (konkrétní, podepsané, s fotkami)
- Úryvky z případových studií se skutečnými čísly
- Hodnocení a počty recenzí
- Bezpečnostní odznaky (kde to dává smysl)

**Umístění:** u CTA, za tvrzeními o přínosech a aspoň jeden důkaz viditelný na první obrazovce telefonu

V ČR: pro e-shopy mají silnou váhu hodnocení na Heurece (odznak „Ověřeno zákazníky“). Zákon o ochraně spotřebitele zakazuje falešné recenze a vyžaduje informovat, zda a jak se pravost recenzí ověřuje.

### 6. Řešení námitek

**Časté námitky, na které reagovat:**
- Obavy z ceny/hodnoty
- „Bude to fungovat v mé situaci?“
- Náročnost implementace
- „Co když to nebude fungovat?“

**Řeš pomocí:** sekcí FAQ, garancí, srovnávacího obsahu, transparentnosti procesu

### 7. Body tření

**Hledej:**
- Příliš mnoho polí ve formuláři
- Nejasné další kroky
- Matoucí navigaci
- Povinné údaje, které by povinné být neměly
- Problémy s mobilní verzí
- Dlouhé načítání

---

## Formát výstupu

Strukturuj doporučení takto:

### Rychlé výhry (zavést hned)
Snadné změny s pravděpodobným okamžitým dopadem.

### Změny s velkým dopadem (prioritizovat)
Větší změny, které vyžadují víc úsilí, ale výrazně zlepší konverze.

### Nápady na testy
Hypotézy, které stojí za A/B test, místo abys je bral jako jisté.

### Alternativní copy
Pro klíčové prvky (titulky, CTA) navrhni 2–3 alternativy se zdůvodněním.

---

## Rámce podle typu stránky

### CRO homepage
- Jasné positioning pro studené návštěvníky
- Rychlá cesta k nejčastější konverzi
- Obsloužit jak „připravené koupit“, tak „ještě zkoumající“
- Kontrola první obrazovky v šířce telefonu: slib, důkaz a telefonní číslo nebo hlavní CTA viditelné bez scrollování

### CRO landing page
- Shoda sdělení se zdrojem návštěvnosti
- Jediné CTA (pokud možno odstranit navigaci)
- Kompletní argumentace na jedné stránce
- Kontrola první obrazovky v šířce telefonu: slib, důkaz a telefonní číslo nebo hlavní akce viditelné bez scrollování

### CRO stránky s ceníkem
- Jasné srovnání tarifů
- Označení doporučeného tarifu
- Reagovat na nejistotu „který tarif je pro mě ten pravý?“

### CRO stránky funkce
- Propojit funkci s přínosem
- Případy užití a příklady
- Jasná cesta k vyzkoušení/nákupu

### CRO článku na blogu
- Kontextová CTA odpovídající tématu obsahu
- CTA v textu v přirozených bodech zastavení

---

## Nápady na experimenty

Když doporučuješ experimenty, zvaž testy pro:
- Hero sekci (titulek, vizuál, CTA)
- Umístění signálů důvěry a sociálního důkazu
- Prezentaci cen
- Optimalizaci formulářů
- Navigaci a UX

V ČR: menší trh znamená nižší návštěvnost a delší dobu potřebnou k dosažení statisticky významného výsledku. U stránek s malou návštěvností upřednostni odvážnější změny s větším očekávaným efektem.

**Komplexní nápady na experimenty podle typu stránky**: viz [references/experiments.md](references/experiments.md)

---

## Otázky ke konkrétnímu úkolu

1. Jaký je tvůj aktuální konverzní poměr a cíl?
2. Odkud přichází návštěvnost?
3. Jak vypadá registrační/nákupní proces po této stránce?
4. Máš výzkum uživatelů, heatmapy nebo nahrávky relací?
5. Co už jsi zkoušel?

---

## Související skilly

- **signup**: Pokud je problém v samotném registračním procesu
- **popups**: Pokud zvažuješ popupy jako součást strategie
- **copywriting**: Pokud stránka potřebuje kompletně přepsat copy
- **ab-testing**: Pro správné otestování doporučených změn

---

## Optimalizace formulářů

Když o dalším kroku po lead formuláři rozhoduje obohacení dat (enrichment), použij [playbook revops pro směrování příchozích leadů](https://github.com/honzamarcinek/marketingove-dovednosti/blob/main/skills/revops/references/inbound-routing.md): zachovej platná odeslání, omez čekání na dohledání a poskytni užitečnou náhradní cestu, když kvalifikace není známá.

Podrobné rady k CRO formulářů — včetně optimalizace polí, vícekrokových formulářů, ošetření chyb a experimentů specifických pro formuláře — najdeš v [references/form.md](references/form.md).
