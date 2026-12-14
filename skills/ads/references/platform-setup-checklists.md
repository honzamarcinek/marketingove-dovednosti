# Checklisty nastavení platforem

Kompletní checklisty nastavení hlavních reklamních platforem.

## Obsah
- Nastavení Google Ads (Základ účtu, Měření konverzí, Propojení s analytikou, Nastavení publik, Připravenost kampaní, Rozšíření reklam, Ochrana brandu)
- Nastavení Skliku (Seznam.cz)
- Nastavení Meta Ads (Základ Business Manageru, Pixel a měření, Doména, Nastavení publik, Katalog, Kreativy, Compliance)
- Nastavení LinkedIn Ads (Základ Campaign Manageru, Insight Tag a měření, Nastavení publik, Lead Gen Forms, Document Ads, Kreativy, Rozpočet)
- Nastavení Twitter/X Ads (Základ účtu, Měření, Nastavení publik, Kreativa)
- Nastavení TikTok Ads (Základ účtu, Pixel a měření, Nastavení publik, Kreativa)
- Univerzální checklist před spuštěním

## Nastavení Google Ads

### Základ účtu

- [ ] Účet Google Ads vytvořen a ověřen
- [ ] Fakturační údaje doplněny
- [ ] Časové pásmo a měna nastaveny správně
- [ ] Přístupy pro členy týmu udělené

### Měření konverzí

- [ ] Značka Google nainstalovaná na všech stránkách
- [ ] Konverzní akce vytvořené (nákup, lead, registrace)
- [ ] Hodnoty konverzí přiřazené (pokud dává smysl)
- [ ] Rozšířené konverze zapnuté
- [ ] Testovací konverze se spouštějí správně
- [ ] Import konverzí z GA4 (volitelné)
- [ ] V EU: Consent Mode v2 nasazený a napojený na cookie lištu

### Propojení s analytikou

- [ ] Google Analytics 4 propojené
- [ ] Automatické značkování zapnuté
- [ ] Publika z GA4 dostupná v Google Ads
- [ ] Měření napříč doménami nastavené (pokud je víc domén)

### Nastavení publik

- [ ] Remarketingová značka ověřená
- [ ] Publika návštěvníků webu vytvořená:
  - Všichni návštěvníci (180 dní)
  - Návštěvníci klíčových stránek (ceník, demo, funkce)
  - Konvertující (pro vyloučení)
- [ ] Seznamy Customer Match nahrané
- [ ] Podobná publika zapnutá

### Připravenost kampaní

- [ ] Seznamy vylučujících klíčových slov vytvořené:
  - Univerzální vylučující slova (zdarma, práce, kariéra, recenze, stížnosti / free, jobs, careers, reviews, complaints)
  - Vylučující slova konkurence (pokud je potřeba)
  - Nerelevantní oborové výrazy
- [ ] Cílení na lokality nastavené (zahrnout/vyloučit)
- [ ] Cílení na jazyk nastavené
- [ ] Rozvrh reklam nastavený (u B2B pracovní doba)
- [ ] Zvážené úpravy nabídek podle zařízení

### Rozšíření reklam

- [ ] Sitelinky (4–6 relevantních stránek)
- [ ] Popisky (hlavní přínosy, nabídky)
- [ ] Strukturované úryvky (funkce, typy, služby)
- [ ] Rozšíření o volání (pokud jsou telefonické leady cenné)
- [ ] Rozšíření o formulář pro potenciální zákazníky (pokud se používá)
- [ ] Rozšíření o ceny (pokud dává smysl)
- [ ] Rozšíření o obrázky (kde jsou dostupná)

### Ochrana brandu

- [ ] Brandová kampaň běží (ochrana brandových výrazů)
- [ ] Kampaně na konkurenci zvážené
- [ ] Brandové výrazy v seznamech vylučujících slov pro non-brand kampaně

---

## Nastavení Skliku (Seznam.cz)

Pro kampaně cílené na Česko. Konkrétní názvy nastavení a limity si ověř v aktuální nápovědě Skliku — rozhraní se mění.

### Základ účtu

- [ ] Účet Sklik vytvořený (přihlášení přes Seznam účet) a fakturační údaje doplněné
- [ ] Přístupy pro tým / agenturu udělené
- [ ] Propojení se Zboží.cz (pokud jde o e-shop a produktové kampaně)

### Měření a souhlas

- [ ] Měřicí kód Skliku (retargeting a konverze) nasazený na všech stránkách
- [ ] Konverze vytvořené a otestované (nákup, lead, registrace) včetně hodnoty
- [ ] Kód se spouští až po souhlasu s marketingovými cookies (nebo s předáním informace o souhlasu, jak vyžaduje Seznam)
- [ ] UTM parametry ve finálních URL, aby šla návštěvnost ze Skliku odlišit v GA4

### Kampaně

- [ ] Brand a non-brand ve vyhledávání oddělené s vlastními rozpočty
- [ ] Vylučující slova převzatá z Google Ads a doplněná o české varianty (bez diakritiky, skloňování)
- [ ] Obsahová síť (Kontext) oddělená od vyhledávání, ne v jedné kampani
- [ ] Retargetingová publika vytvořená (všichni návštěvníci, klíčové stránky, konvertující pro vyloučení)

---

## Nastavení Meta Ads

### Základ Business Manageru

- [ ] Business Manager vytvořený
- [ ] Firma ověřená (pokud spouštíte určité typy reklam)
- [ ] Reklamní účet vytvořený v Business Manageru
- [ ] Platební metoda přidaná
- [ ] Přístupy týmu nastavené se správnými rolemi

### Pixel a měření

- [ ] Meta Pixel nainstalovaný na všech stránkách
- [ ] Standardní události nastavené:
  - PageView (automaticky)
  - ViewContent (stránky produktů/funkcí)
  - Lead (odeslání formulářů)
  - Purchase (konverze)
  - AddToCart (u e-commerce)
  - InitiateCheckout (u e-commerce)
- [ ] Conversions API (CAPI) nastavené pro server-side měření
- [ ] Skóre Event Match Quality > 6
- [ ] Testovací události v Events Manageru
- [ ] V EU: pixel i CAPI respektují souhlas s cookies

### Doména

- [ ] Doména ověřená v Business Manageru (určuje, kdo smí upravovat náhledy odkazů; Meta v roce 2023 uvedla, že pro konfiguraci událostí už nebude povinné, a stále to doporučuje)
- [ ] Žádná prioritizace událostí k nastavení: Meta v roce 2023 oznámila, že limit 8 událostí a prioritizace už nebudou potřeba. Ověř v Events Manageru, který se od té doby změnil (viz **conversion-tracking**)

### Nastavení publik

- [ ] Vlastní publika vytvořená:
  - Návštěvníci webu (všichni, 30/60/90/180 dní)
  - Návštěvníci klíčových stránek
  - Diváci videí (25 %, 50 %, 75 %, 95 %)
  - Lidé, kteří reagovali na stránku/Instagram
  - Nahraný zákaznický seznam
- [ ] Lookalike publika vytvořená (1 %, 1–3 %)
- [ ] Uložená publika pro běžné cílení

### Katalog (e-commerce)

- [ ] Produktový katalog připojený
- [ ] Produktový feed se správně aktualizuje
- [ ] Kampaně na prodej z katalogu zapnuté
- [ ] Dynamické produktové reklamy nastavené

### Kreativy

- [ ] Obrázky ve správných rozměrech:
  - Feed: 1080x1080 (1:1)
  - Stories/Reels: 1080x1920 (9:16)
  - Na šířku: 1200x628 (1.91:1)
- [ ] Videa ve správných formátech
- [ ] Varianty textů reklam připravené
- [ ] UTM parametry ve všech cílových URL

### Compliance

- [ ] Speciální kategorie reklam deklarované (bydlení, úvěry, zaměstnání, politika)
- [ ] Landing page splňuje pravidla Mety
- [ ] Žádný zakázaný obsah v reklamách

---

## Nastavení LinkedIn Ads

### Základ Campaign Manageru

- [ ] Účet Campaign Manager vytvořený
- [ ] Firemní stránka propojená
- [ ] Fakturační údaje doplněné
- [ ] Přístupy týmu nastavené

### Insight Tag a měření

- [ ] LinkedIn Insight Tag nainstalovaný na všech stránkách
- [ ] Tag ověřený a spouští se
- [ ] Měření konverzí nastavené:
  - Konverze podle URL
  - Konverze podle událostí
- [ ] Hodnoty konverzí nastavené (pokud dává smysl)

### Nastavení publik

- [ ] Matched Audiences vytvořená:
  - Retargetingová publika z webu
  - Nahraný seznam firem (pro ABM)
  - Nahraný seznam kontaktů
- [ ] Lookalike publika vytvořená
- [ ] Uložená publika pro běžné cílení

### Lead Gen Forms (pokud se používají)

- [ ] Šablony lead gen formulářů vytvořené
- [ ] Pole formuláře vybraná (pro konverzi minimalizovat)
- [ ] URL zásad ochrany osobních údajů přidaná
- [ ] Děkovací zpráva nastavená
- [ ] Integrace s CRM nastavená (nebo proces exportu CSV)

### Document Ads (pokud se používají)

- [ ] Dokumenty nahrané (PDF, PowerPoint)
- [ ] Uzamčení nastavené (plné, nebo náhled)
- [ ] Lead gen formulář připojený

### Kreativy

- [ ] Obrázkové reklamy: 1200x627 (1.91:1) nebo 1080x1080 (1:1)
- [ ] Obrázky do karuselu připravené
- [ ] Specifikace videa splněné (pokud se používá)
- [ ] Texty reklam v limitech znaků:
  - Úvodní text: max. 600, doporučeno 150
  - Titulek: max. 200, doporučeno 70

### Rozpočet

- [ ] Rozpočet realistický vzhledem k CPC na LinkedInu (typicky $8–15+)
- [ ] Velikost publika ověřená (doporučeno 50K+; v ČR často nedosažitelné — viz [linkedin-b2b-playbook.md](linkedin-b2b-playbook.md) pro malý TAM)
- [ ] Rozhodnuto denní vs. celoživotní rozpočet
- [ ] Strategie nabídek vybraná

---

## Nastavení Twitter/X Ads

### Základ účtu

- [ ] Reklamní účet vytvořený
- [ ] Platební metoda přidaná
- [ ] Účet ověřený (pokud je vyžadováno)

### Měření

- [ ] Twitter Pixel nainstalovaný
- [ ] Konverzní události vytvořené
- [ ] Webový tag ověřený

### Nastavení publik

- [ ] Tailored audiences vytvořená:
  - Návštěvníci webu
  - Zákaznické seznamy
- [ ] Lookalike podle followerů identifikovaná
- [ ] Zájmy a klíčová slova pro cílení prozkoumané

### Kreativa

- [ ] Text tweetu do 280 znaků
- [ ] Obrázky: 1200x675 (1.91:1) nebo 1200x1200 (1:1)
- [ ] Specifikace videa splněné (pokud se používá)
- [ ] Karty nastavené (web, aplikace atd.)

---

## Nastavení TikTok Ads

### Základ účtu

- [ ] Účet TikTok Ads Manager vytvořený
- [ ] Ověření firmy dokončené
- [ ] Platební metoda přidaná

### Pixel a měření

- [ ] TikTok Pixel nainstalovaný
- [ ] Události nastavené (ViewContent, Purchase atd.)
- [ ] Events API nastavené (doporučeno)

### Nastavení publik

- [ ] Vlastní publika vytvořená
- [ ] Lookalike publika vytvořená
- [ ] Kategorie zájmů identifikované

### Kreativa

- [ ] Video na výšku (9:16) připravené
- [ ] Obsah s nativním dojmem (ne příliš uhlazený)
- [ ] První 3 sekundy jsou silný hook
- [ ] Titulky přidané (většina lidí se dívá bez zvuku)
- [ ] Hudba/zvuky vybrané (licencované, pokud je potřeba)

---

## Univerzální checklist před spuštěním

Před spuštěním jakékoli kampaně:

- [ ] Měření konverzí otestované skutečnou konverzí
- [ ] Landing page se načítá rychle (<3 s)
- [ ] Landing page je přizpůsobená mobilu
- [ ] UTM parametry fungují
- [ ] Rozpočet nastavený správně (denní vs. celoživotní)
- [ ] Data začátku/konce správně
- [ ] Cílení odpovídá zamýšlenému publiku
- [ ] Kreativa reklamy schválená
- [ ] Tým informovaný o spuštění
- [ ] Reportingový dashboard připravený
- [ ] V EU: cookie lišta funguje a měřicí kódy respektují souhlas (zákon č. 127/2005 Sb., GDPR)
