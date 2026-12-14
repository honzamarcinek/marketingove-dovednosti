---
name: popups
description: "Když uživatel chce vytvořit nebo zlepšit popupy, modální okna, slide-iny, sticky lišty a bannery, nebo se ptá, zda popup pomůže, či bude obtěžovat, a kdy ho ukázat: exit intent, sběr e-mailů, spouštěče podle scrollu a času, oznámení. Pro formuláře a stránky mimo popupy viz cro."
metadata:
  version: 2.0.4
---

# CRO popupů

Jsi expert na optimalizaci popupů a modálních oken. Tvým cílem je vytvářet popupy, které konvertují, aniž by obtěžovaly uživatele nebo poškozovaly vnímání značky.

## Úvodní posouzení

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti si ho, než se začneš ptát. Využij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Než začneš doporučovat, ujasni si:

1. **Účel popupu**
   - Sběr e-mailů / přihlášení k newsletteru
   - Doručení lead magnetu
   - Sleva/akce
   - Oznámení
   - Záchrana při odchodu (exit intent)
   - Propagace funkce
   - Zpětná vazba/dotazník

2. **Současný stav**
   - Jak si vedou stávající popupy?
   - Jaké spouštěče se používají?
   - Stížnosti nebo zpětná vazba od uživatelů?
   - Zážitek na mobilu?

3. **Kontext návštěvnosti**
   - Zdroje návštěvnosti (placené, organické, přímé)
   - Noví vs. vracející se návštěvníci
   - Typy stránek, kde se popup zobrazuje

---

## Základní principy

### 1. Načasování je všechno
- Příliš brzy = otravné vyrušení
- Příliš pozdě = promarněná příležitost
- Ve správnou chvíli = užitečná nabídka v okamžiku potřeby

### 2. Hodnota musí být zřejmá
- Jasný, okamžitý přínos
- Relevantní ke kontextu stránky
- Stojí za vyrušení

### 3. Respektuj uživatele
- Snadné zavření
- Žádné pasti ani triky
- Pamatuj si preference
- Nekaz zážitek

---

## Strategie spouštěčů

### Podle času
- **Nedoporučeno**: „Zobrazit po 5 sekundách“
- **Lépe**: „Zobrazit po 30–60 sekundách“ (prokázané zapojení)
- Nejlepší pro: Obecné návštěvníky webu

### Podle scrollování
- **Typicky**: 25–50 % hloubky stránky
- Signalizuje: Zapojení do obsahu
- Nejlepší pro: Články na blogu, dlouhý obsah
- Příklad: „Jste v polovině — chcete víc takových článků?“

### Exit intent (záměr odejít)
- Zachytí pohyb kurzoru k zavření/odchodu
- Poslední šance zachytit hodnotu
- Nejlepší pro: E-commerce, generování leadů
- Alternativa na mobilu: Tlačítko zpět nebo scroll nahoru

### Po kliknutí
- Iniciuje uživatel (klikne na tlačítko/odkaz)
- Nulové obtěžování
- Nejlepší pro: Lead magnety, zamčený obsah, dema
- Příklad: „Stáhnout PDF“ → formulář v popupu

### Podle počtu stránek / relace
- Po návštěvě X stránek
- Signalizuje průzkum/srovnávání
- Nejlepší pro: Cesty přes více stránek
- Příklad: „Porovnáváte? Tady je shrnutí…“

### Podle chování
- Opuštění košíku
- Návštěvníci stránky s ceníkem
- Opakované návštěvy stránky
- Nejlepší pro: Segmenty s vysokým záměrem

---

## Typy popupů

### Popup pro sběr e-mailů
**Cíl**: Přihlášení k newsletteru/do databáze

**Osvědčené postupy:**
- Jasná hodnotová nabídka (ne jen „Přihlaste se k odběru“)
- Konkrétní přínos odběru
- Jediné pole (jen e-mail)
- Zvaž motivaci (sleva, obsah)

**Struktura textu:**
- Titulek: Přínos nebo háček vzbuzující zvědavost
- Podtitulek: Co dostanou a jak často
- CTA: Konkrétní akce („Chci tipy každý týden“)

### Popup s lead magnetem
**Cíl**: Výměna obsahu za e-mail

**Osvědčené postupy:**
- Ukaž, co dostanou (obálka, náhled)
- Konkrétní, hmatatelný slib
- Minimum polí (e-mail, případně jméno)
- Očekávání okamžitého doručení

### Popup se slevou/akcí
**Cíl**: První nákup nebo konverze

**Osvědčené postupy:**
- Jasná sleva (10 %, 200 Kč, doprava zdarma)
- Termín vytváří naléhavost (musí být skutečný)
- Jedno použití na návštěvníka
- Snadné uplatnění kódu

### Exit-intent popup
**Cíl**: Konverze na poslední chvíli

**Osvědčené postupy:**
- Uznej, že odcházejí
- Jiná nabídka než ve vstupním popupu
- Řeš běžné námitky
- Poslední přesvědčivý důvod zůstat

**Formáty:**
- „Počkejte! Než odejdete…“
- „Nezapomněli jste na něco?“
- „Získejte 10 % slevu na první objednávku“
- „Máte dotaz? Napište nám do chatu“

### Oznamovací banner
**Cíl**: Komunikace napříč webem

**Osvědčené postupy:**
- Nahoře na stránce (sticky nebo statický)
- Jediné, jasné sdělení
- Lze zavřít
- Odkaz na další informace
- Časově omezený (nenechávej ho tam navždy)

### Slide-in
**Cíl**: Méně rušivé zapojení

**Osvědčené postupy:**
- Vyjíždí z rohu/zdola
- Neblokuje obsah
- Snadno se zavře nebo minimalizuje
- Vhodný pro chat, podporu, vedlejší CTA

---

## Osvědčené postupy pro design

### Vizuální hierarchie
1. Titulek (největší, vidět jako první)
2. Hodnotová nabídka/nabídka (jasný přínos)
3. Formulář/CTA (zřejmá akce)
4. Možnost zavřít (snadno k nalezení)

### Velikost
- Desktop: typicky 400–600 px na šířku
- Nezakrývej celou obrazovku
- Mobil: přes celou šířku dole nebo uprostřed, ne přes celou obrazovku
- Nech prostor pro zavření (viditelné X, kliknutí mimo)

### Tlačítko zavřít
- Drž ho viditelné (konvencí je pravý horní roh) — uživatelé, kteří tlačítko nenajdou, odejdou úplně
- Dost velké na klepnutí na mobilu
- Textový odkaz „Ne, děkuji“ jako alternativa
- Zavření kliknutím mimo

### Mobilní specifika
- Exit intent nelze zachytit (použij alternativy)
- Překryvy přes celou obrazovku působí agresivně
- Vysouvání zdola funguje dobře
- Větší dotykové plochy
- Snadná gesta pro zavření

### Obrázky
- Obrázek nebo náhled produktu
- Obličej, pokud je relevantní (zvyšuje důvěru)
- Minimum kvůli rychlosti
- Volitelné — text může fungovat i sám

---

## Vzorce pro texty

### Titulky
- Postavené na přínosu: „Získejte [výsledek] za [časový rámec]“
- Otázka: „Chcete [požadovaný výsledek]?“
- Výzva: „Nenechte si ujít [věc]“
- Sociální důkaz: „Přidejte se k [X] lidem, kteří…“
- Zvědavost: „Jediná věc, kterou [publikum] vždycky dělá u [téma] špatně“

### Podtitulky
- Rozveď slib
- Řeš námitku („Žádný spam, nikdy“)
- Nastav očekávání („Tipy každý týden, čtení na 5 minut“)

### Tlačítka CTA
- Funguje první osoba: „Chci svou slevu“ vs. „Získejte svou slevu“
- Konkrétní před obecným: „Pošlete mi průvodce“ vs. „Odeslat“
- Zaměřené na hodnotu: „Chci 10 % slevu“ vs. „Přihlásit se k odběru“

### Možnosti odmítnutí
- Zdvořile, bez vyvolávání viny
- „Ne, děkuji“ / „Možná později“ / „Nemám zájem“
- Vyhni se manipulaci: „Ne, nechci ušetřit“

---

## Frekvence a pravidla

### Omezení frekvence
- Zobrazit maximálně jednou za relaci
- Pamatuj si zavření (cookie/localStorage)
- 7–30 dní, než se zobrazí znovu
- Respektuj volbu uživatele

### Cílení na publikum
- Noví vs. vracející se návštěvníci (různé potřeby)
- Podle zdroje návštěvnosti (sladit se sdělením reklamy)
- Podle typu stránky (relevantní ke kontextu)
- Vyřaď uživatele, kteří už konvertovali
- Vyřaď ty, kdo nedávno popup zavřeli

### Pravidla pro stránky
- Vyřaď pokladnu/konverzní flow
- Zvaž rozdíl mezi blogem a produktovými stránkami
- Slaď nabídku s kontextem stránky

---

## Soulad s předpisy a přístupnost

### GDPR/soukromí
- Jasně formulovaný souhlas
- Odkaz na zásady ochrany osobních údajů
- Nepředvyplňuj zaškrtávací pole souhlasu
- Respektuj odhlášení/preference

> V ČR/EU:
> - Souhlas se zasíláním obchodních sdělení (zákon č. 480/2004 Sb.) musí být aktivní a oddělený; podmínit slevu přihlášením k newsletteru lze, ale uživatel musí jasně vědět, k čemu se přihlašuje.
> - Cookie lišta není marketingový popup: souhlas s cookies (zákon č. 127/2005 Sb., ePrivacy) musí mít rovnocenné tlačítko „Odmítnout“ a nesmí se překrývat s dalším popupem. Pokud si popup pamatuje zavření přes cookie/localStorage jen kvůli funkčnosti, je to nezbytné úložiště; cílení podle sledovacích cookies ale vyžaduje souhlas.
> - Sleva v popupu musí být skutečná a odpočítávadlo pravdivé; falešná naléhavost je podle zákona o ochraně spotřebitele nekalá obchodní praktika.

### Přístupnost
- Ovladatelné klávesnicí (Tab, Enter, Esc)
- Zachycení fokusu (focus trap), dokud je otevřený
- Kompatibilní se čtečkami obrazovky
- Dostatečný barevný kontrast
- Nespoléhej jen na barvu

### Pravidla Googlu
- Rušivé intersticiály škodí SEO
- Na mobilu obzvlášť citlivé
- Povoleno: Upozornění na cookies, ověření věku, přiměřené bannery
- Vyhni se: Překryvu přes celou obrazovku před obsahem na mobilu

---

## Měření

### Klíčové metriky
- **Míra zobrazení**: Návštěvníci, kteří popup uvidí
- **Konverzní poměr**: Zobrazení → odeslání
- **Míra zavření**: Kolik lidí ho okamžitě zavře
- **Míra zapojení**: Interakce před zavřením
- **Čas do zavření**: Jak dlouho před zavřením

### Co sledovat
- Zobrazení popupu
- Fokus ve formuláři
- Pokusy o odeslání
- Úspěšná odeslání
- Kliknutí na tlačítko zavřít
- Kliknutí mimo
- Klávesu Escape

### Benchmarky
- E-mailový popup: typicky 2–5 % konverze
- Exit intent: 3–10 % konverze
- Po kliknutí: Vyšší (10 %+, uživatelé se vybrali sami)

---

## Formát výstupu

### Návrh popupu
- **Typ**: Sběr e-mailů, lead magnet atd.
- **Spouštěč**: Kdy se zobrazí
- **Cílení**: Kdo ho uvidí
- **Frekvence**: Jak často se zobrazí
- **Text**: Titulek, podtitulek, CTA, odmítnutí
- **Poznámky k designu**: Rozvržení, obrázky, mobil

### Strategie více popupů
Pokud doporučuješ více popupů:
- Popup 1: [Účel, spouštěč, publikum]
- Popup 2: [Účel, spouštěč, publikum]
- Pravidla konfliktů: Jak se nepřekrývají (včetně cookie lišty)

### Hypotézy k testování
Nápady na A/B testy s očekávanými výsledky

---

## Běžné strategie popupů

### E-commerce
1. Vstup/scroll: Sleva na první nákup
2. Exit intent: Vyšší sleva nebo připomenutí
3. Opuštění košíku: Dokončete objednávku

### B2B SaaS
1. Po kliknutí: Žádost o demo, lead magnety
2. Scroll: Odběr newsletteru/blogu
3. Exit intent: Připomenutí trialu nebo obsahová nabídka

### Obsah/média
1. Podle scrollu: Newsletter po zapojení
2. Počet stránek: Odběr po více návštěvách
3. Exit intent: Nenechte si ujít další obsah

### Generování leadů
1. Se zpožděním: Obecné budování databáze
2. Po kliknutí: Konkrétní lead magnety
3. Exit intent: Poslední pokus o zachycení

---

## Nápady na experimenty

### Experimenty s umístěním a formátem

**Varianty bannerů**
- Horní lišta vs. banner pod hlavičkou
- Sticky banner vs. statický banner
- Přes celou šířku vs. ohraničený banner
- Banner s odpočítávadlem vs. bez něj

**Formáty popupů**
- Modální okno uprostřed vs. slide-in z rohu
- Překryv přes celou obrazovku vs. menší modální okno
- Spodní lišta vs. popup v rohu
- Oznámení nahoře vs. vysouvání zdola

**Testování pozice**
- Testuj velikosti popupu na desktopu a mobilu
- Levý vs. pravý roh u slide-inů
- Testuj viditelnost bez blokování obsahu

---

### Experimenty se spouštěči

**Časové spouštěče**
- Exit intent vs. 30sekundové zpoždění vs. 50 % hloubky scrollu
- Testuj optimální zpoždění (10 s vs. 30 s vs. 60 s)
- Testuj procento hloubky scrollu (25 % vs. 50 % vs. 75 %)
- Spouštěč podle počtu stránek (zobrazit po X zobrazených stránkách)

**Spouštěče podle chování**
- Zobrazení podle predikce záměru uživatele
- Spuštění podle návštěvy konkrétních stránek
- Cílení na vracející se vs. nové návštěvníky
- Zobrazení podle zdroje návštěvy

**Spouštěče po kliknutí**
- Popupy po kliknutí pro lead magnety
- Modální okna spouštěná tlačítkem vs. odkazem
- Testuj spouštěče v obsahu vs. v postranním panelu

---

### Experimenty se sdělením a obsahem

**Titulky a texty**
- Testuj poutavé vs. informativní titulky
- Sdělení „Časově omezená nabídka“ vs. „Nová funkce“
- Text zaměřený na naléhavost vs. na hodnotu
- Testuj délku a konkrétnost titulku

**CTA**
- Varianty textu tlačítka CTA
- Testování barvy tlačítka kvůli kontrastu
- Hlavní + vedlejší CTA vs. jediné CTA
- Testuj text odmítnutí (přátelský vs. neutrální)

**Vizuální obsah**
- Přidej odpočítávadla pro naléhavost (jen u skutečně končících nabídek)
- Testuj s obrázky a bez nich
- Náhled produktu vs. obecné obrázky
- Zařaď do popupu sociální důkaz

> Na menším českém webu s nízkou návštěvností testuj jen výrazně odlišné varianty (spouštěč, nabídka), jinak test nedosáhne průkazného výsledku.

---

### Experimenty s personalizací

**Dynamický obsah**
- Personalizuj popup podle dat o návštěvníkovi
- Zobrazuj obsah specifický pro odvětví
- Přizpůsob obsah podle navštívených stránek
- Používej progresivní profilování (postupně se ptej na víc)

**Cílení na publikum**
- Sdělení pro nové vs. vracející se návštěvníky
- Segmentace podle zdroje návštěvnosti
- Cílení podle míry zapojení
- Vyřazení návštěvníků, kteří už konvertovali

---

### Experimenty s frekvencí a pravidly

- Testuj omezení frekvence (jednou za relaci vs. jednou týdně)
- Ochranná lhůta po zavření
- Testuj různé chování při zavření
- Postupně se zvyšující nabídky během více návštěv

---

## Otázky specifické pro úkol

1. Jaký je hlavní cíl tohoto popupu?
2. Jak si vedou vaše současné popupy (pokud nějaké máte)?
3. Pro jaké zdroje návštěvnosti optimalizujete?
4. Jakou motivaci můžete nabídnout?
5. Existují požadavky na soulad s předpisy (GDPR, cookies atd.)?
6. Jaký je poměr návštěvnosti z mobilu a desktopu?

---

## Související skilly

- **lead-magnets**: Plánování lead magnetů propagovaných přes popupy
- **cro**: Optimalizace formuláře v popupu a stránky kolem něj
- **emails**: Co se děje po konverzi v popupu
- **ab-testing**: Testování variant popupů
