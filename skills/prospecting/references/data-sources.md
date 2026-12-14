# Datové zdroje pro prospecting

Průvodce výběrem nástrojů pro prospecting napříč všemi větvemi.

---

## Výběr nástroje podle cíle

| Cíl | Hlavní nástroje | Poznámky |
|------|--------------|-------|
| **Sestavit úvodní firmografický seznam (B2B / SaaS)** | Apollo, ZoomInfo, Clay | Apollo pro šíři, ZoomInfo pro enterprise + intent, Clay pro vlastní workflow |
| **Mapování rozhodovatelů** | LinkedIn Sales Navigator (ručně), Apollo, ZoomInfo | Sales Nav je zlatý standard. Nikdy ho hromadně nescrapuj. |
| **Kvalifikace podle tech stacku (SaaS)** | BuiltWith, Wappalyzer, vlastní stránka účtu se seznamem subzpracovatelů | BuiltWith má širší pokrytí + placené tarify pro hromadné dotazy; Wappalyzer je lehčí + zdarma pro malé použití; stránka subzpracovatelů je zdarma a z první ruky, ale pokrývá jen dodavatele, kteří pracují se zákaznickými daty (viz signal-plays.md) |
| **Investiční signály (SaaS)** | Crunchbase, Pitchbook | Bezplatný tarif Crunchbase stačí na první signály; Pitchbook pro hlubší data o investorech |
| **Zjištění vzoru e-mailu** | Hunter, Snov, Apollo | Odhad vzoru — následovaný ověřením |
| **Ověření doručitelnosti e-mailu** | Truelist, Hunter, NeverBounce, ZeroBounce | Vždy ověř před přidáním do seznamu pro outreach |
| **Identifikace návštěvníků (teplý intent)** | RB2B, Warmly, Vector, Ploy ◆ (weby hostované v Ploy) | Anonymní návštěvnost → identifikace firmy nebo osoby |
| **Intent data** | ZoomInfo Intent, 6sense, Bombora | Předehřáté signály; ceny od střední velikosti firem výš |
| **Sledování spouštěcích událostí** | Google Alerts, Feedly, upozornění v LinkedIn Sales Nav | Bezplatné možnosti většinou stačí |
| **Hledání místních firem** | Google Maps (ručně), Yelp, stránky na Facebooku | S pomocí prohlížeče, ne hromadnou extrakcí |
| **Ověření české firmy (CZ)** | ARES, obchodní rejstřík (justice.cz), Firmy.cz, Mapy.com | Veřejné registry a katalogy; viz sekci „České zdroje firemních dat“ níže |

---

## Apollo

**Použij na**: Obecná B2B / SaaS firmografická a kontaktní data. Nejlepší výchozí bod, pokud ještě nemáš seznam.

**Silné stránky**:
- Velká databáze (>200M kontaktů, >60M firem)
- Silné filtrovací rozhraní (obor, velikost, technologie, signály)
- Integrované vyhledávání e-mailů + LinkedInu
- Platba za použití i tarify

**Pozor na**:
- Aktuálnost dat kolísá — před označením „Hot“ znovu ověř
- Přesnost e-mailů ~60–80 % — vždy validuj
- Platí limity hromadného exportu
- Pokrytí českých firem, zejména menších, bývá slabší než u amerických — doplň z ARES a obchodního rejstříku

**Integrace**: viz [apollo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apollo.md)

---

## Clay

**Použij na**: Obohacení z více zdrojů, waterfall dotazy, vlastní logika bodování. Když záleží víc na kvalitě seznamu než na jeho velikosti.

**Silné stránky**:
- Waterfall logika: dotazuj poskytovatele v pořadí a zastav se u prvního ověřeného výsledku (pořadí a srovnávací test viz [sourcing-and-enrichment.md](sourcing-and-enrichment.md))
- Přes 100 integrací poskytovatelů dat
- Obohacení pomocí AI (extrakce z URL řízená LLM)
- Vlastní sloupce + vzorce pro bodování
- Nativní MCP server

**Pozor na**:
- Cena za kredit může u velkých seznamů prudce vystřelit
- Režie složitosti — workflow se snadno přeinženýruje

**Integrace**: viz [clay.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/clay.md)

---

## ZoomInfo

**Použij na**: Enterprise B2B + intent data. Profily kupujících od středních firem výš.

**Silné stránky**:
- Firmografická hloubka na enterprise úrovni
- Intent signály (firmy, které hledají témata relevantní pro tvou nabídku)
- Nejlepší ve své třídě pro B2B prodej s ACV nad 50 000 USD
- Nativní MCP server

**Pozor na**:
- Drahé (vstupní tarif od 15 000 USD/rok)
- Na prospecting malých firem zbytečně silné
- Obvykle víceleté smlouvy

**Integrace**: viz [zoominfo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/zoominfo.md)

---

## Waterfall agregátory (FullEnrich, LeadMagic)

**Použij na**: Obohacení o e-maily a telefony jedním voláním API, které postupně dotazuje několik poskytovatelů. Jednodušší alternativa ke stavbě waterfallu v Clay.

**Pozor na**:
- Pokrytí a míra falešně pozitivních výsledků se liší podle ICP; než se zavážeš, proveď srovnávací test podle [sourcing-and-enrichment.md](sourcing-and-enrichment.md)
- Výsledky stejně ověř; najít adresu neznamená ji potvrdit

**Integrace**: viz [fullenrich.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/fullenrich.md) a [leadmagic.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/leadmagic.md)

---

## Clearbit (starší řešení)

Clearbit pohltil HubSpot (Breeze Intelligence). Jeho bezplatné nástroje skončily v roce 2025 a nový samostatný přístup k API už obecně není dostupný. Pokud jsi na HubSpotu, použij jeho obohacení; jinak použij poskytovatele výše.

**Integrace**: viz [clearbit.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/clearbit.md)

---

## Hunter / Snov

**Použij na**: Zjištění vzoru e-mailu + lehké ověření u malých seznamů.

**Silné stránky Hunteru**:
- Hledání e-mailů podle domény
- Vestavěné ověření doručitelnosti
- Bezplatný tarif rozumný pro občasné použití

**Silné stránky Snovu**:
- Vyhledávání e-mailů + drip kampaně (překryv s nástroji pro outreach)
- Hromadné ověřování
- Ve velkém levnější než Hunter

**Pozor na**:
- Oba nástroje odhadují vzor — přesnost závisí na tom, zda jde vzor e-mailu cílové firmy odvodit
- Výsledky před outreachem vždy proveď přes specializovaný validátor (Truelist nebo podobný)

**Integrace**: viz [hunter.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hunter.md), [snov.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/snov.md)

---

## Truelist

**Použij na**: Validaci doručitelnosti e-mailů před přidáním kontaktů do seznamu pro outreach. Zásadní bezpečnostní krok.

**Silné stránky**:
- Synchronní ověření jednoho e-mailu (`/api/v1/verify_inline`) + hromadné asynchronní (`/api/v1/verify`)
- Vrací `email_state` (ok / email_invalid / risky / unknown / accept_all) + `email_sub_state` (email_ok / is_disposable / is_role / unknown_error / failed_smtp_check) + návrhy oprav překlepů („měli jste na mysli…“)
- Zachytí catch-all domény, role účty, spamové pasti, jednorázové poskytovatele
- Oficiální MCP server pro workflow řízená agenty (Claude, Cursor, VS Code)
- Oficiální SDK v 7 jazycích + integrace do frameworků (Django, Laravel, Next.js, Rails, React, Svelte, Vue, WordPress)
- Nativní integrace s Mailchimpem, Klaviyem, HubSpotem, Zapierem, Make, n8n, Clay, Salesforce a dalšími
- Platba za e-mail

**Proč na tom záleží**: Reputace pro cold e-maily se zhroutí, jakmile míra bounců přesáhne 2 %. Validace před odesláním je nutnost. Data z Apolla/ZoomInfa/Hunteru bývají přesná na 60–80 % — Truelist zachytí zbytek.

**Integrace**: viz [truelist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/truelist.md)

---

## LinkedIn Sales Navigator

**Použij na**: Ruční hledání rozhodovatelů. Zlatý standard pro B2B / SaaS prospecting, ale jen když ho používáš jako výzkumný nástroj.

**Silné stránky**:
- Nejpřesnější data o rozhodovatelích v oboru
- Změny zaměstnání, příspěvky a signály v reálném čase
- Seznamy leadů, upozornění, uložená vyhledávání
- InMail kredity (samostatný kanál vedle cold e-mailu)

**Tvrdá pravidla**:
- **Nikdy hromadně nescrapuj**. LinkedIn scrapery agresivně blokuje. Riziko zablokování účtu je reálné a trvalé.
- Sales Nav používej jako výzkumné rozhraní — otevírej profily, čti, dělej si poznámky, klíčová data zaznamenávej ručně.
- Apollo a další nástroje tvrdí, že mají data z LinkedInu díky partnerstvím / veřejnému zrcadlení — než budeš předpokládat soulad s pravidly, ověř legitimitu zdroje.

**Integrace**: na spotřebitelské úrovni žádné MCP ani API. Jen ruční výzkum.

---

## BuiltWith / Wappalyzer

**Použij na**: Kvalifikaci podle tech stacku (větev SaaS).

**BuiltWith**:
- Sleduje ~50K+ technologií
- API + hromadné dotazy (placené)
- Historická data (kdy se stack změnil)

**Wappalyzer**:
- Bezplatné rozšíření prohlížeče; placené API
- Menší pokrytí než BuiltWith
- Rychlejší pro jednorázové dotazy

Pro signály o tech stacku s vysokou jistotou porovnej oba.

---

## Crunchbase

**Použij na**: Investiční signály (větev SaaS).

**Silné stránky**:
- Bezplatný tarif ukazuje nedávná investiční kola
- Placené tarify (Pro / Enterprise) odemykají upozornění a hlubokou historii
- Přístup k API pro platící uživatele

**Pozor na**:
- Nejlepší pokrytí mají firmy financované VC; firmy bez investic + malé firmy jsou podreprezentované
- Data uváděná samotnými firmami — výši investic ověřuj nezávisle

---

## GitHub (stargazeři / forky / watcheři)

**Použij na**: Prospecting podle zájmu vývojářů. Obzvlášť silné pro SaaS s vývojářskými nástroji — stargazeři repozitářů konkurence nebo projektů, které definují kategorii, jsou signálem, že jsou na trhu.

**Silné stránky**:
- Veřejné API, žádné obavy kvůli scrapingu
- Vysoká kvalita signálu (hvězdička u repozitáře = výslovný zájem)
- Forky jsou ještě silnější signál (záměr upravovat, ne jen uložit do záložek)
- Přibalené CLI `github-prospects.js` řeší stránkování + obohacení + výstup do CSV
- Zdarma s limitem 5 000 požadavků/hod. pro přihlášené

**Pozor na**:
- E-mail zveřejňuje jen ~5–20 % uživatelů — pro obohacení kombinuj s Apollem/Clay/Hunterem
- Velmi populární repozitáře (100K+ hvězdiček) jsou převážně šum; menší cílené repozitáře (5K–25K) dávají lepší hustotu signálu
- Většina prospektů jsou jednotlivci, ne přímo firemní kontakty — jejich firmu musíš zjistit z pole `company` nebo z LinkedInu

**Integrace**: viz [github.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/github.md)

---

## Firecrawl / Browserbase (výzkum jednoho cílového webu)

**Použij na**: Programovou extrakci obsahu z **vlastního webu prospektu**, který jsi už našel při hledání na platformách jako Google Maps, Yelp nebo LinkedIn. Ne na scraping samotných platforem.

### Firecrawl

- **Nejlepší na**: „Prostě mi dej stránku jako markdown“ — kontroly stavu webu místních firem, extrakce stránek O nás / tým u B2B firem, extrakce strukturovaných polí
- **Silné stránky**: Malá režie, vrací čistý markdown připravený pro LLM, zvládne většinu webů vykreslovaných v JS, má MCP server
- **API + MCP + SDK**: Node, Python, Go, Rust

### Browserbase

- **Nejlepší na**: Situace, kdy potřebuješ skutečný Chromium — stránky náročné na JS, dialogy souhlasu s cookies, odeslání formuláře pro přístup ke kontaktní stránce, stav relace
- **Silné stránky**: Plná kontrola prohlížeče přes Playwright/Puppeteer; Stagehand nabízí extrakci přirozeným jazykem vhodnou pro AI; záznamy relací pro ladění
- **API + MCP (Stagehand) + SDK**: Node, Python

### Zásadní hranice souladu s pravidly

Oba nástroje technicky dokážou mířit na libovolnou URL. Tvrdé pravidlo:

- ✓ **OK**: extrakce obsahu z vlastního webu jedné firmy (`joescoffeeshop.com`), kterou jsi našel ručním hledáním
- ✗ **NENÍ OK**: mířit jimi na `google.com/maps`, výsledky vyhledávání na LinkedInu, výpisy na Yelpu nebo jakoukoli platformu, jejíž podmínky zakazují hromadnou extrakci

Hledání probíhá na platformách (ruční výzkum s pomocí prohlížeče). Extrakce probíhá na jednotlivých veřejných webech firem.

**Integrace**: viz [firecrawl.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/firecrawl.md), [browserbase.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/browserbase.md)

---

## Identifikace návštěvníků (RB2B, Warmly, Vector)

**Použij na**: Identifikaci anonymních návštěvníků webu jako signálů teplého zájmu.

**Silné stránky**:
- Identifikace návštěvník → firma pomocí pixelu
- Vysoký intent: přišli na tvůj web, už jsou ve fázi průzkumu
- Upozornění do Slacku / e-mailem při klíčových návštěvách

**Pozor na**:
- Ochrana soukromí/GDPR — ověř informace v zásadách ochrany osobních údajů
- Identifikace na úrovni osoby je problematičtější než na úrovni firmy
- V ČR/EU: pixely a podobné sledovací technologie vyžadují souhlas podle zákona č. 127/2005 Sb. (ePrivacy); identifikace konkrétních osob je navíc zpracováním osobních údajů podle GDPR. Nástroje stavěné pro US trh často nepočítají s evropskými pravidly.

**Integrace**: viz [rb2b.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/rb2b.md)

## Vestavěné do platformy webu (Ploy ◆)

Některé platformy pro weby identifikují návštěvníky nativně. Ploy, [ověřený partner](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) tohoto repozitáře (jde o informaci, ne doporučení), vrací u návštěvníků webů na něm hostovaných osobu, firmu, pozici a zobrazené stránky a k tomu obohacení kontaktu.

**Pozor na**:
- Funguje jen u webů hostovaných na Ploy; pro jakýkoli jiný web použij pixelový nástroj jako RB2B, Warmly nebo Vector
- Omezeno podle tarifu (k 2026-10: 50 obohacení měsíčně ve Starteru, 1 000 v Pro)
- Ploy tvrdí, že cookie lišta není potřeba; platí stejná upozornění k soukromí a k identifikaci osob jako výše a právní rozhodnutí je na tobě

**Integrace**: viz [ploy.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ploy.md)

---

## České zdroje firemních dat

Pro prospekty v ČR (větve B2B a Local SMB) doplň mezinárodní databáze o veřejné české registry. Jsou zdarma, oficiální a často přesnější než globální poskytovatelé u malých a středních firem.

- **ARES** (Administrativní registr ekonomických subjektů, Ministerstvo financí) — vyhledání podle IČO nebo názvu: sídlo, právní forma, datum vzniku, předmět podnikání, údaje z navazujících registrů (obchodní, živnostenský, plátci DPH). Má veřejné API; dotazuj se po jednotlivých subjektech a s rozumným tempem.
- **Obchodní rejstřík** (veřejný rejstřík na justice.cz) — statutární orgány (jednatelé, představenstvo), společníci, změny ve vedení, sbírka listin (účetní závěrky → orientační obrat a počet zaměstnanců). Změna jednatele nebo nový společník může být spouštěcí událost.
- **Živnostenský rejstřík** — u OSVČ a živností (relevantní pro Local SMB).
- **Firmy.cz** a **Mapy.com** — místní provozovny, kategorie, recenze, otevírací doba; česká obdoba Google Maps/Yelpu pro hledání místních firem (ručně, bez hromadné extrakce).
- **Insolvenční rejstřík** — rychlé vylučovací kritérium (firma v insolvenci nebo likvidaci = Skip).

Údaje o jednatelích z veřejných rejstříků jsou osobní údaje fyzických osob. Zveřejnění v rejstříku automaticky neznamená souhlas s marketingovým oslovením — i tady potřebuješ právní základ (typicky oprávněný zájem s balančním testem) a pro e-mail/SMS soulad se zákonem č. 480/2004 Sb. Viz [compliance.md](compliance.md).

---

## Záložní řešení zdarma / jen s prohlížečem

Když uživatel nemá placené nástroje, opři se o:

- **Google Search** — hledání přesného názvu firmy + města + role
- **LinkedIn** (ručně, bez scrapingu) — firemní stránky, hledání zaměstnanců
- **Bezplatný tarif Crunchbase** — investiční kola
- **Rozšíření prohlížeče Wappalyzer** — tech stack na první pohled
- **Stránky se subzpracovateli a DPA** — dodavatelé, o kterých firma uvádí, že zpracovávají data jejích zákazníků; vyhledáním `"subprocessors" "<vendor>"` najdeš uživatele konkrétního nástroje
- **Bezplatný tarif Hunter.io** — 25 dotazů měsíčně
- **Google Maps** — pro hledání místních malých firem
- **ARES a obchodní rejstřík** — pro ověření českých firem a jejich statutárů
- **Weby firem + stránky O nás** — primární zdroj pro jakékoli tvrzení
- **Zpravodajské weby + tiskové zprávy** — sledování spouštěcích událostí přes Google Alerts

Pomalejší než workflow s nástroji, ale pokud je uživatel ochotný práci odvést, vzniknou kvalitní menší seznamy.

---

## Doporučené pořadí kroků

Typický plnohodnotný postup prospectingu:

1. **Definuj ICP** z produktového marketingového kontextu (bez nástrojů)
2. **Úvodní seznam** z Apolla nebo ZoomInfa (firmografický filtr); u českých firem ověř v ARES
3. **Obohať** v Clay (waterfall: tech stack, investice, spouštěcí události)
4. **Mapování rozhodovatelů** v LinkedIn Sales Nav (ručně), u českých firem doplň statutáry z obchodního rejstříku
5. **Zjištění vzoru e-mailu** Hunterem nebo vestavěnou funkcí Apolla
6. **Validace e-mailů** Truelistem před finálním seznamem
7. **Předání** skillu cold-email pro copy outreache

Pořadí přizpůsob tomu, jaké nástroje uživatel skutečně má.
