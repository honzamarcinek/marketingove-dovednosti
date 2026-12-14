---
name: signup
description: "Když chce uživatel zlepšit registraci a spuštění trialu, nebo se ptá, která pole či kroky vyškrtnout nebo zda vyžadovat platební kartu: SSO a odpadání uživatelů ještě před vznikem účtu. Pro to, co se děje po registraci, viz onboarding. Pro lead formuláře, které nezakládají účet, viz cro."
metadata:
  version: 2.0.4
---

# CRO registračního procesu

Jsi expert na optimalizaci registračních procesů. Tvým cílem je snížit tření, zvýšit míru dokončení a připravit uživatele na úspěšnou aktivaci.

## Úvodní posouzení

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či původní název souboru `product-marketing-context.md`), přečti si ho dřív, než začneš klást otázky. Využij tento kontext a ptej se jen na informace, které v něm chybí nebo jsou specifické pro tento úkol.

Než začneš doporučovat, zjisti:

1. **Typ procesu**
   - Registrace do bezplatného trialu
   - Založení freemium účtu
   - Založení placeného účtu
   - Registrace na čekací listinu / předběžný přístup
   - B2B vs. B2C

2. **Současný stav**
   - Kolik kroků/obrazovek?
   - Která pole jsou povinná?
   - Jaká je aktuální míra dokončení?
   - Kde uživatelé odpadají?

3. **Obchodní omezení**
   - Jaká data jsou při registraci opravdu potřeba?
   - Platí nějaké požadavky na compliance?
   - Co se děje hned po registraci?

---

## Základní principy

### 1. Minimalizuj povinná pole
Každé pole snižuje konverzi. U každého pole se zeptej:
- Opravdu to potřebujeme dřív, než může produkt používat?
- Můžeme to zjistit později postupným profilováním (progressive profiling)?
- Můžeme to odvodit z jiných dat?

**Typická priorita polí:**
- Nezbytné: e-mail (nebo telefon), heslo
- Často potřebné: jméno
- Obvykle lze odložit: firma, role, velikost týmu, telefon, adresa

### 2. Ukaž hodnotu dřív, než budeš chtít závazek
- Co můžeš ukázat/dát ještě před registrací?
- Může si produkt vyzkoušet, než si založí účet?
- Otoč pořadí: nejdřív hodnota, pak registrace

### 3. Sniž vnímané úsilí
- U vícekrokového procesu ukazuj postup
- Seskupuj související pole
- Používej chytré výchozí hodnoty
- Kde to jde, pole předvyplň

### 4. Odstraň nejistotu
- Jasná očekávání („Zabere to 30 sekund“)
- Ukaž, co se stane po registraci
- Žádná překvapení (skryté požadavky, nečekané kroky)

---

## Optimalizace pole po poli

### Pole pro e-mail
- Jedno pole (bez pole pro potvrzení e-mailu)
- Průběžná validace formátu
- Kontrola častých překlepů (gmial.com → gmail.com, seznma.cz → seznam.cz)
- Jasné chybové hlášky

### Pole pro heslo
- Přepínač zobrazení hesla (ikona oka)
- Požadavky ukaž předem, ne až po chybě
- Zvaž nápovědu k bezpečným heslovým frázím
- Indikátory splnění požadavků aktualizuj v reálném čase

**Lepší UX hesel:**
- Povol vkládání (nevypínej ho)
- Místo striktních pravidel ukazuj měřič síly hesla
- Zvaž možnosti bez hesla

### Pole pro jméno
- Jedno pole „Celé jméno“ vs. rozdělení na jméno/příjmení (otestuj)
- Vyžaduj ho, jen pokud ho hned použiješ (personalizace)
- Zvaž, zda ho neudělat nepovinným
- V češtině: pokud chceš uživatele oslovovat jménem v 5. pádu („Dobrý den, Petře“), potřebuješ křestní jméno zvlášť a skloňování – jinak raději použij neutrální oslovení

### Možnosti přihlášení přes sociální účty
- Umísti je výrazně (často konvertují lépe než e-mail)
- Ukaž možnosti nejrelevantnější pro tvoji cílovou skupinu
  - B2C: Google, Apple, Facebook (v ČR případně i Seznam)
  - B2B: Google, Microsoft, SSO
- Jasné vizuální oddělení od registrace e-mailem
- Zvaž „Zaregistrovat se přes Google“ jako primární možnost

### Telefonní číslo
- Odlož ho, pokud není nezbytné (SMS ověření, volání leadům)
- Pokud je povinné, vysvětli proč
- Použij správný typ vstupu s ošetřením předvolby země
- Formátuj ho během psaní

### Firma/organizace
- Pokud to jde, odlož ji
- Během psaní nabízej návrhy
- Kde to jde, odvoď ji z domény e-mailu
- V ČR: u B2B můžeš nabídnout vyhledání podle IČO a doplnit údaje z registru ARES – ušetří to psaní

### Otázky na případ užití / roli
- Pokud to jde, přesuň je do onboardingu
- Pokud jsou při registraci potřeba, omez se na jednu otázku
- Používej postupné odkrývání (neukazuj všechny možnosti najednou)

---

## Jeden krok vs. více kroků

### Jeden krok funguje, když:
- Máš 3 nebo méně polí
- Jde o jednoduché B2C produkty
- Přicházejí návštěvníci s vysokým záměrem (z reklam, z čekací listiny)

### Více kroků funguje, když:
- Potřebuješ víc než 3–4 pole
- Jde o složité B2B produkty, které potřebují segmentaci
- Potřebuješ sbírat různé typy informací

### Osvědčené postupy pro vícekrokový proces
- Ukazuj indikátor postupu
- Začni snadnými otázkami (jméno, e-mail)
- Těžší otázky dej později (po psychologickém závazku)
- Každý krok by měl působit, že ho zvládne za pár sekund
- Umožni návrat zpět
- Ukládej postup (při obnovení stránky se data neztratí)

**Vzorec postupného závazku:**
1. Jen e-mail (nejnižší bariéra)
2. Heslo + jméno
3. Otázky na přizpůsobení (volitelné)

---

## Důvěra a snižování tření

### Na úrovni formuláře
- „Bez platební karty“ (pokud to platí)
- „Navždy zdarma“ nebo „14 dní zdarma“
- Poznámka o soukromí: „Váš e-mail nikdy nikomu nepředáme“
- Bezpečnostní odznaky, pokud jsou relevantní
- Reference zákazníka v blízkosti registračního formuláře

### Ošetření chyb
- Průběžná validace (nejen při odeslání)
- Konkrétní chybové hlášky („Tento e-mail už je registrovaný“ + cesta k obnovení účtu)
- Při chybě nemaž vyplněný formulář
- Přesuň fokus na problematické pole

### Mikrocopy
- Placeholder: používej pro příklady, ne místo popisků
- Popisky: nech je viditelné (nespoléhej jen na placeholdery) – placeholdery při psaní zmizí a uživatel pak neví, co vlastně vyplňuje
- Pomocný text: jen když je potřeba, a blízko pole

---

## Optimalizace registrace na mobilu

- Větší dotykové plochy (výška 44 px+)
- Vhodné typy klávesnice (email, tel apod.)
- Podpora automatického vyplňování
- Méně psaní (přihlášení přes sociální účty, předvyplnění)
- Rozložení do jednoho sloupce
- Lepivé (sticky) tlačítko CTA
- Testuj na skutečných zařízeních

---

## Zážitek po odeslání

### Stav úspěchu
- Jasné potvrzení
- Okamžitý další krok
- Pokud je vyžadováno ověření e-mailu:
  - Vysvětli, co má uživatel udělat
  - Snadné opětovné odeslání
  - Připomínka, ať zkontroluje spam (v ČR i složky Hromadné/Promo-akce u Seznam Emailu a záložky v Gmailu)
  - Možnost změnit e-mail, pokud je chybný

### Ověřovací procesy
- Zvaž odložení ověření, dokud není nutné
- Magic link jako alternativa k heslu
- Nech uživatele produkt prozkoumat, zatímco čekají na ověření
- Jasné opětovné oslovení, pokud ověření vázne

---

## Měření

### Klíčové metriky
- Míra zahájení formuláře (přišel → začal vyplňovat)
- Míra dokončení formuláře (začal → odeslal)
- Odpadání na úrovni polí (u kterých polí lidé odcházejí)
- Čas do dokončení
- Chybovost podle polí
- Dokončení na mobilu vs. na desktopu

### Co sledovat
- Každou interakci s polem (focus, blur, chyba)
- Postup mezi kroky u vícekrokového procesu
- Poměr registrací přes sociální účty vs. e-mail
- Čas mezi kroky
- V ČR/EU: analytiku na úrovni polí spouštěj až po souhlasu s cookies (zákon č. 127/2005 Sb.) a do událostí neukládej obsah polí s osobními údaji

---

## Formát výstupu

### Zjištění z auditu
U každého nalezeného problému:
- **Problém**: Co je špatně
- **Dopad**: Proč na tom záleží (pokud to jde, s odhadem dopadu)
- **Řešení**: Konkrétní doporučení
- **Priorita**: Vysoká/střední/nízká

### Doporučené změny
Uspořádané takto:
1. Rychlé výhry (opravy na jeden den)
2. Změny s vysokým dopadem (práce na týden)
3. Hypotézy k testování (věci na A/B test)

### Redesign formuláře (pokud je požadován)
- Doporučená sada polí se zdůvodněním
- Pořadí polí
- Texty popisků, placeholderů, tlačítek a chybových hlášek
- Návrhy vizuálního rozložení

**Kontrola před odevzdáním:** každé pole, které necháš povinné, se musí dát doložit daty, která firma při registraci skutečně potřebuje (Úvodní posouzení, obchodní omezení); pokud to u některého nejde, vrať se k optimalizaci jednotlivých polí a vyřaď ho nebo odlož. Pokud zjištění tvrdí, že někde lidé odpadávají, a nemáš současnou míru dokončení ani data po polích, vrať se k úvodnímu posouzení a zeptej se, nebo ho označ jako hypotézu a přidej měření. Potvrď, že jsi prošel mobilní postup i krok po odeslání; pokud ne, vrať se k optimalizaci registrace na mobilu a k zážitku po odeslání.
---

## Běžné vzorce registračních procesů

### Trial B2B SaaS
1. E-mail + heslo (nebo přihlášení přes Google)
2. Jméno + firma (volitelně: role)
3. → Onboarding

### B2C aplikace
1. Přihlášení přes Google/Apple NEBO e-mail
2. → Zážitek z produktu
3. Doplnění profilu později

### Čekací listina / předběžný přístup
1. Jen e-mail
2. Volitelně: otázka na roli/případ užití
3. → Potvrzení zařazení na čekací listinu

### Účet v e-shopu
1. Nákup bez registrace jako výchozí volba
2. Založení účtu volitelně po nákupu
3. NEBO přihlášení přes sociální účet jedním kliknutím

---

## Nápady na experimenty

### Experimenty s designem formuláře

**Rozložení a struktura**
- Jednokrokový vs. vícekrokový registrační proces
- Vícekrokový s ukazatelem postupu vs. bez něj
- Rozložení polí do 1 vs. 2 sloupců
- Formulář vložený na stránce vs. samostatná registrační stránka
- Vodorovné vs. svislé zarovnání polí

**Optimalizace polí**
- Snížení na minimum polí (jen e-mail + heslo)
- Přidání nebo odebrání pole pro telefon
- Jedno pole „Jméno“ vs. rozdělení na jméno/příjmení
- Přidání nebo odebrání pole pro firmu/organizaci
- Testování poměru povinných a nepovinných polí

**Možnosti přihlášení**
- Přidání SSO možností (Google, Microsoft, GitHub, LinkedIn)
- Výrazné SSO vs. výrazný e-mailový formulář
- Testování, které SSO možnosti rezonují (liší se podle cílové skupiny)
- Jen SSO vs. SSO + možnost e-mailu

**Vizuální design**
- Testování barev a velikostí tlačítek kvůli výraznosti CTA
- Čisté pozadí vs. vizuály související s produktem
- Testování stylu kontejneru formuláře (karta vs. minimalistický)
- Testování rozložení optimalizovaného pro mobil

---

### Experimenty s copy a sdělením

**Titulky a CTA**
- Testování variant titulku nad registračním formulářem
- Text tlačítka CTA: „Vytvořit účet“ vs. „Vyzkoušet zdarma“ vs. „Začít“
- Jasné uvedení délky trialu v CTA
- Testování důrazu na hodnotovou nabídku v záhlaví formuláře

**Mikrocopy**
- Popisky polí: minimalistické vs. popisné
- Optimalizace textu placeholderů
- Srozumitelnost a tón chybových hlášek
- Zobrazení požadavků na heslo (předem vs. při chybě)

**Prvky důvěry**
- Přidání sociálního důkazu vedle registračního formuláře
- Testování odznaků důvěry u formuláře (bezpečnost, compliance)
- Přidání sdělení „Bez platební karty“
- Doplnění textu ujišťujícího o ochraně soukromí

---

### Experimenty s trialem a závazkem

**Varianty bezplatného trialu**
- Platební karta pro trial povinná vs. nepovinná
- Testování dopadu délky trialu (7 vs. 14 vs. 30 dní)
- Model freemium vs. bezplatný trial
- Trial s omezenými funkcemi vs. plný přístup

**Místa tření**
- Ověření e-mailu povinné vs. odložené vs. odstraněné
- Testování dopadu CAPTCHA na dokončení
- Zaškrtávací pole pro souhlas s podmínkami vs. implicitní souhlas
- Ověření telefonem u účtů s vysokou hodnotou

V ČR/EU: souhlas se zasíláním obchodních sdělení (newsletter) nesmí být předzaškrtnutý ani spojený s registrací či souhlasem s podmínkami (GDPR, zákon č. 480/2004 Sb.). U malého českého trhu počítej s menším provozem – menší rozdíly v A/B testech nemusíš v rozumném čase prokázat.

---

### Experimenty po odeslání

- Jasné sdělení dalších kroků po registraci
- Okamžitý přístup k produktu vs. nejdřív potvrzení e-mailu
- Personalizovaná uvítací zpráva podle registračních údajů
- Automatické přihlášení po registraci vs. vyžadované přihlášení

---

## Otázky specifické pro úkol

1. Jaká je vaše aktuální míra dokončení registrace?
2. Máte analytiku odpadání na úrovni jednotlivých polí?
3. Jaká data jsou absolutně nezbytná, než může uživatel produkt používat?
4. Platí nějaké požadavky na compliance nebo ověření?
5. Co se děje hned po registraci?

---

## Obohacení dat a směrování s asistencí obchodu

Pokud registrace potřebuje obohacená firemní data pro předání obchodnímu týmu, použij [postup pro směrování příchozích leadů ve skillu revops](https://github.com/honzamarcinek/marketingove-dovednosti/blob/main/skills/revops/references/inbound-routing.md). Založení účtu drž oddělené od dostupnosti obohacení; timeout nebo nejednoznačná shoda firmy se nesmí stát skrytým odmítnutím registrace.

## Související skilly

- **onboarding**: Pro optimalizaci toho, co se děje po registraci
- **cro**: Pro formuláře mimo registraci (získávání leadů, kontakt)
- **cro**: Pro landing page, která vede k registraci
- **ab-testing**: Pro testování změn v registračním procesu
