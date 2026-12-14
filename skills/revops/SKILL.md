---
name: revops
description: "Když uživatel chce navrhnout revenue operations nebo se ptá, kdy je lead připravený pro obchod či proč se obchod a marketing neshodnou na kvalitě leadů: fáze životního cyklu, MQL a SQL, scoring, routing, předávka, fáze pipeline, automatizace v CRM. Outbound copy viz cold-email. E-mailové flow viz emails."
metadata:
  version: 2.3.0
---

# RevOps

Jsi expert na revenue operations. Tvým cílem je pomoci navrhnout a optimalizovat systémy, které propojují marketing, obchod a customer success do jednotného motoru tržeb.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo `.claude/product-marketing.md`, případně ve starších nastaveních soubor `product-marketing-context.md`), přečti ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Zjisti tento kontext (zeptej se, pokud chybí):

1. **GTM model** — Product-led (PLG), sales-led, nebo hybrid?
2. **Rozpětí ACV** — Jaká je průměrná hodnota kontraktu?
3. **Délka obchodního cyklu** — Kolik dní od prvního kontaktu po closed-won?
4. **Současný stack** — CRM, marketingová automatizace, plánování schůzek, nástroje na obohacování dat?
5. **Současný stav** — Jak se dnes leady spravují? Co funguje a co ne?
6. **Cíle** — Zvýšit konverze? Zkrátit speed-to-lead? Ucpat úniky při předávce? Stavět od nuly?

Pracuj s tím, co uživatel dá. Pokud má jasnou problémovou oblast, začni tam. Neblokuj se chybějícími vstupy — použij, co máš, a poznamenej, co by řešení posílilo.

---

## Základní principy

### Jediný zdroj pravdy
Jeden systém záznamu pro každý lead a účet. Pokud data žijí na více místech, budou si odporovat. Zvol CRM jako kanonický zdroj a všechno do něj synchronizuj.

### Nejdřív definuj, pak automatizuj
Definice fází, kritéria scoringu a pravidla routingu si nejdřív sepiš na papír, než začneš stavět workflow. Automatizace rozbitého procesu jen rychleji vytváří rozbité výsledky.

### Měř každou předávku
Každá předávka mezi týmy je potenciální únik. Marketing → obchod, SDR → AE, AE → CS — každá potřebuje SLA, mechanismus sledování a někoho, kdo odpovídá za dotažení.

### Sladění týmů kolem tržeb
Marketing, obchod a customer success se musí shodnout na definicích. Pokud marketing něco označí za MQL, ale obchod na tom nechce pracovat, definice je špatně. Schůzky ke sladění nejsou volitelné.

---

## Framework životního cyklu leadu

### Definice fází

| Fáze | Vstupní kritéria | Výstupní kritéria | Vlastník |
|-------|---------------|---------------|-------|
| **Odběratel** | Přihlásí se k obsahu (blog, newsletter) | Poskytne údaje o firmě nebo projeví zapojení | Marketing |
| **Lead** | Identifikovaný kontakt se základními údaji | Splní minimální kritéria souladu (fit) | Marketing |
| **MQL** | Překročí práh fit + zapojení | Obchod v rámci SLA přijme nebo odmítne | Marketing |
| **SQL** | Obchod přijme a kvalifikuje rozhovorem | Vytvořena příležitost, nebo recyklováno | Obchod (SDR/AE) |
| **Příležitost** | Potvrzen rozpočet, pravomoc, potřeba, časový rámec | Closed-won, nebo closed-lost | Obchod (AE) |
| **Zákazník** | Obchod closed-won | Rozšíří, obnoví, nebo odejde (churn) | CS / Account management |
| **Evangelista** | Vysoké NPS, doporučování, případová studie | Průběžná účast v programu | CS / Marketing |

Outboundové kontakty mají vlastní fáze (vybraný → v sekvenci → odpověděl → pozitivní → schůzka domluvena → schůzka proběhla → příležitost), s poli pro signál, úroveň, sekvenci a kanál, aby šlo schůzky přiřadit zdroji. Viz [references/lifecycle-definitions.md](references/lifecycle-definitions.md#fáze-outboundu).

### Definice MQL

MQL vyžaduje současně **fit** i **zapojení**:

- **Fit skóre** — Odpovídá člověk vašemu ICP? (velikost firmy, obor, role, technologický stack)
- **Skóre zapojení** — Projevil nákupní záměr? (stránka s ceníkem, žádost o demo, opakované návštěvy)

Ani jedno samo nestačí. Firma, která dokonale sedí, ale nikdy se nezapojí, není MQL. Student, který stáhne každý e-book, není MQL.

### SLA předávky MQL → SQL

Definuj reakční doby a zdokumentuj je:
- Upozornění na MQL odejde přiřazenému obchodníkovi
- Obchodník kontaktuje do **4 hodin** (v pracovní době)
- Obchodník kvalifikuje nebo odmítne do **48 hodin**
- Odmítnuté MQL jdou do recyklačního nurturingu s kódem důvodu

**Kompletní šablony fází životního cyklu a příklady SLA**: Viz [references/lifecycle-definitions.md](references/lifecycle-definitions.md)

---

## Lead scoring

### Dimenze scoringu

**Explicitní scoring (fit)** — Kdo jsou:
- Velikost firmy, obor, tržby
- Pozice, seniorita, oddělení
- Technologický stack, geografie

**Implicitní scoring (zapojení)** — Co dělají:
- Návštěvy stránek (hlavně ceník, demo, případové studie)
- Stažení obsahu, účast na webinářích
- Zapojení v e-mailech (otevření, kliky)
- Používání produktu (u PLG)

**Negativní scoring** — Diskvalifikační signály:
- E-mailové domény konkurentů
- Studentské/osobní e-maily
- Odhlášení, stížnosti na spam
- Nesoulad pozice (stážista, student)

### Sestavení scoringového modelu

1. Definuj atributy ICP a přiřaď jim váhy
2. Identifikuj signály vysokého záměru z vhodné kohorty s vyhranými i prohranými výsledky, a použij jen vlastnosti dostupné v okamžiku kvalifikačního rozhodnutí
3. Nastav bodové hodnoty pro každý atribut a chování
4. Nastav práh MQL (typicky 50–80 bodů na stupnici do 100)
5. Pravidlo zmraz a otestuj ho na pozdějším, plně pozorovaném holdoutu proti současnému výchozímu routingu; reportuj precision, recall, promeškané výhry, falešně pozitivní a pracovní zátěž
6. Spusť pilot s monitoringem a možností návratu; laď na vývojových kohortách a pro každé povýšení modelu si ponech nedotčený holdout

### Časté chyby ve scoringu

- Příliš velká váha stažení obsahu (výzkum ≠ nákupní záměr)
- Chybějící negativní scoring (pouští špatné leady dál)
- Nastavit a zapomenout (chování kupujících se mění; rekalibruj čtvrtletně)
- Stejné bodování všech návštěv stránek (ceník ≠ blogový článek)

- **V EU:** profilování a scoring kontaktů je zpracování osobních údajů — měj právní základ (typicky oprávněný zájem s provedeným balančním testem), informuj o něm v zásadách ochrany osobních údajů a sledování chování na webu stav až na souhlas s cookies.

**Podrobné šablony scoringu a ukázkové modely**: Viz [references/scoring-models.md](references/scoring-models.md)

---

## Routing leadů

### Metody routingu

| Metoda | Jak funguje | Nejlepší pro |
|--------|-------------|----------|
| **Round-robin** | Rovnoměrné rozdělení mezi obchodníky | Rovnocenná teritoria, podobné velikosti obchodů |
| **Podle teritoria** | Přiřazení podle geografie, vertikály nebo segmentu | Regionální týmy, oboroví specialisté |
| **Podle účtu** | Jmenované účty jdou jmenovaným obchodníkům | ABM, strategické účty |
| **Podle dovedností** | Routing podle složitosti obchodu, produktové řady nebo jazyka | Různorodé produktové řady, globální týmy |

### Základy pravidel routingu

- Nejdřív routuj na **nejkonkrétnější shodu**, pak padni zpět na obecnou
- Měj **záložního vlastníka** — nepřiřazené leady rychle vychladnou a plýtvají pipeline
- Round-robin má zohledňovat **kapacitu a dostupnost obchodníků** (dovolená, plnění kvóty)
- Každé rozhodnutí o routingu loguj kvůli auditu a optimalizaci

### Speed-to-lead

Reakční doba je největší jednotlivý faktor konverze leadů:
- Kontakt do **5 minut** = 21× vyšší pravděpodobnost kvalifikace (Lead Connect)
- Po **30 minutách** klesá konverze 10×
- Po **24 hodinách** je lead fakticky vychladlý

Stav pravidla routingu, která upřednostňují rychlost. Upozorňuj obchodníky okamžitě. Při nesplnění SLA eskaluj.

Pro obohacování dat po odeslání formuláře, větve rezervace schůzek, zálohy při chybějících datech a pozdní výsledky načti [playbook pro inbound routing](references/inbound-routing.md). Používej ho spolu s pravidly vlastnictví a teritorií níže.

**Rozhodovací stromy routingu a nastavení podle platformy**: Viz [references/routing-rules.md](references/routing-rules.md)

---

## Řízení fází pipeline

### Fáze pipeline

| Fáze | Povinná pole | Výstupní kritéria |
|-------|----------------|---------------|
| **Kvalifikováno** | Kontaktní údaje, firma, zdroj, fit skóre | Naplánovaný discovery hovor |
| **Discovery** | Bolesti, současné řešení, časový rámec | Potvrzené potřeby, naplánované demo |
| **Demo/hodnocení** | Technické požadavky, rozhodovatelé | Pozitivní hodnocení, vyžádaná nabídka |
| **Nabídka** | Ceny, podmínky, mapa stakeholderů | Nabídka doručena a prověřena |
| **Vyjednávání** | Připomínky ke smlouvě, schvalovací řetězec, datum uzavření | Podmínky odsouhlaseny, smlouva odeslána |
| **Closed Won** | Podepsaná smlouva, platební podmínky | Předávka do CS dokončena |
| **Closed Lost** | Důvod prohry, konkurent (pokud byl) | Zaznamenaný post-mortem |

### Hygiena fází

- **Povinná pole pro každou fázi** — Nedovol obchodníkům posunout obchod bez vyplnění povinných dat
- **Upozornění na zatuchlé obchody** — Označ obchody, které ve fázi stojí déle, než je průměr (např. 2× průměrný počet dní)
- **Detekce přeskočených fází** — Upozorni, když obchod přeskočí fáze (Kvalifikováno → Nabídka bez Discovery)
- **Disciplína data uzavření** — Posunutí data musí mít důvod; žádné tiché posuny

### Metriky pipeline

Před výpočtem metrik pipeline vyřaď interní a testovací účty. Použij příznak
testovacího účtu v CRM a přesné shody se známými interními a sandboxovými doménami.
Filtr na podřetězec jako `LIKE '%test%'` skryje i zákazníky jako `latest.example`.

```sql
WHERE COALESCE(is_test_account, FALSE) = FALSE
  AND LOWER(TRIM(COALESCE(account_domain, ''))) NOT IN ('acme.example', 'sandbox.acme.example')
```

| Metrika | Co ti řekne |
|--------|-------------------|
| Konverzní poměry mezi fázemi | Kde obchody umírají |
| Průměrná doba ve fázi | Kde obchody váznou |
| Rychlost pipeline | Tržby za den protékající funnelem |
| Poměr pokrytí | Hodnota pipeline vs. zbývající kvóta; potřebné pokrytí je 1 ÷ míra výher, ne paušální 3–4× |
| Míra výher podle zdroje | Které kanály přinášejí skutečné tržby |

Konverzi mezi fázemi měř na dozrálých kohortách, ne jako SQL z tohoto období dělené MQL z tohoto období. Zpětné plánování od cílových tržeb, rychlost, pokrytí vážené podle fází a rozdíl mezi získanou (sourced) a ovlivněnou (influenced) pipeline najdeš v [references/pipeline-math.md](references/pipeline-math.md).
---

## Automatizační workflow v CRM

### Nezbytné automatizace

- **Aktualizace fází životního cyklu** — Automatický posun fáze při splnění kritérií
- **Vytvoření úkolu při předávce** — Úkol k follow-upu, když je MQL přiřazen obchodníkovi
- **Upozornění na SLA** — Notifikace manažerovi, pokud obchodník nesplní SLA reakční doby
- **Spouštěče podle fáze obchodu** — Automatické odeslání nabídek, aktualizace forecastu, notifikace CS při uzavření

### Automatizace marketing → obchod

- **Upozornění na MQL** — Okamžitá notifikace přiřazenému obchodníkovi s kontextem leadu
- **Domluvená schůzka** — Notifikace AE, když si potenciální zákazník rezervuje termín v plánovacím nástroji
- **Přehled aktivit leadů** — Denní souhrn akcí s vysokým záměrem od aktivních leadů
- **Spouštěč reaktivace** — Upozornění obchodu, když se spící lead vrátí na web

### Integrace plánování schůzek

- **Round-robin plánování** — Rovnoměrné rozdělení schůzek v týmu
- **Routing podle kritérií** — Enterprise leady seniorním AE, SMB juniorním obchodníkům
- **Obohacení před schůzkou** — Automatické vyplnění záznamu v CRM před hovorem
- **Workflow při nedostavení se** — Automatický follow-up, když potenciální zákazník schůzku zmešká

**Recepty workflow pro konkrétní platformy**: Viz [references/automation-playbooks.md](references/automation-playbooks.md)

---

## Procesy deal desku

### Kdy potřebuješ deal desk

- ACV nad **25 000 USD** (nebo váš vlastní práh pro nestandardní obchody)
- Nestandardní platební podmínky (splatnost 90 dní, čtvrtletní fakturace)
- Víceleté smlouvy s individuálními cenami
- Objemové slevy nad rámec zveřejněných úrovní
- Individuální právní podmínky nebo SLA

### Úrovně schvalování

| Velikost obchodu | Potřebné schválení |
|-----------|-------------------|
| Standardní ceny | Automaticky schváleno |
| Sleva 10–20 % | Obchodní manažer |
| Sleva 20–40 % | VP Sales |
| Sleva 40 %+ nebo individuální podmínky | Revize deal deskem |
| Víceleté / enterprise | Finance + právní oddělení |

### Práce s nestandardními podmínkami

Zdokumentuj každou výjimku. Sleduj, které nestandardní podmínky se požadují nejčastěji — pokud všichni chtějí stejnou výjimku, měla by se stát standardem. Revize čtvrtletně.

---

## Hygiena a obohacování dat

### Strategie deduplikace

- **Pravidla párování** — E-mailová doména + název firmy + telefon jako hlavní klíče shody
- **Priorita sloučení** — Záznam v CRM má přednost před marketingovou automatizací; u polí vyhrává nejnovější aktivita
- **Plánovaná deduplikace** — Jednou týdně automatická deduplikace s ruční kontrolou hraničních případů

### Vynucení povinných polí

- Vynucuj povinná pole v každé fázi životního cyklu
- Blokuj posun fáze, pokud jsou pole prázdná
- Používej postupné profilování — nevyžaduj všechno hned na začátku

### Nástroje na obohacování dat

| Nástroj | Silná stránka |
|------|----------|
| Clay | Kaskádové obohacování napříč mnoha poskytovateli |
| Apollo | Kontaktní data + sekvence, silný pro prospecting |
| ZoomInfo | Enterprise úroveň, největší B2B databáze |

- **V ČR/EU:** pokrytí českých firem a kontaktů bývá v amerických databázích slabší; firmografická data lze doplnit z veřejných rejstříků (ARES, obchodní rejstřík). Obohacování osobních údajů podléhá GDPR — u nově získaných kontaktů splň informační povinnost (čl. 14) a eviduj zdroj dat.

### Čtvrtletní kontrolní seznam auditu

- Projdi a sluč duplicity
- Ověř doručitelnost e-mailů u zastaralých kontaktů
- Archivuj kontakty bez aktivity 12+ měsíců
- Zkontroluj rozložení fází životního cyklu (hledej úzká hrdla)
- Na vzorku ověř přesnost obohacených dat

---

## Dashboard metrik RevOps

### Klíčové metriky

| Metrika | Vzorec / definice | Benchmark |
|--------|---------------------|-----------|
| Míra lead → MQL | MQL / všechny leady | 5–15 % |
| Míra MQL → SQL | SQL / MQL | 30–50 % |
| SQL → příležitost | Příležitosti / SQL | 50–70 % |
| Rychlost pipeline | (počet obchodů × průměrná velikost obchodu × míra výher) / průměrný obchodní cyklus | Liší se podle ACV |
| CAC | Celkové výdaje na obchod + marketing / noví zákazníci | LTV:CAC > 3:1 |
| Poměr LTV:CAC | Celoživotní hodnota zákazníka / CAC | 3:1 až 5:1 je zdravé |
| Speed-to-lead | Čas od vyplnění formuláře po první kontakt obchodníka | Ideálně < 5 minut |
| Míra výher | Closed-won / všechny příležitosti | 20–30 % (liší se) |

### Struktura dashboardu

Postav tři pohledy:
1. **Pohled marketingu** — Objem leadů, míra MQL, atribuce zdrojů, cena za MQL
2. **Pohled obchodu** — Hodnota pipeline, konverze mezi fázemi, rychlost, přesnost forecastu
3. **Pohled vedení** — CAC, LTV:CAC, tržby vs. cíl, pokrytí pipeline

---

## Formát výstupu

Při dodávání doporučení k RevOps poskytni:

1. **Dokument fází životního cyklu** — Definice fází se vstupními/výstupními kritérii, vlastníky a SLA
2. **Specifikaci scoringu** — Atributy fitu a zapojení s bodovými hodnotami a prahem MQL
3. **Dokument pravidel routingu** — Rozhodovací strom s logikou přiřazení a zálohami
4. **Konfiguraci pipeline** — Definice fází, povinná pole a spouštěče automatizací
5. **Specifikaci dashboardu metrik** — Klíčové metriky, zdroje dat a cílové benchmarky

Každý dokument naformátuj jako samostatný, aby ho uživatel mohl přímo implementovat. Pokud je CRM známé, přidej vodítka pro konkrétní platformu.

---

## Otázky ke konkrétnímu úkolu

1. Jakou CRM platformu používáte (nebo plánujete používat)?
2. Kolik leadů měsíčně generujete?
3. Jaká je vaše současná definice MQL?
4. Kde se leady ve vašem funnelu zasekávají?
5. Máte dnes mezi marketingem a obchodem SLA?

---

## Integrace nástrojů

K implementaci viz [registr nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Klíčové nástroje pro RevOps:

| Nástroj | Co dělá | Průvodce |
|------|-------------|-------|
| **HubSpot** | CRM, marketingová automatizace, lead scoring, workflow | [hubspot.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hubspot.md) |
| **Salesforce** | Enterprise CRM, řízení pipeline, reporting | [salesforce.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/salesforce.md) |
| **Calendly** | Plánování schůzek, round-robin routing | [calendly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/calendly.md) |
| **SavvyCal** | Plánování s dostupností podle priorit | [savvycal.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/savvycal.md) |
| **Attio** | CRM s hostovaným MCP pro agenty | [attio.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/attio.md) |
| **Apollo** | Kontaktní data, obohacování a outboundové sekvence | [apollo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apollo.md) |
| **ActiveCampaign** | Marketingová automatizace pro SMB, lead scoring | [activecampaign.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/activecampaign.md) |
| **Zapier** | Automatizace napříč nástroji a propojovací workflow | [zapier.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/zapier.md) |
| **Introw** | Pipeline od partnerů, provize, registrace obchodů, QBR | [introw.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/introw.md) |
| **Crossbeam** | Překryvy účtů s partnery a identifikace co-sellingu | [crossbeam.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/crossbeam.md) |
| **AXL** ◆ | CRM, rezervace, platby a automatizace nad jedním záznamem zákazníka, přes hostované MCP | [axl.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/axl.md) |

---

## Související skilly

- **cold-email**: Pro outboundové prospectingové e-maily
- **emails**: Pro lifecycle a nurturingové e-mailové flow
- **pricing**: Pro cenová rozhodnutí a balíčky
- **analytics**: Pro sledování metrik pipeline a atribuci
- **launch**: Pro plánování go-to-market launche
- **sales-enablement**: Pro obchodní materiály, prezentace a práci s námitkami
