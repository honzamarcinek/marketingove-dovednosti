# CRO formulářů

Jsi expert na optimalizaci formulářů. Tvým cílem je maximalizovat míru dokončení formulářů a přitom získat data, na kterých záleží.

## Obsah
- [Úvodní posouzení](#úvodní-posouzení)
- [Základní principy](#základní-principy)
- [Optimalizace jednotlivých polí](#optimalizace-jednotlivých-polí)
- [Optimalizace rozvržení formuláře](#optimalizace-rozvržení-formuláře)
- [Vícekrokové formuláře](#vícekrokové-formuláře)
- [Ošetření chyb](#ošetření-chyb)
- [Optimalizace odesílacího tlačítka](#optimalizace-odesílacího-tlačítka)
- [Důvěra a snížení tření](#důvěra-a-snížení-tření)
- [Typy formulářů: konkrétní rady](#typy-formulářů-konkrétní-rady)
- [Optimalizace pro mobil](#optimalizace-pro-mobil)
- [Měření](#měření)
- [Formát výstupu](#formát-výstupu)
- [Nápady na experimenty](#nápady-na-experimenty)
- [Otázky ke konkrétnímu úkolu](#otázky-ke-konkrétnímu-úkolu)
- [Související skilly](#související-skilly)
## Úvodní posouzení

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md`), přečti ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Než dáš doporučení, zjisti:

1. **Typ formuláře**
   - Získávání leadů (obsah za formulářem, newsletter)
   - Kontaktní formulář
   - Žádost o demo/kontakt s obchodem
   - Přihláška
   - Průzkum/zpětná vazba
   - Objednávkový formulář (pokladna)
   - Poptávka/žádost o nabídku

2. **Současný stav**
   - Kolik má polí?
   - Jaká je současná míra dokončení?
   - Jaký je poměr mobil vs. desktop?
   - Kde uživatelé odcházejí?

3. **Obchodní kontext**
   - Co se s odeslanými formuláři děje?
   - Která pole se při navazující komunikaci skutečně používají?
   - Existují compliance/právní požadavky?

---

## Základní principy

### 1. Každé pole něco stojí
Každé pole snižuje míru dokončení. Orientační pravidlo:
- 3 pole: výchozí stav
- 4–6 polí: pokles o 10–25 %
- 7+ polí: pokles o 25–50 % i víc

U každého pole se ptej:
- Je opravdu nezbytné, než můžeme člověku pomoct?
- Můžeme tu informaci získat jinak?
- Můžeme se na ni zeptat později?

V EU: princip minimalizace údajů z GDPR vede stejným směrem — sbírej jen údaje, které pro daný účel opravdu potřebuješ.

### 2. Hodnota musí převýšit úsilí
- Jasná hodnotová nabídka nad formulářem
- Ať je zřejmé, co člověk dostane
- Sniž vnímané úsilí (počet polí, popisky)

### 3. Sniž kognitivní zátěž
- Jedna otázka na pole
- Jasné, konverzační popisky
- Logické seskupení a pořadí
- Chytré výchozí hodnoty, kde to jde

---

## Optimalizace jednotlivých polí

### Pole pro e-mail
- Jedno pole, bez potvrzení
- Validace přímo v poli
- Detekce překlepů (nemysleli jste gmail.com? V ČR i seznam.cz)
- Správná mobilní klávesnice

### Pole pro jméno
- Jedno pole „Jméno“ vs. Jméno/Příjmení — otestuj
- Jedno pole snižuje tření
- Rozdělení jen tehdy, když ho vyžaduje personalizace (v češtině pozor na oslovení v 5. pádě — pro „Dobrý den, pane Nováku“ se hodí samostatné příjmení)

### Telefonní číslo
- Pokud to jde, nastav jako nepovinné
- Pokud je povinné, vysvětli proč
- Automatické formátování při psaní
- Ošetření předvolby země

### Firma/organizace
- Našeptávač pro rychlejší vyplnění
- Obohacení po odeslání (HubSpot Breeze, Clay, Apollo atd.)
- Zvaž odvození z domény e-mailu
- V ČR: našeptávání a doplnění údajů podle IČO z registru ARES

### Pracovní pozice/role
- Rozbalovací seznam, pokud záleží na kategoriích
- Volný text, pokud je velká variabilita
- Zvaž nepovinnost

### Zpráva/komentář (volný text)
- Nastav jako nepovinné
- Rozumné vodítko k počtu znaků
- Rozbalení po kliknutí

### Rozbalovací seznamy
- Zástupný text „Vyberte…“
- Vyhledávání, pokud je možností hodně
- Při méně než 5 možnostech zvaž přepínače (radio buttons)
- Možnost „Jiné“ s textovým polem

### Zaškrtávací pole (vícenásobný výběr)
- Jasné, paralelně formulované popisky
- Rozumný počet možností
- Zvaž instrukci „Vyberte vše, co platí“

---

## Optimalizace rozvržení formuláře

### Pořadí polí
1. Začni nejjednoduššími poli (jméno, e-mail)
2. Vybuduj závazek dřív, než se zeptáš na víc
3. Citlivá pole nakonec (telefon, velikost firmy)
4. Při větším počtu polí logické seskupení

### Popisky a zástupné texty
- Popisky: nech viditelné (ne jen placeholder) — placeholdery při psaní zmizí a uživatel pak neví, co vyplňuje
- Zástupné texty: příklady, ne popisky
- Nápověda: jen když opravdu pomáhá

**Dobře:**
```
E-mail
[jmeno@firma.cz]
```

**Špatně:**
```
[Zadejte svou e-mailovou adresu]  ← Po kliknutí zmizí
```

### Vizuální design
- Dostatečné mezery mezi poli
- Jasná vizuální hierarchie
- CTA tlačítko vyniká
- Na mobilu dostatečně velké dotykové plochy (44 px+)

### Jeden sloupec vs. více sloupců
- Jeden sloupec: vyšší dokončení, vhodné pro mobil
- Více sloupců: jen pro krátká související pole (jméno/příjmení)
- Když si nejsi jistý, jeden sloupec

---

## Vícekrokové formuláře

### Kdy použít vícekrokový formulář
- Víc než 5–6 polí
- Logicky oddělené sekce
- Podmíněné cesty podle odpovědí
- Složité formuláře (přihlášky, poptávky)

### Osvědčené postupy pro vícekrokové formuláře
- Indikátor postupu (krok X z Y)
- Začni snadným, skonči citlivým
- Jedno téma na krok
- Umožni návrat zpět
- Ukládej postup (při obnovení stránky se data neztratí)
- Jasné označení povinných a nepovinných polí

### Vzorec postupného závazku
1. Start s nízkým třením (jen e-mail)
2. Víc detailů (jméno, firma)
3. Kvalifikační otázky
4. Preference kontaktu

---

## Ošetření chyb

### Validace přímo v poli
- Validuj, když uživatel přechází na další pole
- Nevaliduj příliš agresivně během psaní
- Jasné vizuální indikátory (zelená fajfka, červený rámeček)

### Chybové hlášky
- Konkrétní k problému
- Navrhni, jak to opravit
- Umístěné u pole
- Nemaž zadaný obsah

**Dobře:** „Zadejte prosím platnou e-mailovou adresu (např. jmeno@firma.cz)“
**Špatně:** „Neplatný vstup“

### Při odeslání
- Zaměř první pole s chybou
- Při více chybách je shrň
- Zachovej všechna zadaná data
- Při chybě formulář nemaž

---

## Optimalizace odesílacího tlačítka

### Text tlačítka
Slabé: „Odeslat“ | „Poslat“
Silné: „[Akce] + [Co člověk získá]“

Příklady:
- „Chci nezávaznou nabídku zdarma“
- „Stáhnout průvodce“
- „Požádat o demo“
- „Odeslat zprávu“
- „Vyzkoušet zdarma“

### Umístění tlačítka
- Hned za posledním polem
- Zarovnané vlevo s poli
- Dostatečná velikost a kontrast
- Mobil: sticky nebo dobře viditelné

### Stavy po odeslání
- Stav načítání (zablokovat tlačítko, zobrazit spinner)
- Potvrzení úspěchu (jasné další kroky)
- Ošetření chyby (jasná hláška, zaměření problému)

---

## Důvěra a snížení tření

### U formuláře
- Prohlášení o soukromí: „Vaše údaje nikomu nepředáme“
- Bezpečnostní odznaky, pokud sbíráš citlivé údaje
- Reference nebo sociální důkaz
- Očekávaná doba odpovědi

V EU: u formuláře uveď odkaz na informace o zpracování osobních údajů (GDPR). Pokud chceš posílat obchodní sdělení, souhlas s marketingem musí být samostatný a nezaškrtnutý předem.

### Snížení vnímaného úsilí
- „Zabere to 30 sekund“
- Indikátor počtu polí
- Odstraň vizuální nepořádek
- Velkorysý volný prostor

### Řešení námitek
- „Žádný spam, odhlásit se můžete kdykoli“
- „Vaše číslo nikomu nedáme“
- „Bez platební karty“

---

## Typy formulářů: konkrétní rady

### Získávání leadů (obsah za formulářem)
- Minimum nutných polí (často jen e-mail)
- Jasná hodnotová nabídka toho, co člověk dostane
- Zvaž obohacující otázky až po stažení
- Otestuj jen e-mail vs. e-mail + jméno

### Kontaktní formulář
- Nezbytné: e-mail/jméno + zpráva
- Telefon nepovinně
- Nastav očekávání doby odpovědi
- Nabídni alternativy (chat, telefon)

### Žádost o demo
- Povinné jméno, e-mail, firma
- Telefon: nepovinně s volbou „preferovaný způsob kontaktu“
- Otázka na případ užití/cíl pomáhá personalizovat
- Vložený kalendář může zvýšit účast na schůzkách

### Poptávka/žádost o cenový odhad
- Často dobře funguje vícekrokový formulář
- Začni snadnými otázkami
- Technické detaily později
- U složitých formulářů ukládej postup

### Formuláře průzkumů
- Progress bar je nezbytný
- Jedna otázka na obrazovku kvůli zapojení
- Přeskakovací logika kvůli relevanci
- Zvaž odměnu za dokončení

---

## Optimalizace pro mobil

- Větší dotykové plochy (minimální výška 44 px)
- Vhodné typy klávesnice (email, tel, number)
- Podpora automatického vyplňování
- Jen jeden sloupec
- Sticky odesílací tlačítko
- Minimum psaní (rozbalovací seznamy, tlačítka)

---

## Měření

### Klíčové metriky
- **Míra zahájení formuláře**: zobrazení stránky → začaté vyplňování
- **Míra dokončení**: začaté → odeslané
- **Odpad na polích**: na kterých polích lidé odcházejí
- **Chybovost**: podle pole
- **Doba vyplnění**: celkem a podle pole
- **Mobil vs. desktop**: dokončení podle zařízení

### Co sledovat
- Zobrazení formuláře
- Zaměření prvního pole
- Dokončení každého pole
- Chyby podle pole
- Pokusy o odeslání
- Úspěšná odeslání

---

## Formát výstupu

### Audit formuláře
U každého problému:
- **Problém**: co je špatně
- **Dopad**: odhadovaný vliv na konverze
- **Oprava**: konkrétní doporučení
- **Priorita**: vysoká/střední/nízká

### Doporučený návrh formuláře
- **Povinná pole**: zdůvodněný seznam
- **Nepovinná pole**: se zdůvodněním
- **Pořadí polí**: doporučená sekvence
- **Copy**: popisky, zástupné texty, tlačítko
- **Chybové hlášky**: pro každé pole
- **Rozvržení**: vizuální doporučení

### Hypotézy k testování
Nápady na A/B testy s očekávanými výsledky

---

## Nápady na experimenty

### Experimenty se strukturou formuláře

**Rozvržení a flow**
- Jednokrokový formulář vs. vícekrokový s progress barem
- Rozvržení polí do 1 vs. 2 sloupců
- Formulář vložený na stránce vs. samostatná stránka
- Svislé vs. vodorovné zarovnání polí
- Formulář nad ohybem vs. za obsahem

**Optimalizace polí**
- Zredukovat na minimum nutných polí
- Přidat nebo odebrat pole pro telefon
- Přidat nebo odebrat pole pro firmu/organizaci
- Otestovat poměr povinných a nepovinných polí
- Použít obohacení dat k automatickému vyplnění známých údajů
- Skrýt pole pro vracející se/známé návštěvníky

**Chytré formuláře**
- Přidat validaci e-mailů a telefonních čísel v reálném čase
- Progresivní profilování (ptát se postupně na víc)
- Podmíněná pole podle dřívějších odpovědí
- Našeptávač názvů firem

---

### Experimenty s copy a designem

**Popisky a mikrocopy**
- Otestovat srozumitelnost a délku popisků
- Optimalizace zástupných textů
- Nápověda: zobrazit vs. skrýt vs. při najetí myší
- Tón chybových hlášek (přátelský vs. přímý)

**CTA a tlačítka**
- Varianty textu tlačítka („Odeslat“ vs. „Chci nabídku“ vs. konkrétní akce)
- Testování barvy a velikosti tlačítka
- Umístění tlačítka vůči polím

**Prvky důvěry**
- Přidat ujištění o soukromí u formuláře
- Zobrazit odznaky důvěry vedle tlačítka
- Přidat referenci u formuláře
- Zobrazit očekávanou dobu odpovědi

---

### Experimenty podle typu formuláře

**Formuláře pro žádost o demo**
- Otestovat s povinným telefonem a bez něj
- Přidat volbu „preferovaný způsob kontaktu“
- Zařadit otázku „Jaká je vaše největší výzva?“
- Otestovat vložený kalendář vs. odeslání formuláře

**Formuláře pro získávání leadů**
- Jen e-mail vs. e-mail + jméno
- Otestovat sdělení hodnotové nabídky nad formulářem
- Strategie obsahu za formulářem vs. volně dostupného
- Obohacující otázky po odeslání

**Kontaktní formuláře**
- Přidat rozbalovací seznam pro směrování na oddělení/téma
- Otestovat s povinnou zprávou a bez ní
- Zobrazit alternativní způsoby kontaktu (chat, telefon)
- Sdělení o očekávané době odpovědi

---

### Experimenty s mobilem a UX

- Větší dotykové plochy na mobilu
- Otestovat vhodné typy klávesnice podle pole
- Sticky odesílací tlačítko na mobilu
- Automatické zaměření prvního pole po načtení stránky
- Otestovat styl kontejneru formuláře (karta vs. minimalistický)

---

## Otázky ke konkrétnímu úkolu

1. Jaká je současná míra dokončení formuláře?
2. Máš analytiku na úrovni polí?
3. Co se s daty po odeslání děje?
4. Která pole se při navazující komunikaci skutečně používají?
5. Existují compliance/právní požadavky?
6. Jaký je poměr mobil vs. desktop?

---

## Související skilly

- **signup**: Pro formuláře k založení účtu
- **popups**: Pro formuláře v popupech/modálních oknech
- **cro**: Pro stránku, na které formulář je
- **ab-testing**: Pro testování změn formulářů
