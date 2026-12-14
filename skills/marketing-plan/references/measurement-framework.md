# Rámec měření — KPI, north-star metriky, rytmus

Každý plán potřebuje sekci o měření, která týmu řekne, jak poznat, že plán funguje. Tento dokument je zdrojem pro podsekci měření v sekci 13.

**Související dokumenty:**
- `growth-patterns.md` — růstová trajektorie VC 3-3-2-2-2 (3× v letech 1–2, 2× v letech 3–7 od 1 mil. $ ARR) a fáze růstu SaaS, ve které firma je (0–10 tis. $ / 10–100 tis. $ / 100 tis.–1 mil. $+)
- `budget-planning.md` — výpočet CAC (blended, ne jen z placených kanálů) a realita prognóz (prognózy pod 100 mil. $ ARR jsou kvalifikované odhady, ne přesné předpovědi)

## Obsah

- [Princip north-star metriky](#princip-north-star-metriky)
- [Vzorce north-star metrik podle byznys modelu](#vzorce-north-star-metrik-podle-byznys-modelu)
- [Předstihové ukazatele podle fáze AARRR](#předstihové-ukazatele-podle-fáze-aarrr)
- [Rytmus revizí](#rytmus-revizí)
- [Stanovení cílů KPI](#stanovení-cílů-kpi)
- [Ukotvení vůči růstové trajektorii VC](#ukotvení-vůči-růstové-trajektorii-vc)
- [Realita prognóz](#realita-prognóz)
- [Kritéria pro ukončení](#kritéria-pro-ukončení)
- [Ochranné metriky (guardrails)](#ochranné-metriky-guardrails)
- [Mapování datových zdrojů](#mapování-datových-zdrojů)
- [Když data nejsou napojená](#když-data-nejsou-napojená)
- [Rytmus reportingu + automatizace](#rytmus-reportingu--automatizace)

## Princip north-star metriky

North-star je jedna metrika, která na nejvyšší úrovni zachycuje tezi byznys modelu. Měla by:
- Dát se odvodit z funnelu + modelu tržeb
- Hýbat se dost pomalu, aby fungovala jako strategický kompas (nesmýkaná týdenním šumem)
- Být ve správném vztahu k ostatním metrikám — zlepšení north-star metriky by mělo obecně zlepšit byznys

Nevolej automaticky jen „ARR“ nebo „MRR“. To jsou výsledky, ne kompas. Vyber něco, co zachycuje byznys model.

## Vzorce north-star metrik podle byznys modelu

### B2B SaaS (předplatné)
- **Net Revenue Retention (NRR)** — drží v centru pozornosti stávající zákazníky + expanzi
- Alternativa: „udržení zákazníků (logo retention) × expanzní ARR“
- Proč: samotný ARR skrývá churn / hrubý přírůstek může maskovat problémy s product fitem

### D2C spotřebitelská aplikace (předplatné)
- **Blended LTV / blended CAC** — drží unit economics poctivé, když se škáluje placená vrstva
- Alternativa: „placení uživatelé z kohorty v den 35 × LTV“
- Proč: měsíční metriky předplatného jsou volatilní; kohorta × LTV je vyhladí

### Hybrid hardware + software (např. Quietude)
- **Blended LTV / blended CAC napříč hardwarem + softwarem** — zachycuje tezi klínu
- Alternativa: „konverze kupujících hardwaru na předplatitele × blended marže“
- Proč: tržby z hardwaru nejsou zadarmo (náklady na výrobu); tržby z předplatného nejsou drahé na získání, pokud je financuje hardware

### Marketplace (oboustranný)
- **Poměr likvidity × take rate** — zachycuje obě strany + monetizaci
- Alternativa: „měsíčně transagující uživatelé × take rate × frekvence opakování“
- Proč: samotné GMV nezachytí, jestli se marketplace stává návykem

### Nástroj pro vývojáře / open source
- **Týdně aktivní vývojáři × konverze na placenou verzi** — zachycuje adopci i monetizaci
- Alternativa: „týdně aktivní organizace × licence na organizaci × ARPU“

### Obsahový / mediální byznys
- **Denně aktivní čtenáři / posluchači × tržby z reklamy na relaci** — zachycuje dosah i monetizaci
- Alternativa: „počet předplatitelů × udržení × ARPU“

### Obchod (DTC, bez předplatného)
- **Míra opakovaných nákupů × AOV × frekvence** — zachycuje monetizaci navrstvenou na kvalitu zákazníka
- Alternativa: „zákaznické LTV / CAC × doba návratnosti“

## Předstihové ukazatele podle fáze AARRR

Po north-star metrice potřebuje každý plán předstihové ukazatele pro každou fázi AARRR. Hýbou se rychleji než north-star metrika a spouštějí šetření.

### Předstihové ukazatele akvizice
- Organické návštěvy za měsíc, celkem + podle pilíře (zdraví SEO)
- Poměr návštěva → instalace v App Storu / Play Storu (zdraví ASO)
- Růst sociálních kanálů zakladatele → konverze na odběratele e-mailu (funnely LinkedIn / X / Substack)
- Konverzní poměr event → aplikace (ROI eventů)
- Návštěvy připsané ambasadorům (funnel doporučení)
- Placené CAC podle kanálu (když placené kanály běží)

### Předstihové ukazatele aktivace
- Konverzní poměr den 1 / den 7 / den 35 → placený
- Míra dokončení onboardingové relace
- Dokončení první klíčové akce (aktivační událost po registraci)
- Konverzní poměr v App Storu (instalace → trial → placený)
- Konverzní poměr trial → placený

### Předstihové ukazatele udržení
- Retence v den 30 / den 60 / den 90
- Měsíční míra churnu (hrubá + čistá)
- Zapojení v lifecycle e-mailech (otevření / prokliky / odhlášení podle flow)
- Míra aktivace hardware → aplikace (pro hybridní byznysy)
- Míra win-backu / reaktivace

### Předstihové ukazatele doporučení
- Nová předplatná připsaná ambasadorům (přes Dub nebo podobný nástroj)
- Míra sdílení po zažití hodnoty (% uživatelů, kteří sdílejí)
- Míra dokončení oboustranných doporučení
- Doporučení z programu průvodců (Guides) (až poběží)
- NPS (pokud se měří)

### Předstihové ukazatele tržeb
- ARPU podle kohorty
- % adopce ročního tarifu
- LTV kohorty podle zdroje
- Posuny v mixu tarifů
- Míra přikoupení masky na oči / hardwaru (pro hybridy)
- Expanzní tržby (B2B)

## Rytmus revizí

Plán by měl určit tři rytmy:

### Týdně (provozní sync)
- **Kdo:** fCMO ↔ zakladatel (obvykle CEO)
- **Délka:** 30 min
- **Formát:** výsledková tabulka AARRR (čísla tento vs. minulý týden napříč předstihovými ukazateli) + co se tento týden spustilo + blokery
- **Výstup:** akční body, přijatá rozhodnutí

### Měsíčně (revize metrik)
- **Kdo:** fCMO + zakladatel + širší tým (CXO, vedoucí produktu, designér, pokud je)
- **Délka:** 60–90 min
- **Formát:** úplná revize metrik + srovnání s čtvrtletními cíli KPI + kvalitativní poznatky + nová prioritizace banky nápadů
- **Výstup:** případné úpravy plánu, rozhodnutí o náborech

### Čtvrtletně (překalibrace plánu)
- **Kdo:** fCMO + zakladatelé + klíčoví poradci
- **Délka:** 2–3 hodiny
- **Formát:** úplná revize plánu vůči výsledkům na 90 dní a 12 měsíců, analýza na úrovni kanálů, kontrola přechodu mezi fázemi financování, překalibrace dalších 90 dní
- **Výstup:** aktualizovaný plán (může jít o iteraci dokumentu v2 / v3)

## Stanovení cílů KPI

Pro každé čtvrtletí v sekci 10 musí plán obsahovat 3–5 konkrétních cílů KPI. Měly by být:
- **Konkrétní** — ne „zlepšit udržení“, ale „retence v den 30 z 22 % → 30 %“
- **Měřitelné** — čerpané z napojeného datového zdroje
- **Ambiciózní, ale věrohodné** — vycházejí ze stavu funnelu + historických vzorců
- **Spouštějící rozhodnutí** — co znamená, když se nesplní? (Upravit strategii, ukončit kanál atd.)

### Vzorce cílů KPI podle čtvrtletí

**Q1 (čtvrtletí základů):**
- Hlavně metriky *oprav základů* — ucpávání děr. „Pokles konverze kvůli bráně se sluchátky se obrátí.“ „Den 1 → placený +25–50 %.“
- Některé metriky *základů* — pokládání kolejí. „Zabrané 4 SEO pilíře.“ „Spuštěný přepis listingu v App Storu.“
- Vyhni se odvážným růstovým cílům — základy ještě nejsou hotové

**Q2 (ověřovací čtvrtletí):**
- Hlavně metriky *ověření* — funguje to, co jsme postavili? „Blended placené CAC < X.“ „Organická návštěvnost 1 500–3 500/měs.“
- Některé *kohortní* metriky — chovají se nové kohorty lépe? „Retence v den 7 u kohorty Q2 vs. Q1.“

**Q3 (čtvrtletí škálování):**
- Hlavně metriky *škálování* — jak daleko to dojde? „Škálování placených kanálů na 20–30 tis. $/měs. při stabilním CAC.“ „Spuštěná první referenční B2B instalace.“
- Některé metriky *schopností* — co nového běží? „Spuštěný první pilot průvodců (Guides).“

**Q4 (čtvrtletí zhodnocování):**
- Hlavně metriky *zhodnocování* — točí se setrvačník? „50 %+ nových předplatných z neplacených kanálů.“ „Ambasadoři přivádějí 15–25 % nových předplatných.“
- Některé metriky *příběhu* — píše se příběh pro Series A sám? „Blended LTV/CAC > 3.“

## Ukotvení vůči růstové trajektorii VC

U klientů financovaných VC nad 1 mil. $ ARR ukotvi cíle na 12 měsíců i víc let podle **pravidla 3-3-2-2-2** (3× v letech 1 a 2, pak 2× v letech 3 až 7). Splnit ho se podaří málokomu; většina firem ho nesplní. Ukotvení nutí plán ho buď splnit a ukázat jak, nebo explicitně obhájit volbu pomalejší trajektorie. Úplná tabulka a kontext jsou v `growth-patterns.md`.

U firem bez VC (bootstrapping, financování zakladatelem, zaměření na zisk) 3-3-2-2-2 neplatí. Místo toho použij lineární cíle („X MRR přidaných za měsíc“) nebo skokové cíle („skok tržeb o Y po spuštění enterprise tarifu“).

## Realita prognóz

Plán odvozuje rozpočet a roční cíl. Nevytváří 12měsíční prognózu měsíc po měsíci spolehlivě přesnou na korunu.

**Pokud firma není veřejně obchodovaná, všechny prognózy jsou kvalifikované odhady.** Žádný startup pod 100 mil. $ ARR soustavně netrefuje prognózy měsíc po měsíci. Při čtvrtletní revizi se plán upravuje — odchylka se nebere jako selhání.

K čemu se plán poctivě zavazuje:
- Roční cíl je obhajitelný směr cesty
- Rozpočet je závazek zdrojů, díky kterému je cíl věrohodný
- Roadmapa na 90 dní (sekce 9) je to, co jde dělat hned
- Projekce měsíc po měsíci je ilustrativní, ne slíbená

Zakladatelé, kteří prognózu přeinženýrují, pak každý měsíc vysvětlují odchylky místo toho, aby realizovali. Plán by tomu měl odolat — pojmenuj roční cíl, čtvrtletní KPI a kritéria pro ukončení. Neslibuj konkrétní měsíc.

Úplný kontext v `budget-planning.md`.

## Kritéria pro ukončení

U každého kanálu nebo iniciativy by plán měl určit, kdy přestat. V plánech často chybějí, a přitom vynucují disciplínu.

Příklady:
- „Pokud má placený kanál po 30 dnech při smysluplných výdajích CAC > 2× cíl, pozastav ho.“
- „Pokud varianta onboardingu 3 neukáže statisticky smysluplné zlepšení (nebo směrové zlepšení + shodný kvalitativní signál) po 4 týdnech, přejdi na variantu 1.“
- „Pokud má lifecycle Flow 4 po 6 týdnech míru otevření < 12 %, přepracuj předměty + segmentaci publika.“

V ČR: při menších objemech návštěvnosti počítej s tím, že statistická významnost u testů onboardingu nebo e-mailů může trvat déle — lhůty v kritériích pro ukončení nastav podle reálné velikosti vzorku.

## Ochranné metriky (guardrails)

Některé metriky dostanou pevnou ochrannou hranici (nesmí klesnout pod práh). Hodí se k ochraně značky nebo unit economics během agresivního růstu.

Příklady:
- „Míra stížností na brand voice > 1 % zákaznické zpětné vazby spouští revizi obsahu.“
- „Placené CAC > X dva měsíce po sobě pozastaví škálování placených kanálů do auditu.“
- „Pokles hodnocení v App Storu pod 4,5 spouští produktovou revizi.“

## Mapování datových zdrojů

Plán by měl uvést, odkud každá metrika pochází. Díky tomu je auditovatelný.

| Metrika | Zdroj |
|---|---|
| Organická návštěvnost | GA4 / Ahrefs |
| Konverze v App Storu | App Store Connect |
| Konverze ve funnelu (den N → placený) | Interní analytika (Mixpanel / Amplitude) nebo kohortní export z App Store Connect |
| Udržení | Segmenty v Customer.io + produktová analytika |
| MRR / ARR | Stripe (přes MCP, pokud je napojený) |
| Mix tarifů | Stripe |
| Metriky lifecycle e-mailů | Customer.io |
| Atribuce ambasadorů | Dub.co |
| Aktivace hardware → aplikace | Shopify + App Store + interní propojení |
| NPS | Nástroj na průzkumy (Customer.io / Typeform / SurveyMonkey) |

V ČR/EU: webová analytika (GA4 apod.) vyžaduje souhlas s cookies podle zákona č. 127/2005 Sb. — počítej s tím, že část návštěvnosti v datech chybí, a u metrik akvizice to v plánu uveď.

## Když data nejsou napojená

Pokud metriku zatím nejde měřit, označ to v otevřených rozhodnutích sekce 13. Příklad:

> „Míra aktivace hardware → aplikace není v dashboardu App Storu vidět. Vyžaduje propojení Shopify ↔ App Store Connect. Pracovní položka pro Q1.“

Plán s neměřitelnými cíli je plán, který nejde ověřit. Práci na měření explicitně pojmenuj.

## Rytmus reportingu + automatizace

Kde je to možné, revizi metrik generuj automaticky, místo abys ji pokaždé skládal ručně. Stripe MCP + GA4 MCP + Customer.io MCP stáhnou většinu toho, co je potřeba.

U klientů na úrovni 1 nestojí jednoduchý týdenní e-mail s metrikami pro tým (tabulka v Markdownu, generovaná přes skilly + MCP) nic a vytváří disciplínu.

U klientů na úrovni 2+ zvaž skutečný dashboard (Hex, Metabase, Looker nebo interní nástroj).
