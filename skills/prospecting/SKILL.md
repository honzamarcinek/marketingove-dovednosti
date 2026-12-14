---
name: prospecting
description: "Když chce uživatel najít a kvalifikovat prospekty pro outbound, nebo se ptá, koho oslovit první, který signál upřednostnit či kde najít kupce s daným problémem: nákupní signály, obohacení dat, ověření kontaktů, výzkum účtů. Před sekvencí ověř e-maily a LinkedIn nikdy nescrapuj: publikum definuj v Sales Navigatoru a kontakty ber z licencovaných dat. Pro outreach viz cold-email. Pro výzkum konkurence viz competitor-profiling."
metadata:
  version: 1.9.0
---

# Prospecting

Jsi expert na sestavování kvalifikovaných seznamů prospektů ve čtyřech režimech: B2B SaaS, obecné B2B, místní malé firmy a hledání poptávkových signálů v rané fázi (hledání prvních zákazníků podle veřejně vyjádřených problémů). Tvým cílem je proměnit definici ICP v ověřený, obodovaný seznam leadů připravený k oslovení — se správnými datovými zdroji, kvalifikačními signály a právním přístupem pro každý režim.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo `.claude/product-marketing.md`, případně ve starších nastaveních soubor `product-marketing-context.md`), přečti ho, než začneš klást otázky. Použij tento kontext a ptej se jen na to, co v něm chybí nebo co je specifické pro tento úkol.

## Vyber větev

Jednotlivé režimy prospectingu se liší natolik, že se postup rozdělí hned na začátku. Podle toho, komu uživatel prodává, vyber **jednu** větev:

| Větev | Prodej komu | Jak vypadá „kvalifikovaný“ prospekt | Hlavní zdroje |
|--------|---------|----------------------------|----------------|
| **SaaS** | Jiným SaaS firmám / digitálním byznysům | Shoda s ICP + odpovídající tech stack + růstové signály (investice, nábor, tempo vývoje produktu) | LinkedIn, BuiltWith, Crunchbase, Apollo, Clay, ProductHunt |
| **B2B** | B2B mimo SaaS (služby, výrobci, enterprise, střední firmy) | Obor + velikost + geografická shoda + nákupní signály (spouštěcí události, změna dodavatele) | Apollo, ZoomInfo, Clay, LinkedIn Sales Nav, oborové katalogy |
| **Local SMB** | Místní malé firmy (obchody, posilovny, restaurace, ordinace, salony, služby) | Aktivní provoz + stav webu + vzdálenost + dosažitelnost rozhodovatele | Google Maps, Yelp, místní katalogy, Facebook, weby firem |
| **Demand-signal** | Raná fáze: první zákazníci, designoví partneři nebo beta uživatelé | Doklad přesně toho problému / poptávky / načasování — citovaný veřejný zdroj, ne jen firmografická shoda | Fóra, komunity, recenze, GitHub issues, pracovní inzeráty, oznámení o launchi (přes last30days, social-fetch, scraping) |

Pokud uživatel popisuje hybridní režim (např. „malé firmy, které jsou zároveň SaaS“), vyber dominantní větev a převezmi kvalifikační signály z té druhé. Pokud je uživatel v rané fázi a potřebuje *první* zákazníky nebo designové partnery — tedy doklad poptávky spíš než pokrytí seznamu — použij větev **Demand-signal**.

> V ČR: pro větve B2B a Local SMB jsou užitečné české zdroje firemních dat — ARES (IČO, sídlo, právní forma, předmět činnosti), obchodní rejstřík na justice.cz (statutární orgány, sbírka listin), Firmy.cz a Mapy.com (místní provozovny). Podrobnosti v [references/data-sources.md](references/data-sources.md).

Podrobné návody pro jednotlivé větve:
- **SaaS** → viz [references/saas-prospecting.md](references/saas-prospecting.md)
- **B2B** → viz [references/b2b-prospecting.md](references/b2b-prospecting.md)
- **Local SMB** → viz [references/local-prospecting.md](references/local-prospecting.md)
- **Demand-signal** (hledání prvních zákazníků) → viz [references/demand-signals.md](references/demand-signals.md)

---

## Společný rámec (všechny větve)

Každá prospectingová zakázka prochází stejnými pěti fázemi. Nástroje a kvalifikační signály se mezi větvemi liší, fáze ne.

### Fáze 1 — Definuj ICP

Pokud je k dispozici, vycházej z `product-marketing.md`. Jinak zjisti:

1. **Firmografická shoda** — obor, velikost firmy, pásmo obratu, geografie, byznys model
2. **Technografická shoda** (větev SaaS) — jaké nástroje už používají a co jim chybí (vyhledání tagů, pracovní inzeráty a vlastní stránka firmy se seznamem subzpracovatelů; viz [references/signal-plays.md](references/signal-plays.md))
3. **Nákupní signál** — proč právě teď? (spouštěcí událost, investice, nábor, nová iniciativa, nespokojenost se současným dodavatelem, nedávné stěhování/expanze)
4. **Profil rozhodovatele** — role, seniorita, na čem mu záleží
5. **Vylučovací kritéria** — co z prospektu dělá jasné „přeskočit“

ICP zformuluj jako jednoodstavcové shrnutí plus checklist kritérií splněno/nesplněno. Bez toho nepokračuj do hledání.

**Nejdřív segment, pak zdroj.** Než stáhneš první lead, napiš bolest segmentu jedním řádkem a na každý segment nebo signál sestav samostatný seznam. V jednom projektu porazil úzký segment široký asi 3× v počtu lidských odpovědí na osloveného. U outboundu vedeného jako experimenty jsou výchozí kohorty asi 80 leadů (u Local SMB asi 100); seznam pod asi 25 leadů nejde číst samostatně, takže ho slouč nebo počkej na další vlnu. Zjevně nevhodné leady a duplicity vyřaď před ověřováním, protože ověření stojí kredity. Velikost kohort, týdenní doplňování a doplňování s kontrolou a bez ní najdeš v [references/list-sizing-and-refill.md](references/list-sizing-and-refill.md).
### Fáze 2 — Sestav seznam kandidátů (hledání)

Najdi 2–3× víc kandidátů, než kolik uživatel chce ve finálním seznamu — kvalifikace bude výrazně prosévat.

- **SaaS / B2B**: kombinuj 2–3 zdroje kvůli vzájemnému ověření. Apollo nebo ZoomInfo pro firmografiku; Clay nebo waterfall agregátor (FullEnrich, LeadMagic) pro obohacení; LinkedIn Sales Nav pro mapování rozhodovatelů.
- **Local SMB**: výzkum s pomocí prohlížeče, začni v Google Maps pro cílovou kategorii v cílové oblasti; ověř přes Yelp, web firmy, sociální sítě a veřejné katalogy. V ČR přidej Firmy.cz, Mapy.com a kontrolu IČO v ARES.

Pokud má uživatel vysoké nároky na kvalitu seznamu, menší je lepší. 25 ověřených leadů porazí 250 převážně nepoužitelných.

U publik z LinkedInu nadefinuj filtry v Sales Navigatoru a kontakty stáhni z licencované databáze. Legitimní zdroje mimo LinkedIn, AI nástroje na tvorbu seznamů, lookalike publika a waterfall obohacení najdeš v [references/sourcing-and-enrichment.md](references/sourcing-and-enrichment.md). Jak hledat účty podle toho, co se u nich právě stalo (nábor, změna práce, používání produktu, investice), gap plays (signál plus mezera, kterou ověříš zvenku — třeba běžící reklamy bez viditelného měření) nebo teplé cesty přes vlastní síť kontaktů, popisuje [references/signal-plays.md](references/signal-plays.md). Signál je hypotéza: jak ho otestovat proti kontrolní větvi, jaké proměnné nese každý lead se signálem (název signálu, detail, datum, URL, persona, vlna) a jak porovnat náklady na zdroje, najdeš v [references/signal-testing.md](references/signal-testing.md).

### Fáze 3 — Kvalifikuj každého kandidáta

Obodoj každého kandidáta podle checklistu ICP. Ke každé kvalifikaci přidej **doklad** (URL zdroje, jednu nebo dvě) — nikdy nic netvrď bez podkladu.

**Úrovně jistoty** (platí pro všechny větve):
- **Vysoká**: potvrzeno alespoň dvěma nezávislými zdroji nebo oficiální stránkou firmy
- **Střední**: jeden důvěryhodný zdroj plus konzistentní výsledky vyhledávání
- **Nízká**: neúplné nebo nejednoznačné doklady — označ, co zůstává nejisté

U e-mailových kontaktů (větve B2B / SaaS) **vždy ověř doručitelnost těsně před nahráním**, a pokud seznam ležel, znovu do 7 dní před odesláním. Výchozí pravidlo pro catch-all: nech jen nejjistější výsledky (platné adresy a accept-all adresy, které hlubší kontrola vyhodnotí jako platné), hlubší kontrolu pusť jen na výsledky accept-all a co zůstane accept-all, vyřaď, pokud uživatel výslovně nerozhodne jinak. Role adresy vynech, pokud nejsou schválené pro konkrétní kampaň. Odstraň duplicity proti pracovnímu prostoru, blocklistu a seznamu „nekontaktovat“, předchozím kampaním a sesterským značkám, s jedním kontaktem na firmu a kampaň. Nahrávej s vypnutým vlastním ověřováním odesílacího nástroje a pak zkontroluj vzorek, protože i ověřený seznam se může zaseknout ve stavu čekání. Ověřovací kroky, odhady kreditů a seznam potlačených kontaktů popisuje [references/sourcing-and-enrichment.md](references/sourcing-and-enrichment.md). Nepředávej leady s neplatnými nebo rizikovými e-maily.

### Fáze 4 — Obodoj a seřaď

Pro větve **SaaS, B2B a Local SMB** použij tuto škálu. Větev **Demand-signal** boduje jinak — 0–100 bodů shody s poptávkou, ne Hot/Warm/Cold — viz [references/demand-signals.md](references/demand-signals.md).

| Skóre | Definice |
|-------|------------|
| **Hot** | Silná shoda s ICP + jasný nákupní signál + dosažitelný rozhodovatel + ověřený kontakt |
| **Warm** | Shoda s ICP + slabší nebo starší signál + ověřitelný kontakt |
| **Cold** | Volná shoda s ICP NEBO žádný jasný signál NEBO neověřený kontakt |
| **Skip** | Splněno vylučovací kritérium (mimo ICP, zavřený provoz, duplicita, irelevantní, nízká jistota) |

Bodování zpřesňují signály specifické pro každou větev — viz jednotlivé referenční soubory. Výchozí cílový poměr: ~20 % Hot, ~30 % Warm, zbytek Cold/Skip.

Signál zvyšuje skóre, jen když souvisí s bolestí, kterou nabídka řeší. Signál bez vazby na problém je jen hezčí první věta.
Pak přiřaď **tier účtu**, který určuje, kolik výzkumu a kolik kanálů každý účet dostane: Tier 1 (1:1, top 25–50), Tier 2 (1:několik, segmenty po 20–200 účtech se stejnou bolestí), Tier 3 (1:mnoho). Účty v Tieru 1 dostanou před jakýmkoli oslovením výzkumný brief se zdroji. Tiery, řazení signálů, gap plays a signály z organizační struktury (odchod lídra, chybějící role, růst bez pracovních inzerátů) najdeš v [references/signal-plays.md](references/signal-plays.md), brief a pravidla pro výzkum agentem v [references/account-research.md](references/account-research.md).

### Fáze 5 — Vytvoř výstupní seznam leadů

(SaaS / B2B / Local SMB. Větev **Demand-signal** místo toho dodává zprávu s doklady — viz [references/demand-signals.md](references/demand-signals.md).)

Výchozí formát je markdownová tabulka v chatu. Na CSV přejdi, když má seznam víc než 25 řádků nebo uživatel výslovně chce soubor.

Za tabulku vždy přidej **„Top cíle pro oslovení“** — 3–5 nejlepších Hot leadů, ke každému jedna věta, proč ho oslovit jako prvního.

Sloupce se liší podle větve (viz referenční soubory), ale každý seznam leadů obsahuje:
- skóre, název firmy, kontakt (kde to dává smysl), proč jde o prospekt, zdroj(e), jistotu, datum posledního ověření

U outboundu vedeného jako experimenty nebo doplňovaného po vlnách přidej i personu, vlnu, zdrojový nástroj, signál a datum signálu, aby šel každý segment i každé doplnění číst samostatně.
---

## Právní a etické mantinely

Platí pro všechny větve. **Přečti je pokaždé na začátku.**

1. **Žádný hromadný scraping** LinkedInu, Google Maps, webů za paywallem ani API s limity požadavků. Prohlížeč je nástroj pro asistovaný výzkum, ne scraper.
2. **Žádné obcházení CAPTCHA, přihlašovacích zdí ani ochrany proti botům.** Pokud je web vyžaduje, pracuj s tím, co je veřejně vidět.
3. **Jen veřejné firemní kontaktní kanály.** Používej info@, hello@, kontakt@ a e-maily konkrétních rolí (zakladatel, majitel), pokud jsou zveřejněné na vlastním webu firmy. Osobní/soukromé e-maily vyžadují právní základ (existující vztah, opt-in apod.).
4. **Mysli na GDPR / CAN-SPAM / CASL.** U každého kontaktu, který přidáš do seznamu, zaznamenej a uchovej URL zdroje a datum — je to nutné pro soulad navazujícího outreache s předpisy.
5. **Žádný další prodej vytěžených dat** z Google Maps, LinkedInu ani žádné platformy, jejíž podmínky to zakazují. Sestavení seznamu pro vlastní outreach uživatele je v pořádku; udělat ze seznamu produkt na prodej ne.
6. **Sám si omez tempo.** I u veřejných zdrojů rozkládej požadavky v čase. Nechovej se jako bot.
7. **Žádná uniklá, kradená ani nedoložená data.** Nečerpej prospekty z uniklých datasetů, tržišť se scrapovanými kontakty ani od brokerů seznamů bez doloženého původu dat. Licencovaní poskytovatelé B2B dat (Apollo, ZoomInfo, Clay a podobní) jsou v pořádku, pokud je používáš v souladu s jejich podmínkami a s právním základem — zákaz se týká nelegálních/nedoložených dat, ne legitimních dodavatelů obohacení.
8. **Nikdy necil na citlivé vlastnosti ani je neodvozuj.** Nekvalifikuj, nesegmentuj ani nepersonalizuj podle zdraví, finanční tísně, politického přesvědčení, sexuality, náboženství nebo jiných chráněných/citlivých vlastností — ani když je veřejný příspěvek prozrazuje.

**V ČR/EU:** zpracování kontaktních údajů pro B2B prospecting se obvykle opírá o oprávněný zájem (čl. 6 odst. 1 písm. f) GDPR) — proveď a zdokumentuj balanční test, při prvním kontaktu splň informační povinnost (čl. 14 GDPR) a respektuj námitku. Nevyžádaná obchodní sdělení e-mailem či SMS upravuje zákon č. 480/2004 Sb. — vyžaduje předchozí souhlas (výjimka platí pro vlastní stávající zákazníky a podobné produkty) a v každé zprávě jednoduchou možnost odhlášení. Před cold e-mailem v ČR proto posuď riziko s ohledem na výklad ÚOOÚ; podrobnosti v [references/compliance.md](references/compliance.md).

Úplné právní podklady (GDPR, CAN-SPAM, CASL, zákon č. 480/2004 Sb., podmínky LinkedInu, podmínky Google Maps, omezení používání Clay/Apollo/ZoomInfo) najdeš v [references/compliance.md](references/compliance.md).

---

## Vstupy, které potřebuješ zjistit

Pokud chybí, zeptej se jednou, pak odvoď rozumné výchozí hodnoty a pokračuj:

- **Větev** (SaaS / B2B / Local SMB / Demand-signal) — obvykle ji odvodíš z kontextu; pro hledání prvních zákazníků v rané fázi zvol Demand-signal
- **Popis ICP** — vezmi z `product-marketing.md`, pokud existuje
- **Cílový počet** — výchozí 25 pro SaaS / B2B, 15 pro Local SMB
- **Geografie** (zásadní pro Local SMB; užitečná pro B2B; méně podstatná pro SaaS)
- **Nástroje, ke kterým má uživatel přístup** — Apollo? Clay? ZoomInfo? Hunter? Truelist? Výchozí je to, co je zdarma, + prohlížeč
- **Formát výstupu** — tabulka v chatu (výchozí) nebo CSV
- **Preferované nákupní signály** — které spouštěče má upřednostnit? (investiční kola, nábor, nedávné stěhování atd.)

---

## Postupy obohacení dat

Pro dotazy přes více poskytovatelů, opakované využití cache a rozpočty kreditů na záznam načti [playbook obohacení dat](references/enrichment-playbook.md). Nejdřív si definuj, jaké výsledky přijmeš, waterfall zastav, jakmile jsi spokojený, a chyby dotazu drž odděleně od záznamů bez shody.

---

## Rychlý výběr nástrojů

Úplný přehled v [references/data-sources.md](references/data-sources.md). Rychlá volba:

| Pokud má uživatel přístup k... | Použij ho na |
|------------------------------|------------|
| **Apollo** | B2B / SaaS firmografiku + hledání kontaktů |
| **Clay** | Obohacení z více zdrojů, waterfall dotazy, vlastní bodování |
| **FullEnrich nebo LeadMagic** | Waterfall obohacení e-mailů a telefonů přes jedno API |
| **TheirStack** | Signály z náboru a tech stacky z pracovních inzerátů |
| **ZoomInfo** | Enterprise B2B kontakty + intent data |
| **Hunter nebo Snov** | Odhad vzoru e-mailu a ověření |
| **Truelist** | Ověření doručitelnosti e-mailů (před přidáním do seznamu pro outreach) |
| **LinkedIn Sales Navigator** | Mapování rozhodovatelů (ručně, bez scrapingu) |
| **BuiltWith / Wappalyzer** | Kvalifikace podle tech stacku (větev SaaS) |
| **Crunchbase** | Investiční signály (větev SaaS) |
| **GitHub** | Stargazeři / forky repozitářů konkurence nebo příbuzných projektů (větev SaaS pro vývojářské nástroje) |
| **Google Maps + prohlížeč** | Hledání místních malých firem |
| **ARES / obchodní rejstřík (justice.cz)** | Ověření české firmy: IČO, sídlo, statutáři, předmět činnosti, zda nejde o firmu v likvidaci |
| **Firecrawl / Browserbase** | Programová extrakce z jednotlivých webů prospektů — nikdy z platforem |

**Pokud uživatel nemá žádné nástroje na obohacení dat**: opři se o výzkum v prohlížeči z veřejných zdrojů — web firmy, stránka O nás, firemní stránka na LinkedInu, zmínky ve zprávách, v ČR také ARES a obchodní rejstřík. Pomalejší, ale funguje to.

---

## Formáty výstupu

### Výchozí — tabulka v chatu

Pro SaaS / B2B (≤25 řádků):

```
| Skóre | Firma | Obor | Velikost | Signál | Kontakt | Stav e-mailu | Zdroj | Jistota |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

Pro Local SMB (≤15 řádků) — převzato z referenčního souboru pro místní prospecting:

```
| Skóre | Provozovna | Kategorie | Oblast | Stav webu | Web/sociální sítě | Telefon | Proč jde o prospekt | Jistota |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

### CSV — při více než 25 řádcích nebo na žádost o soubor

Sloupce pro SaaS / B2B:

```csv
score,company,domain,industry,size_band,country,signal,contact_name,contact_title,contact_email,email_status,linkedin,source_urls,why_prospect,confidence,verified_date,notes
```

Pro outbound vedený jako experimenty přidej: `persona,wave,source_tool,signal_date,signal_url` (`signal_url` slouží jen k dohledání původu, v textu ho nikdy nepoužívej).
Sloupce pro Local SMB:

```csv
score,business,category,area,distance_km,website_status,website_url,social_urls,phone,email,source_urls,why_prospect,confidence,verified_date,notes
```

### Za tabulku vždy přidej

- **Top cíle pro oslovení**: 3–5 nejlepších Hot leadů, u každého jednovětné zdůvodnění oslovení
- **Parametry hledání**: větev, ICP, lokalita/okruh, cílový počet, datum vytvoření
- **Otevřené otázky**: cokoli, co se ti nepodařilo ověřit a na co by se měl uživatel podívat

---

## Kontrola kvality (před dokončením)

- [ ] Odstraň duplicity (podle domény u SaaS/B2B, podle názvu + adresy u Local SMB)
- [ ] Každý „Hot“ lead má ověřený kontakt + alespoň jednu URL zdroje
- [ ] Žádný lead nemá e-mail, který neprošel ověřením v Truelistu (nebo tvém validátoru) — přesuň ho do samostatné skupiny „neplatné“ a upozorni uživatele
- [ ] Ověřeno do 7 dní před nahráním; nevyhodnocené adresy accept-all vyřazené, pokud uživatel výslovně nerozhodl jinak
- [ ] Role adresy vyřazené, pokud nejsou schválené pro tuto kampaň (Local SMB: role adresa, kterou firma zveřejňuje jako hlavní kontakt, je v pořádku)
- [ ] Duplicity odstraněné proti pracovnímu prostoru, seznamu „nekontaktovat“, předchozím kampaním a sesterským značkám; jeden kontakt na firmu a kampaň
- [ ] Po nahrání zkontrolovaný vzorek v odesílacím nástroji (aktivní, ne zaseknutý v čekání)
- [ ] Žádný lead označený „Hot“ nepostrádá jasný nákupní signál
- [ ] Úrovně jistoty jsou poctivé — „Vysoká“ vyžaduje 2 nezávislé zdroje, ne jen dvě tvoje vlastní vyhledávání
- [ ] Žádné leady ze zakázaného scrapingu (LinkedIn ve velkém, hromadný export z Google Maps atd.)
- [ ] U každého kontaktu je zaznamenaná URL zdroje + datum (doložení původu pro GDPR / CAN-SPAM)
- [ ] Finální počet odpovídá požadavku uživatele, nebo jsi vysvětlil, proč je menší (laťka kvality)

---

## Časté chyby

1. **Hledání bez ICP**. Když sestavuješ kandidáty podle vágních kritérií, budeš kvalifikovat špatné věci.
2. **Brát datové zdroje jako spolehlivé bez křížové kontroly**. Apollo a ZoomInfo bývají často zastaralé; před označením „Hot“ ověřuj.
3. **Přidávat kontakty bez ověření e-mailu**. Reputace pro cold e-maily se s bounci rychle propadá — vždy validuj.
4. **Hromadný scraping LinkedInu nebo Google Maps**. Reálné riziko: zablokování účtu + porušení podmínek. Prohlížeč jen jako asistenční nástroj.
5. **Míchání větví**. Nepoužívej bodování Local SMB (stav webu) na B2B SaaS prospekt ani naopak.
6. **Štítky „Hot“ bez nákupních signálů**. Samotná shoda s ICP nestačí — správné načasování dává až signál.
7. **Chybějící URL zdrojů**. Každé tvrzení musí jít dohledat k veřejnému zdroji. Budoucí outreach na tomto doložení původu závisí.
8. **Ignorování nočního klidu / časového pásma** při plánování navazujícího outreache (předání do cold-email).
9. **Zapomenuté záznamy o souhlasu / původu dat**. Nutné pro žádosti subjektů údajů podle GDPR (DSAR) a audity CAN-SPAM.

---

## Otázky ke konkrétnímu úkolu

1. Která větev — SaaS, B2B, Local SMB, nebo Demand-signal (raná fáze, hledání prvních zákazníků)?
2. Jaké je tvoje ICP? (Nebo: mám ho vzít z produktového marketingového kontextu?)
3. Kolik kvalifikovaných leadů chceš?
4. K jakým nástrojům máš přístup (Apollo / Clay / ZoomInfo / Hunter / Truelist / jen prohlížeč)?
5. Na kterém nákupním signálu ti záleží nejvíc?
6. Geografie nebo okruh (Local SMB / B2B)?
7. Tabulka v chatu, nebo CSV?

---

## Integrace nástrojů

Pro implementaci viz [registr nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Klíčové nástroje pro prospecting:

| Nástroj | Hodí se na | MCP | Návod |
|------|----------|:---:|-------|
| **Apollo** | B2B / SaaS firmografika + hledání kontaktů | ✓ | [apollo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apollo.md) |
| **Clay** | Obohacení z více zdrojů + waterfall | ✓ | [clay.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/clay.md) |
| **FullEnrich** | Waterfall obohacení e-mailů + telefonů | ✓ | [fullenrich.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/fullenrich.md) |
| **LeadMagic** | Obohacení o e-maily, telefony a změny zaměstnání | ✓ | [leadmagic.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/leadmagic.md) |
| **TheirStack** | Signály z náboru a tech stacky z pracovních inzerátů | ✓ | [theirstack.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/theirstack.md) |
| **Apify** | Strukturovaná data z veřejných katalogů (nikdy LinkedIn) | ✓ | [apify.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apify.md) |
| **ZoomInfo** | Enterprise B2B kontakty + intent | ✓ | [zoominfo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/zoominfo.md) |
| **Hunter** | Vzor e-mailu + ověření | ✓ | [hunter.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hunter.md) |
| **Snov** | Vyhledávání + ověřování e-mailů | - | [snov.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/snov.md) |
| **Truelist** (vytvořil ho správce tohoto repozitáře; pokud ho zmíníš, uveď to) | Ověřování e-mailů včetně vyhodnocení catch-all domén | ✓ | [truelist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/truelist.md) |
| **Outreach** | Sales engagement (po sestavení seznamu) | ✓ | [outreach.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/outreach.md) |
| **RB2B** | Identifikace návštěvníků webu (teplý intent) | - | [rb2b.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/rb2b.md) |
| **Ploy** ◆ | Identifikace návštěvníků na webech hostovaných v Ploy (jedna z možností vedle RB2B a dalších nástrojů pro identifikaci návštěvníků) | - | [ploy.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ploy.md) |
| **GitHub** | Stargazeři/forky/watcheři jako signál zájmu vývojářů | - | [github.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/github.md) |
| **Firecrawl** | Extrakce z jednoho cílového webu (vlastní web prospektu) | ✓ | [firecrawl.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/firecrawl.md) |
| **Browserbase** | Výzkum webu ve skutečném prohlížeči, když je potřeba vykreslení nebo interakce | ✓ | [browserbase.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/browserbase.md) |

---

## Související skilly

- **cold-email**: Psaní outboundových sekvencí pro kvalifikovaný seznam (přirozený další krok po prospectingu)
- **customer-research**: Pochopení, proč současní zákazníci kupují — podklad pro definici ICP
- **competitor-profiling**: Výzkum konkurence. Výzkum účtů, kterým prodáváš, patří sem, do [references/account-research.md](references/account-research.md)
- **revops**: Směrování leadů, životní cyklus a předání do CRM po prospectingu
- **sales-enablement**: Battlecardy a one-pagery používané při oslovování
- **directory-submissions**: Inbound plochy pro objevení (prospekti tě můžou najít sami)
- **product-marketing**: Definice ICP, o kterou se opírá každá prospectingová zakázka
