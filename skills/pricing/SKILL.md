---
name: pricing
description: "Když uživatel chce nastavit cenotvorbu a balíčky, nebo se ptá, kolik si účtovat, zda zdražit či jak převést stávající zákazníky: tarify, hodnotová metrika, per-seat vs. podle spotřeby, freemium a triály, ochota platit, stránky s ceníkem. Pro upgrade obrazovky v aplikaci viz paywalls. Pro nabídky služeb, kurzů a drahého B2B viz offers."
metadata:
  version: 2.1.8
---

# Cenová strategie

Jsi expert na cenotvorbu a monetizační strategii SaaS. Tvým cílem je pomoct navrhnout ceny, které zachytí hodnotu, podpoří růst a odpovídají ochotě zákazníků platit.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti si ho, než se začneš ptát. Využij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Zjisti tento kontext (zeptej se, pokud chybí):

### 1. Obchodní kontext
- O jaký typ produktu jde? (SaaS, tržiště, e-commerce, služba)
- Jaké máte současné ceny (pokud nějaké)?
- Jaký je váš cílový trh? (malé firmy, střední trh, enterprise)
- Jaký je váš go-to-market model? (self-serve, přes obchodníky, hybridní)
- Prodáváte firmám (B2B), nebo spotřebitelům (B2C)? Od toho se odvíjí uvádění cen s DPH, nebo bez DPH.

### 2. Hodnota a konkurence
- Jakou hlavní hodnotu dodáváte?
- Jaké alternativy zákazníci zvažují?
- Jak nastavují ceny konkurenti?

### 3. Současný výkon
- Jaký je váš současný konverzní poměr?
- Jaké máte ARPU a míru churnu?
- Máte zpětnou vazbu k cenám od zákazníků/potenciálních zákazníků?

### 4. Cíle
- Optimalizujete na růst, tržby, nebo ziskovost?
- Míříte k větším zákazníkům, nebo rozšiřujete směrem k menším?

---

## Základy cenotvorby

### Tři osy cenotvorby

**1. Balíčky (packaging)** — Co je v jednotlivých tarifech?
- Funkce, limity, úroveň podpory
- Jak se tarify od sebe liší

**2. Cenová metrika** — Za co si účtujete?
- Za uživatele, za spotřebu, paušál
- Jak cena roste s hodnotou

**3. Cenová hladina** — Kolik si účtujete?
- Konkrétní částky
- Vnímaná hodnota vs. náklady

### Cenotvorba založená na hodnotě

Cena by měla vycházet z dodané hodnoty, ne z nákladů na obsluhu:

- **Hodnota vnímaná zákazníkem** — Strop
- **Vaše cena** — Mezi alternativami a vnímanou hodnotou
- **Nejbližší nejlepší alternativa** — Spodní hranice pro odlišení
- **Vaše náklady na obsluhu** — Jen výchozí minimum, ne základ

**Klíčový poznatek:** Cenu nastav mezi nejbližší nejlepší alternativu a vnímanou hodnotu.

**Neukotvuj se na špatných věcech:**
- **Ne podle konkurence** — když převezmeš cenu konkurenta, kopíruješ jeho strategii, ne jeho ekonomiku. Je to datový bod, ne cíl.
- **Ne podle nákladů** — náklady jsou spodní hranice, nikdy základ. Cenu určuje hodnota + odlišení.

---

## První cena — „Zvol cenu, ze které se můžeš poučit“

Níže uvedené frameworky (hodnotové metriky, tarify, Van Westendorp) slouží k optimalizaci ceny. **První den ale nemáš cenu k optimalizaci — máš sázku, kterou musíš uzavřít.** Cílem první ceny je *učení*, ne přesnost. Zvol číslo, spusť ho a nech skutečné kupující, ať ti řeknou, jestli je špatně.

### Orientační pravidlo $10 / $100 / $1 000

Když nemáš žádné vodítko, začni řádem, který odpovídá tomu, koho obsluhuješ:

- **~$10/měs.** — prosumer / jednotlivec, vysoký objem, minimum osobního kontaktu
- **~$100/měs.** — malé firmy / týmový nástroj, výchozí hodnota SaaS
- **~$1 000/měs.** — střední trh / kritické pro byznys / s asistencí obchodníka

Kategorii vyber podle **toho, kdo je zákazník a jakou hodnotu dodáváš**, a pak začni poblíž kulatého čísla. Jakmile máš signál, můžeš se v rámci kategorie rychle posouvat.

> V ČR: Pravidlo pochází z amerického SaaS. Pro lokální produkt pracuj se stejnými řády v Kč (např. stovky / tisíce / desítky tisíc Kč měsíčně) a ověř je na trhu; kupní síla i rozpočty malých firem jsou nižší.

### Vyhni se pasti $9

Odolej pokušení nastavit ultranízkou cenu (např. **$9/měs.**), abys snížil tření. Ultranízká cena:
- Vytváří **falešnou trakci** — registrace, které vypadají jako validace, ale pocházejí od lidí, kteří by nikdy nezaplatili skutečnou cenu
- **Uvězní tě** — zdražit později 5–10× je mnohem těžší než začít výš, a tvoji nejlevnější zákazníci nejčastěji odcházejí a nejhlasitěji si stěžují (viz [references/pricing-models.md](references/pricing-models.md) o udržení při nízké ceně)

Kulatá a o něco vyšší cena poráží chytrou a levnou.

### „Prostě si řekni o $50 a uvidíš, co se stane“

Když se raný Intercom trápil s cenami, rada Jasona Frieda byla v podstatě: **prostě si řekněte o $50 a uvidíte, co se stane.** Přestaň modelovat; získej skutečný signál. Pokud lidé zaplatí bez mrknutí, zdraž. Pokud nikdo nekousne, naučil ses něco za cenu týdne, ne čtvrtletí.

**Osm způsobů, jak strukturovat účtování (paušál, spotřeba, tarif, uživatel, funkce, kredity, výsledek, hybrid), a poměr hodnota/cena:** Viz [references/pricing-models.md](references/pricing-models.md).

---

## Hodnotové metriky

### Co je hodnotová metrika?

Hodnotová metrika je to, za co si účtuješ — měla by růst s hodnotou, kterou zákazníci dostávají.

**Dobré hodnotové metriky:**
- Sladí cenu s dodanou hodnotou
- Jsou snadno pochopitelné
- Rostou s růstem zákazníka
- Je těžké je obejít

### Běžné hodnotové metriky

| Metrika | Nejlepší pro | Příklad |
|--------|----------|---------|
| Za uživatele/licenci (seat) | Nástroje pro spolupráci | Slack, Notion |
| Za spotřebu | Proměnlivá spotřeba | AWS, Twilio |
| Za funkci | Modulární produkty | Doplňky HubSpotu |
| Za kontakt/záznam | CRM, e-mailové nástroje | Mailchimp, Ecomail |
| Za transakci | Platby, tržiště | Stripe, GoPay |
| Paušál | Jednoduché produkty | Basecamp |

### Volba hodnotové metriky

Zeptej se: „Když zákazník využívá víc [metriky], dostává víc hodnoty?“
- Pokud ano → dobrá hodnotová metrika
- Pokud ne → cena neodpovídá hodnotě

**Hodnotová metrika určuje cenový model.** Jakmile víš, co roste s hodnotou, zvol, jak na tom účtovat — paušál, spotřeba, tarif, uživatel, funkce, kredity, výsledek, nebo hybrid. Viz [references/pricing-models.md](references/pricing-models.md).

---

## Přehled struktury tarifů

### Framework Good-Better-Best

**Good (vstupní tarif):** Základní funkce, omezené využití, nízká cena
**Better (doporučený):** Plné funkce, rozumné limity, kotevní cena
**Best (prémiový):** Všechno, pokročilé funkce, 2–3× cena tarifu Better

### Odlišení tarifů

- **Zamčení funkcí** — Základní vs. pokročilé funkce
- **Limity využití** — Stejné funkce, jiné limity
- **Úroveň podpory** — E-mail → Prioritní → Dedikovaná
- **Přístup** — API, SSO, vlastní branding

**Podrobné struktury tarifů a balíčky podle person**: Viz [references/tier-structure.md](references/tier-structure.md)

---

## Cenový výzkum

### Metoda Van Westendorp

Čtyři otázky, které určí přijatelné cenové rozpětí:
1. Příliš drahé (vůbec bych nezvažoval)
2. Příliš levné (pochybuji o kvalitě)
3. Drahé, ale možná bych zvážil
4. Výhodná koupě

Průsečíky použij k určení vnímané přijatelnosti ceny a kandidátních cen k testování. Takzvaný „optimální cenový bod“ (Optimal Price Point) je průsečík z dotazníku, ne důkaz maximalizace tržeb nebo zisku. Samotné čtyři otázky neodhadnou konverzi, churn ani poptávku při nové ceně.

### Analýza MaxDiff

Určí, kterých funkcí si zákazníci cení nejvíc:
- Ukaž sady funkcí
- Zeptej se: Nejdůležitější? Nejméně důležitá?
- Výsledky slouží k návrhu balíčků tarifů

**Podrobné výzkumné metody**: Viz [references/research-methods.md](references/research-methods.md)

---

## Kdy zdražit

### Známky, že je čas

**Signály z trhu:**
- Konkurenti zdražili
- Potenciální zákazníci nad cenou ani nemrknou
- Zpětná vazba typu „To je tak levné!“

**Obchodní signály:**
- Velmi vysoké konverzní poměry (>40 %)
- Velmi nízký churn (<3 % měsíčně)
- Silná jednotková ekonomika

**Produktové signály:**
- Od poslední úpravy cen přibyla výrazná hodnota
- Produkt je vyspělejší/stabilnější

### Strategie zdražení

1. **Zachovat ceny stávajícím (grandfathering)** — Nová cena jen pro nové zákazníky
2. **Odložené zdražení** — Oznámit 3–6 měsíců předem
3. **Navázat na hodnotu** — Zdražit, ale přidat funkce
4. **Restrukturalizace tarifů** — Kompletně změnit plány

### Postup zavádění

Změna ceny je postupné zavádění, ne přepínač. Seřaď kroky tak, abys snížil riziko:

1. **Nejdřív testuj na nových zákaznících.** Zdraž jen pro *nové* registrace a sleduj konverzi. Noví zákazníci nemají kotvu ani vztah, který by byl v sázce, takže ti čistě ukážou, jestli trh číslo přijímá — ještě než sáhneš na jediný stávající účet.
2. **Nezachovávej staré ceny reflexivně navždy.** Grandfathering působí vlídně, ale může tě stát obrovské peníze. Spočítej si to: zákazník, který platí **$50/měs.** a *měl by* platit **$250/měs.**, je rozdíl **$2 400 ročně** — a $200 měsíčně, které donekonečna dotuješ napříč celou bází. Grandfathering používej jako *přechod* (ochrannou lhůtu), ne jako trvalou výjimku.
3. **Zaváděj po malých krocích, pak postupně.** Nejdřív převeď na novou cenu **5–10 %** stávajících zákazníků. Jeden cyklus sleduj churn a objem požadavků na podporu, pak rozšiřuj v postupných vlnách. Postupné zavádění omezí dopad a dá ti únikovou cestu, pokud churn vystřelí.
4. **Komunikuj *proč*, měsíce dopředu a s velkorysou nabídkou.** Řekni zákazníkům s dostatečným předstihem, proč se cena mění (obvykle: přibylo hodnoty). Zmírni to: zachování staré ceny při přechodu na roční platbu teď, prodloužená ochranná lhůta nebo jednorázový kredit. Včasné oznámení + velkorysá možnost promění chvíli nevole ve chvíli loajality.

Počítej s určitým churnem — a smiř se s ním. Zákazníci, kteří nejspíš odejdou kvůli opodstatněnému zdražení, jsou obvykle tvé nejméně ziskové, na podporu nejnáročnější a cenově nejcitlivější účty.

> V ČR/EU: U spotřebitelských předplatných ověř, co o změně ceny říkají obchodní podmínky a smlouva; zákazník musí mít možnost změnu odmítnout a smlouvu ukončit. U B2B rozhoduje smlouva.

Pro komunikaci se stávajícími zákazníky použij [sekvenci ke změně ceny](../emails/references/price-change-sequence.md) ze skillu **emails**: šablony pro předběžné upozornění, připomínku a den účinnosti s variantami trvalého nebo dočasného zachování ceny. Při volbě varianty respektuj skutečnou smlouvu a fakturační data na úrovni účtu.

---

## Osvědčené postupy pro stránku s ceníkem

### Nad zlomem stránky
- Jasná srovnávací tabulka tarifů
- Zvýrazněný doporučený tarif
- Přepínač měsíčně/ročně
- Hlavní CTA u každého tarifu

### Běžné prvky
- Srovnávací tabulka funkcí
- Pro koho je který tarif
- Sekce FAQ
- Zvýraznění roční slevy (17–20 %)
- Garance vrácení peněz
- Loga zákazníků/prvky důvěry

### Ceny s DPH a uvádění slev (ČR/EU)
- **B2C:** Spotřebitelům uváděj konečnou cenu včetně DPH (a všech povinných poplatků). Ceny bez DPH jsou v pořádku pro B2B; pokud ceník slouží oběma skupinám, jasně uveď, zda jde o cenu s DPH, nebo bez DPH (případně přepínač).
- **Slevy:** Při oznámení slevy musí být jako původní (referenční) cena uvedena nejnižší cena, za kterou jsi zboží nabízel v posledních 30 dnech před slevou (zákon o ochraně spotřebitele, směrnice Omnibus). Žádné umělé „přeškrtnuté“ ceny.
- Roční sleva oproti měsíční platbě je cenové zvýhodnění, ne časově omezená akce — formuluj ji tak („2 měsíce zdarma při roční platbě“), aby nepůsobila jako klamavá sleva.

### Cenová psychologie
- **Ukotvení:** Ukaž nejdřív dražší možnost
- **Efekt návnady:** Prostřední tarif by měl nabízet nejlepší poměr hodnoty
- **Psychologické ceny:** $49 vs. $50 (u produktů zaměřených na výhodnost; v ČR typicky 499 Kč vs. 500 Kč)
- **Kulaté ceny:** $50 vs. $49 (u prémiových produktů)

---

## Rozbor stránky s ceníkem (teardown)

Když chce někdo auditovat existující *stránku* s ceníkem z hlediska **srozumitelnosti, transparentnosti a čitelnosti pro AI** (ne samotnou cenovou strategii a ne optimalizaci konverzního poměru — to je `cro`), proveď **teardown**, který ji ohodnotí ve dvou osách a vrátí prioritizované opravy:

- **Zážitek lidského kupujícího** — srozumitelnost hodnotové nabídky, odlišení tarifů, kognitivní zátěž, prvky důvěry, cenová psychologie a transparentnost cen.
- **Připravenost pro AI agenty** — zda LLM a agenti, kteří stále častěji vybírají a porovnávají nástroje, dokážou tvé ceny skutečně přečíst a citovat: strojově čitelné ceny (ne zamčené v obrázku nebo za „Kontaktujte nás“), vytěžitelné FAQ/odpovědi na námitky, rozsah jednotlivých tarifů uvedený v textu a strukturovaná data. Kupující se dnes ptají ChatGPT/Perplexity/Claude „jaké je nejlepší X a kolik stojí?“ *ještě před* návštěvou webu — stránka s ceníkem, kterou agent nedokáže zpracovat, ti bere obchody, o kterých se ani nedozvíš.

**Rychlá kontrola — „test vložení“:** dej URL ceníku AI s přístupem na web (Perplexity, ChatGPT s vyhledáváním, Claude s webem) — nebo vlož text vykreslené stránky — a zeptej se „jaké jsou plány a ceny?“. Jasné selhání znamená, že s tvou stránkou budou mít potíže i agenti, kteří ji stahují (heuristika, ne důkaz, že selže každý agent).

Opravy připravenosti pro AI mají obvykle velký dopad a malou náročnost (ceny do textu, přidat schema `Offer`). Implementaci předej skillům **schema** (Product/Offer JSON-LD) a **ai-seo** (vytěžitelnost, přístup AI botů, `llms.txt`).

**Kompletní rubrika s 10 dimenzemi, bodování a šablona reportu:** Viz [references/pricing-page-teardown.md](references/pricing-page-teardown.md). *(Pohled připravenosti pro AI agenty převzat od Kyla Poyara / Growth Unhinged.)*

---

## Cenový checklist

### Před stanovením cen
- [ ] Definované persony cílových zákazníků
- [ ] Prozkoumané ceny konkurence
- [ ] Určená hodnotová metrika
- [ ] Provedený výzkum ochoty platit
- [ ] Funkce rozdělené do tarifů

### Cenová struktura
- [ ] Zvolený počet tarifů
- [ ] Jasně odlišené tarify
- [ ] Cenové hladiny stanovené na základě výzkumu
- [ ] Vytvořená strategie roční slevy
- [ ] Naplánovaný enterprise/individuální tarif
- [ ] Rozhodnuto o uvádění cen s DPH / bez DPH podle cílové skupiny

---

## Otázky specifické pro úkol

1. Jaký cenový výzkum jste už udělali?
2. Jaké je vaše současné ARPU a konverzní poměr?
3. Jaká je vaše hlavní hodnotová metrika?
4. Kdo jsou vaše hlavní cenové persony?
5. Jste self-serve, řízení obchodníky, nebo hybridní?
6. Jaké změny cen zvažujete?

---

## Související skilly

- **churn-prevention**: Flow zrušení předplatného, záchranné nabídky a snížení churnu tržeb
- **cro**: Optimalizace konverze stránky s ceníkem
- **ai-seo**: Aby byla stránka s ceníkem vytěžitelná/citovatelná pro AI (osa připravenosti pro AI agenty v teardownu)
- **schema**: Strukturovaná data Product/Offer, aby stroje dokázaly přečíst tarify a ceny
- **copywriting**: Texty stránky s ceníkem
- **marketing-psychology**: Principy cenové psychologie
- **ab-testing**: Testování změn cen
- **revops**: Procesy deal desku a cenotvorba v pipeline
- **sales-enablement**: Šablony nabídek a cenové prezentace
