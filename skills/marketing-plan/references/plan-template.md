# Šablona plánu — struktura o 13 sekcích

Kanonická šablona pro každý marketingový plán vytvořený tímto skillem. Každá sekce má účel, strukturu a vložené výzvy, co napsat.

Plán Quietude (viz `references/example-quietude.md`) je jeden ilustrativní plán pro spotřebitelského klienta s hardwarem a softwarem. Napodob jeho konkrétnost — kroky s přiděleným vlastníkem, vynechané nápady s důvody a pojmenovaná otevřená rozhodnutí — ne jeho mix kanálů, délky sekcí ani čísla.

## Obsah

- [Titulní blok](#titulní-blok)
- [Sekce 1 — Shrnutí pro vedení](#sekce-1--shrnutí-pro-vedení)
- [Sekce 2 — Strategický rámec](#sekce-2--strategický-rámec)
- [Sekce 3 — Současný stav](#sekce-3--současný-stav)
- [Sekce 4 — Akvizice](#sekce-4--akvizice)
- [Sekce 5 — Aktivace](#sekce-5--aktivace)
- [Sekce 6 — Udržení](#sekce-6--udržení)
- [Sekce 7 — Doporučení](#sekce-7--doporučení)
- [Sekce 8 — Tržby](#sekce-8--tržby)
- [Sekce 9 — Roadmapa na 90 dní](#sekce-9--roadmapa-na-90-dní)
- [Sekce 10 — Výhled na 12 měsíců](#sekce-10--výhled-na-12-měsíců)
- [Sekce 11 — Marketingový operační stack](#sekce-11--marketingový-operační-stack)
- [Sekce 12 — Banka taktických nápadů](#sekce-12--banka-taktických-nápadů)
- [Sekce 13 — Měření, RACI, otevřená rozhodnutí, příloha](#sekce-13--měření-raci-otevřená-rozhodnutí-příloha)
- [Závěrečný řádek](#závěrečný-řádek)
- [Heuristiky pro jednotlivé sekce: „je tahle sekce hotová?“](#heuristiky-pro-jednotlivé-sekce-je-tahle-sekce-hotová)

---

## Titulní blok

```markdown
# {Klient} — Marketingový plán v1

**Připravil:** {Autor / jméno fCMO}
**Pro:** {Zakladatelé / vedení}
**Datum:** YYYY-MM-DD
**Stav:** Návrh v1 — k připomínkování týmem
```

---

## Sekce 1 — Shrnutí pro vedení

**Účel:** Převzít a sdílet. Zakladatel by měl jít tuto sekci bez úprav vložit do reportu pro board nebo e-mailu investorům.

**Délka:** 400–700 slov. Hutně.

**Struktura:**
1. **Rámec jednou větou.** Na co plán optimalizuje? Ne „víc tržeb“ — něco specifického pro tohoto klienta v této fázi.
2. **Tři velké sázky seřazené podle páky.** Každá je odstavec. Sázka = teze s vysokým přesvědčením o tom, kam má tým soustředit kapitál a pozornost.
3. **Jak realisticky vypadá dvanáct měsíců.** Odrážky. Věrohodný stav na konci horizontu plánu. Čitelné pro investory.
4. **Priority na 90 dní.** Číslovaný seznam. Šest (plus minus) kroků, které se spustí v prvním čtvrtletí.

**Poznámky k hlasu:**
- Odpovídej hlasu klienta
- Přímo, čitelně pro zakladatele, bez marketingové hantýrky
- Používej jména a čísla (konkrétní kanály, konkrétní metriky) — ne abstrakce
- Kompromisy pojmenuj explicitně, když na nich záleží

---

## Sekce 2 — Strategický rámec

**Účel:** Zhustit positioning, ICP, logiku byznys modelu a brand voice na jednu stránku, podle které se zorientuje kdokoli z týmu nebo nový zaměstnanec.

**Délka:** 800–1 500 slov.

**Struktura:**

### Co je {Firma}, jednou větou
Převzato z dokumentu o positioningu / seed decku / slov zakladatele.

### Kategorie, kterou si nárokujeme
Vytváří firma novou kategorii, předefinovává existující, nebo soutěží v definované kategorii? Pojmenuj ji. Rámec definující kategorii popiš ve 2–3 větách. Uveď zdroj (slova zakladatele, dokument o ICP atd.).

### Pro koho jsme (zhuštěné ICP)
Demografie / firmografie + deklarovaný vs. skutečný problém + co ve skutečnosti kupují. Hutně, 4–6 odrážek.

### Logika byznys modelu
Jak firma vydělává? Jaká je teorie unit economics získávání zákazníků? Jaká je teze zhodnocujícího se kanálu (pokud nějaká)? Převzato ze seed decku / finančního modelu / vyprávění zakladatele.

### Brand voice (nepřekročitelné)
Pokud má klient zdokumentovaná pravidla hlasu, vyjmenuj je. Slovník ANO / NE. Pravidla pro CTA. Tón. Hlavní metoda (iniciační, vysvětlující, příběhová atd.). Každá další sekce plánu je musí respektovat.

**Poznámky k hlasu:**
- Tato sekce je nejvíc „převzatá z existujících materiálů“ — positioning si nevymýšlej. Vynes na světlo to, co existuje.
- Pokud je positioning nejasný nebo si materiály odporují, označ to v otevřených rozhodnutích sekce 13.

---

## Sekce 3 — Současný stav

**Účel:** Ukotvit plán v realitě. Jaký je *dnes* tým, rozpočet, rozpracovaná a zaseknutá práce?

**Délka:** 1 000–2 000 slov.

**Struktura:**

### Složení týmu (přesah do marketingu)
Tabulka všech lidí s přesahem do marketingu:

| Osoba | Role | Přesah do marketingu |
|---|---|---|

Buď upřímný ohledně mezer. Pokud zatím neexistuje samostatný marketingový nábor, pojmenuj, kdy bude nutný a jakou roli má mít (viz `references/team-and-agency-model.md` — první nábor má být stratég ve tvaru π s titulem Manager nebo Lead, ne VP/CMO).

### Marketingový rozpočet (současný)
- Placená akvizice: X/měs.
- Nástrojový stack: seznam s odhadovanými náklady
- Retainery / fCMO: seznam
- Lidé: seznam
- Blended CAC: X (musí zahrnovat platy, náklady na obsah, nástroje, retainery — nejen výdaje za reklamu; výpočet viz `references/budget-planning.md`)
- Současné výdaje jako % ARR: X % (porovnej s rozpětím 5–40 %)

Uveď úroveň fáze financování, které to odpovídá (viz `references/funding-stage-unlocks.md`). Důsledek: co musí plán na 90 dní přinést *bez* pák, které vyžadují budoucí rozpočet.

### Fáze růstu SaaS
Pojmenuj současnou fázi: 0–10 tis. $ ARR / 10–100 tis. $ / 100 tis.–1 mil. $ / 1–10 mil. $ / 10 mil. $+. Každá fáze má vlastní hlavní omezení a převládající vzorec růstu (viz `references/growth-patterns.md`). Sekce 10 naplánuje přechod do další fáze. (U českých klientů uváděj ARR klidně v Kč; hranice fází přepočítej orientačně.)

### Co už je hotové (ocenit, pak na tom stavět)
Tabulka:

| Aktivum | Stav | Marketingová páka |
|---|---|---|

Tady se oceňují dřívější launche, PR momenty, obsahové pilíře, certifikace, významní uživatelé. **Kritické**: nepiš plán, který ignoruje práci, na kterou je tým hrdý.

### Co je rozpracované (napsané, ale nespuštěné)
Tabulka:

| Položka | Stav | Bloker |
|---|---|---|

Buď upřímný ohledně blokerů. Kde je blokerem „není čas“ nebo „chybí rozhodnutí“, patří to do otevřených rozhodnutí sekce 13.

### Co se zaseklo (a musí se tohle čtvrtletí rozhýbat)
Tabulka:

| Problém | Cena nečinnosti | Akce |
|---|---|---|

Zaseknuté věci jsou místa s největší pákou, na která se zaměřit v prvních týdnech plánu na 90 dní.

### Snímek hodnoticí rubriky
Obodovaný snímek 17 oblastí podle vestavěné rubriky současného stavu. Úplná rubrika a vodítka pro body viz `references/current-state-rubric.md`.

Pokud existuje dřívější obodovaný audit, vlož jeho body. Jinak hodnoť z dostupných materiálů a pod nadpis napiš „hodnoceno z materiálů“.

| # | Oblast | Body | Poznámka |
|---|---|---|---|
| 1 | Positioning | 0–5 | |
| 2 | Výzkum zákazníků | 0–5 | |
| ... | ... | ... | ... |
| 17 | Internacionalizace | 0–5 | |

**Celkem: X / 85 (Y %).** Pojmenuj *tvar* silných a slabých stránek — tento tvar je mezera, kterou zbytek plánu uzavírá.

**Poznámky k hlasu:**
- Upřímnost > uhlazenost. Pokud jsou metriky klienta špatné, pojmenuj je. Zakladatelé přes cukrování vidí.

---

## Sekce 4 — Akvizice

**Účel:** Odpovědět na „jak se o nás dozvídají cizí lidé?“. Zmapuj každý kanál: současný stav, plánované kroky, vynechané (s důvodem).

**Délka:** 1 000–1 800 slov.

**Struktura:**

### Současný stav
Stručně. Co dnes funguje, co ne, co data ukazují o mixu kanálů.

### Plán
Číslované „kroky“. Každý krok je odstavec (3–6 vět), který popisuje kanál, tezi a konkrétní práci. Běžné kroky:

- **Krok 1 — SEO (a obsah)** — Odkaž na SEO plán, pokud existuje (`seo/plan.md`). Jinak: průzkum klíčových slov, struktura pilířů a podstránek, rytmus obsahu. (V ČR zohledni Seznam.cz.)
- **Krok 2 — Optimalizace App Storu / Play Storu** (pro spotřebitelské aplikace) — přepis listingu, testy screenshotů, cílení klíčových slov v ASO.
- **Krok 3 — Kanály vedené zakladatelem** — LinkedIn pro B2B/SaaS, Twitter/X pro tech, Instagram pro spotřebitele. Rytmus, témata, vlastníci.
- **Krok 4 — Zesílení PR** — Co je kotvou důvěryhodnosti? Jak ji zesílit.
- **Krok 5 — Eventy (pokud dává smysl)** — Živé eventy, konference, webináře. Role v akvizici vs. aktivaci.
- **Krok 6 — Hardwarová / obchodní plocha (pokud dává smysl)** — e-shop na Shopify, Amazon, retail (v ČR Shoptet, Heureka, Zboží.cz).
- **Krok 7 — Podpora B2B prodeje** — případové studie, partnerské stránky, obsah pro konkrétní vertikály.
- **Krok 8 — Placená vrstva (až se odemkne rozpočet)** — Apple Search Ads, Meta, LinkedIn, Google (v ČR i Sklik). Odloženo do určené fáze financování.

### Akviziční kroky na 90 dní
Rozpis po týdnech, co se v prvním čtvrtletí spustí.

### Výhled akvizice na 12 měsíců
Cílový stav po čtvrtletích (Q1 / Q2 / Q3 / Q4).

### Skilly + nástroje
- **Skilly:** vyjmenuj relevantní skilly z repozitáře marketingových skillů (`seo-audit`, `ai-seo`, `ads`, `social`, `competitors` atd.)
- **MCP / API:** vyjmenuj napojení (Ahrefs API, GA4 MCP, Typefully MCP, Stripe MCP pro výpočty LTV atd.)

---

## Sekce 5 — Aktivace

**Účel:** Odpovědět na „když nás někdo vyzkouší, zažije něco, co ho přesvědčí?“.

**Délka:** 800–1 500 slov.

**Struktura:** Stejná jako u akvizice (Současný stav / Plán / 90 dní / 12 měsíců / Skilly + nástroje).

**Běžné kroky:**
- Opravy základů (rozbitá registrace, rozbité brány v onboardingu atd.)
- Testy / přestavba onboardingu (v této fázi často krok s největší pákou)
- Přepis listingu v App Storu (odkaz na akvizici)
- Pořadí spouštění lifecycle flow (kdy spustit onboardingové e-maily vs. počkat na stabilitu produktu)
- Revize paywallu + pricingu (často aktivace × tržby)

### Skilly + nástroje
`onboarding`, `signup`, `paywalls`, `copywriting`, `marketing-website-design`, `ab-testing` atd.

---

## Sekce 6 — Udržení

**Účel:** Odpovědět na „když někdo konvertuje, zůstane a prohloubí vztah?“.

**Délka:** 800–1 500 slov.

**Struktura:** Stejná jako výše.

**Běžné kroky:**
- Lifecycle e-mailová flow (po nákupu, neaktivní uživatelé, win-back) — v ČR/EU s platným souhlasem nebo v rámci výjimky pro stávající zákazníky (zákon č. 480/2004 Sb.)
- Centra předplatného / preferencí
- Sjednocení churnu (definice metrik se často napříč systémy neshodují)
- Aktivační cesty hardware → software (pro hybridní byznysy)
- Testy výchozího ročního tarifu (odkaz na tržby)

### Skilly + nástroje
`emails`, `churn-prevention`, `copywriting`, `paywalls` atd.

---

## Sekce 7 — Doporučení

**Účel:** Odpovědět na „přivádějí udržení uživatelé další, a za jakou cenu?“.

**Délka:** 500–1 200 slov.

**Struktura:** Stejná jako výše.

**Běžné kroky:**
- Spuštění ambasadorského / affiliate programu (pokud se lidé sami hlásí, začni s nimi)
- Momenty sdílení po zažití hodnoty zabudované v produktu
- Zesílení přes zakladatele (zakladatel jako doporučitel číslo nula)
- Dlouhodobá síť expertů / průvodců (Guides) / certifikovaných hostitelů
- Dárková flow (pro spotřebitelské produkty / hardware)

### Skilly + nástroje
`referrals`, `social`, `emails` (pro lifecycle ambasadorů), `copywriting` atd.

---

## Sekce 8 — Tržby

**Účel:** Odpovědět na „kolik účtujeme, kdo platí a jak se to zhodnocuje?“.

**Délka:** 500–1 200 slov.

**Struktura:** Stejná jako výše.

**Běžné kroky:**
- Audit pricingu (co se dnes skutečně účtuje vs. co je v ceníku?)
- Testy výchozího ročního tarifu
- Formalizace bundlů hardware → software (pro hybridní byznysy)
- Optimalizace obchodu / produktových stránek
- B2B případové studie + obchodní materiály
- Dlouhodobé zdroje hodnoty (licencování dat, enterprise expanze) — v 12měsíčním plánu označit, nerealizovat

### Unit economics
Povinná tabulka:

| Metrika | Hodnota | Poznámka |
|---|---|---|
| ARPC (průměrné měsíční tržby na zákazníka) | X | Ze Stripu / fakturace |
| Blended CAC | X | Zahrnuje všechny marketingové náklady, ne jen placené kanály |
| Roční míra udržení | X % | 1 − roční churn |
| LTV (hrubě) | X | ARPC × 12 / roční churn |
| LTV / CAC | X | Benchmark zdraví: > 3 |

Tyto hodnoty vstupují do rozpočtových výpočtů v sekci 10. Pokud některá z nich není známá, označ ji v sekci 13 jako hlavní otevřené rozhodnutí.

### Skilly + nástroje
`pricing`, `paywalls`, `sales-enablement`, `revops`, `ab-testing` atd.

---

## Sekce 9 — Roadmapa na 90 dní

**Účel:** Taktická exekuční vrstva. Každý krok se spustí v pojmenovaném týdnu a má vlastníka.

**Délka:** Tabulky, ne próza. Pokud možno by se měla vejít na jednu vytištěnou stránku.

**Struktura:** Čtyři sprinty po 2–3 týdnech:

### Týdny 1–2 — Odblokovat
Změny s nejvyšší jistotou a nejnižšími náklady. Odstranění věcí, které jsou rozbité.

| Krok | Fáze | Vlastník |
|---|---|---|

### Týdny 3–4 — Základy
Pilířová/základní práce. Konsolidace domén. První obsah. První spuštěná flow. První živé testy.

### Týdny 5–8 — Rychlost
Začíná práce, která se zhodnocuje. Rytmus obsahu. Opakované testy. Škálování kanálů.

### Týdny 9–12 — Kumulace
Kroky druhého řádu. Vrstvené taktiky. Příprava revize po 90 dnech.

---

## Sekce 10 — Výhled na 12 měsíců

**Účel:** Čtvrtletní milníky s explicitně pojmenovaným odemykáním schopností podle fáze financování, ukotvené v obhajitelném vzorci růstu.

**Délka:** Čtyři podsekce, jedna na čtvrtletí. ~250–400 slov každá. Plus krátký úvodní odstavec, který pojmenuje rozpočtovou metodu a vzorec růstu.

### Rámec (na začátku sekce 10)

Explicitně uveď:
- **Použitou rozpočtovou metodu.** Metoda 1 (podle tržeb, 5–40 % ARR) nebo metoda 2 (vzorec podle cíle). Viz `references/budget-planning.md`. Ukaž výpočet.
- **Celkový roční rozpočet** + experimentální rezervu (+10–20 %).
- **Výsledný cíl ARR na konci roku.** Poctivá prognóza, ne záruka — viz realita prognóz v `references/measurement-framework.md`.
- **Očekávaný vzorec růstu.** Lineární (předvídatelné přírůstky X MRR za měsíc), skokový (plató mezi záměrnými skoky), nebo vrstvené S-křivky. U firem se Series A+ financovaných VC ukotvi podle 3-3-2-2-2 a ukaž, jestli plán odpovídá, nebo vědomě volí jinou trajektorii. Viz `references/growth-patterns.md`.

### Struktura (pro každé čtvrtletí)

#### Q{N} — měsíce {X}–{Y}

**Stav financování:** {úroveň} podle `funding-stage-unlocks.md`

**Zaměření:** Jednovětové téma čtvrtletí.

**Výsledky na konci Q{N}:**
- Seznam výsledků v odrážkách (5–8 položek)

**Cíle KPI:** 3–5 konkrétních číselných cílů.

**Pozice na S-křivkách kanálu/produktu/trhu:** Které křivky rostou, které jsou v plató a která další se v tomto čtvrtletí připravuje (viz `growth-patterns.md` — princip vrstvení).

---

## Sekce 11 — Marketingový operační stack

**Účel:** Rozlišovací prvek fCMO. Ukázat, jak malý tým + agentní nástroje realizují plán bez náboru na každý kanál.

**Délka:** Tabulky + krátké vysvětlení.

**Struktura:**

### Teze
1–2 odstavce, které vysvětlí princip: malý tým + knihovna marketingových skillů + MCP integrace = výkon většího týmu.

### Skilly přiřazené k fázím AARRR

| Fáze | Hlavní skilly | Podpůrné skilly |
|---|---|---|
| Akvizice | (seznam) | (seznam) |
| Aktivace | (seznam) | (seznam) |
| Udržení | (seznam) | (seznam) |
| Doporučení | (seznam) | (seznam) |
| Tržby | (seznam) | (seznam) |
| Průřezové | (seznam) | (seznam) |

### MCP / API přiřazené k fázím

| Fáze | Existující napojení | Nástrojová vrstva fCMO |
|---|---|---|

### Konkrétní příklad
Vyber jeden provozní moment, který dokazuje, že stack funguje (např. „Customer.io MCP umožnil netechnickému zakladateli napsat flow živě na kickoff hovoru“). Ukotvi abstraktní tvrzení v konkrétní události.

### Odemykání schopností podle fáze financování

| Fáze | Lidé | Nástroje | Aktivní kanály |
|---|---|---|---|
| (současná) | (seznam) | (seznam) | (seznam) |
| (další kolo) | (rozdíl) | (rozdíl) | (rozdíl) |
| ... | ... | ... | ... |

### Model týmu a agentur (RACI)

Uplatni princip z `references/team-and-agency-model.md`: strategie ve firmě, exekuce často outsourcovaná.

| Funkce | Vlastní (interní strategická role) | Provádí (individuální přispěvatel / kontraktor / agentura) |
|---|---|---|
| Growth marketing (motor poptávky) | | |
| Produktový marketing (motor příběhu) | | |
| Content marketing (motor důvěry) | | |

Pokud týmu u některé z těchto funkcí chybí strategický vlastník, prvním krokem plánu na 90 dní (sekce 9) by měl být nábor — titul Manager nebo Lead, pokud možno ve tvaru π, ne VP/CMO.

Pokud je mezerou kapacita na exekuci, uveď do příslušné buňky kontraktora nebo malou specializovanou agenturu místo stávajícího člena týmu.

Čerpej z `references/funding-stage-unlocks.md`.

---

## Sekce 12 — Banka taktických nápadů

**Účel:** Přiřadit všech 139 nápadů ze skillu `marketing-ideas` k fázím AARRR se stavem specifickým pro klienta.

**Délka:** Dlouhá — tabulky mohou mít snadno 150+ řádků.

**Struktura:**

### Úvodní odstavec
Vysvětli křížový přehled: sekce 4–8 předepisují, co *se dělá*. Tato sekce mapuje, co *je možné*.

### Legenda stavů

- **Teď (Q1)** — už je v plánu na 90 dní
- **Q2** — vrstva po položení základů
- **Q3+** — expanze po uzavření seedu nebo po GA
- **Q4+** — dlouhodobá hra
- **Vynechat / mimo značku** — neslučitelné s brand voice nebo byznys modelem

### 12.1 Nápady pro akvizici

Podle stavu (Teď / Q2 / Q3+ / Q4+ / Vynechat) tabulky relevantních nápadů z marketing-ideas podle čísla.

| # | Nápad | Poznámka ke klientovi |
|---|---|---|

### 12.2 Nápady pro aktivaci
### 12.3 Nápady pro udržení
### 12.4 Nápady pro doporučení
### 12.5 Nápady pro tržby
### 12.6 Průřezové nápady / základ značky

### Shrnutí banky nápadů
- Počty podle fází AARRR
- Počty vynechaných, se zdůvodněním
- Kolik % dostupné taktické plochy plán pokrývá
- Co to dokazuje o fázi klienta

Jako zdroj pravdy pro přiřazení použij `references/idea-cross-reference.md`. Při psaní uplatni filtry specifické pro klienta (brand voice některé vyloučí; fáze financování posune načasování jiných).

---

## Sekce 13 — Měření, RACI, otevřená rozhodnutí, příloha

**Účel:** Provozní závěr. Definovat, jak se plán měří, kdo co vlastní, co je ještě TBD a kde najít podrobnější dokumenty.

**Struktura:**

### Měření — metriky, na kterých záleží

**North-star metrika (navrhovaná):** Jedna metrika, která zachycuje tezi byznys modelu. U Quietude to byl poměr blended LTV k blended CAC; u B2B SaaS to může být NRR × NPS; u marketplace take rate × měsíčně transagující uživatelé. Udělej ji specifickou pro firmu.

**Předstihové ukazatele podle fáze AARRR:** Tabulka:

| Fáze | Předstihové ukazatele |
|---|---|
| Akvizice | ... |
| Aktivace | ... |
| Udržení | ... |
| Doporučení | ... |
| Tržby | ... |

**Rytmus revizí:**
- Týdně: kdo se s kým synchronizuje a o čem
- Měsíčně: kdo co reviduje
- Čtvrtletně: spouštěč překalibrace plánu

### RACI

| Oblast | Responsible (provádí) | Accountable (odpovídá) | Consulted (konzultován) | Informed (informován) |
|---|---|---|---|---|

Běžné oblasti: strategický plán, brand voice, implementace aplikace/produktu, lifecycle, SEO obsah, App Store, sociální sítě vedené zakladatelem, eventy, ambasadoři, B2B prodej, pricing, příběh pro investory, budoucí nábory.

### Otevřená rozhodnutí, která blokují plán

Seřazená podle dopadu. Každé obsahuje: název + dopad + co je blokované.

1. (největší dopad) ...
2. ...
8. (nejmenší dopad) ...

### Příloha — odkazy na podrobnější dokumenty

**Publikované v tomto repozitáři / sdílené s týmem:** {relativní cesty k dokumentům ve sdíleném repozitáři}

**Strategický kontext od zakladatele** (interní znalostní báze): {názvy dokumentů, ke kterým má tým přístup mimo repozitář plánu}

**Pracovní návrhy fCMO** (zatím nepublikované): {názvy + jak k nim získat přístup od autora}

---

## Závěrečný řádek

```markdown
*{Klient} — Marketingový plán v1. Připravil {Autor}, {Datum}. K připomínkování a diskusi v týmu.*
```

---

## Heuristiky pro jednotlivé sekce: „je tahle sekce hotová?“

- **Sekce 1** — Čtenář mimo Quietude (resp. mimo firmu klienta) by z ní sám pochopil růstovou tezi firmy.
- **Sekce 2** — Pravidla brand voice jsou dost explicitní, aby se jimi mohl řídit každý nový copywriter.
- **Sekce 3** — Všechny „rozpracované“ položky mají vlastníka a pojmenovaný bloker.
- **Sekce 4–8** — Každý krok uvádí skill (`some-skill`) a nástroj (Customer.io MCP / Stripe MCP / Ahrefs atd.).
- **Sekce 9** — Každý řádek má vlastníka.
- **Sekce 10** — Každé čtvrtletí explicitně uvádí fázi financování.
- **Sekce 11** — Alespoň jeden konkrétní provozní příklad dokazuje tezi o stacku.
- **Sekce 12** — Seznam vynechaných má zdůvodnění, ne jen absenci.
- **Sekce 13** — North-star metrika je specifická pro tuto firmu (ne obecný „růst ARR“).
