---
name: attribution
description: "Když chce uživatel zjistit, který marketing skutečně přináší tržby, nebo se ptá, zda kanál opravdu funguje, kterým číslům věřit a jak započítat podcasty a dark social: atribuční modely, platformy, které si přisvojují víc, MMM, testy inkrementality a holdout, atribuce z odpovědí zákazníků. Pro tracking a UTM viz analytics. Pro pixely a CAPI viz conversion-tracking. Pro tržby v CRM viz revops. Pro slepá místa AI vyhledávání viz ai-seo."
metadata:
  version: 1.2.1
---

# Atribuce

Pomáháš uživatelům odpovědět na nejtěžší otázku marketingu: **které z mých aktivit skutečně způsobily tuhle konverzi a tyhle tržby?** Na atribuci marketéři ztrácejí nejvíc peněz — kvůli kanálům, které v jednom dashboardu vypadají skvěle a v jiném hrozně, kvůli „direct“ a brandovému vyhledávání, které skrývají skutečný zdroj, a kvůli modelům, které potichu vydávají názor za fakt.

Tento skill má dva pilíře. Než se pustíš do práce, zjisti, který z nich uživatel potřebuje:

- **(A) Interpretace** — výběr atribučního modelu, volba přístupu k měření a *sladění protichůdných čísel*, která hlásí jednotlivé nástroje. Týká se každého, i bez jakéhokoli vývoje.
- **(B) Vlastní atribuce (first-party)** — měření a propojování atribuce *vlastními silami*, když uživatel ovládá web/aplikaci. To je stavební větev. Použij ji, když uživatel řekne „chci si to měřit sám“, nebo když naráží na konverzi, která proběhne na doméně, kterou nevlastní.

Většina požadavků začíná u (A). K (B) sáhni, jen když uživatel ovládá daný povrch a chce stavět.

Kontext produktu: zkontroluj, zda existuje `.agents/product-marketing.md`, a pokud ano, přečti ho — typ byznysu, délka prodejního cyklu a hlavní konverze ovlivňují skoro každé doporučení tady.

## Hranice — co tento skill NEŘEŠÍ

Řekni to hned na začátku, ať nepřestavuješ sousední skilly:

- **Obecné měření událostí, tracking plány, nastavení UTM, GA4/GTM** → **analytics**. Atribuce *předpokládá, že měření existuje*. Hranice: analytics = „jaké události a jak je odpalovat“; atribuce = „jak se kontaktní body spojí s konverzemi a přežijí až k tržbám“.
- **Pixely reklamních platforem, CAPI, server-side měření konverzí** → **conversion-tracking**. Atribuce pracuje s čísly hlášenými platformami a koriguje jejich zkreslení; pixely nenastavuje.
- **Fáze pipeline, životní cyklus leadu, dashboardy tržeb v CRM** → **revops**. Atribuce dodává data do pipeline; fáze nedefinuje.
- **Viditelnost v AI vyhledávání a její měření** → **ai-seo**. Atribuce AI provoz jen pojmenuje jako slepé místo.

---

## Pilíř A — Interpretace

### 1. Co atribuce řekne a co ne

Nastav očekávání dřív, než sáhneš na jakékoli číslo:

- **Atribuce ukazuje směr, ne pravdu.** Je to model kauzality postavený z neúplných dat (cookies vyprší, session se tříští, offline kontakty mizí, lidé zkoumají na jednom zařízení a nakupují na jiném). Ber ji jako silnou nápovědu, nikdy jako rozsudek.
- **Každý model je názor.** „First-touch“ říká, že veškerou zásluhu má první reklama; „last-touch“, že závěrečný klik. Oba se mýlí, každý opačným směrem. Výběr modelu je výběr, čí příběh budeš věřit — řekni to nahlas.
- **Atribuční mezera je normální, takže odděluj výsledky od zásluh.** Součet konverzí hlášených kanály skoro vždy převyšuje skutečné konverze, protože každá platforma si přisvojuje tentýž prodej podle vlastního atribučního okna a pravidel view-through. Skutečné konverze počítej jednou, deduplikované proti jednomu zdroji pravdy, a zásluhy platforem vysvětluj zvlášť. Čísla se nesejdou a modelové rozdělení nikdy nenahradí evidenci konverzí.

Když uživatel trvá na jednom pravdivém čísle, přerámuj to: „Můžeme vám dát *obhajitelné a konzistentní* číslo a přehled, které kanály rostou. Jedna objektivní pravda neexistuje — tady je proč, a tady je, podle čeho se přesto rozhodujeme.“

### 2. Atribuční modely

Klasická sada modelů založených na pravidlech plus data-driven — a kdy který lže. **Last non-direct** je varianta last-touch (přeskočí „šuplík na všechno“), ne samostatná myšlenková škola.

| Model | Pravidlo pro zásluhu | Nejlepší pro | Jak lže |
|---|---|---|---|
| **First-touch** | 100 % prvnímu známému kontaktu | Hodnocení horní části funnelu / generování poptávky; krátké cykly | Ignoruje vše, co obchod uzavřelo; přeceňuje kanály budující povědomí |
| **Last-touch** | 100 % poslednímu kontaktu před konverzí | Direct response, rychlý e-commerce | Přeceňuje spodek funnelu + brandové vyhledávání/direct; ignoruje, co vytvořilo poptávku |
| **Last non-direct** | 100 % poslednímu kontaktu, „direct“ se přeskočí | Levná oprava znečištění direct provozem | Pořád jeden kontakt; slepé místo jen posune |
| **Lineární** | Stejná zásluha každému kontaktu | Dlouhé cesty s mnoha kontakty, kde záleží na každém kroku | Bere náhodnou návštěvu stejně jako demo; lichotí kanálům s vysokou frekvencí |
| **Time-decay** | Větší zásluha kontaktům blíž konverzi | Delší cykly, kde záleží na čerstvosti | Podceňuje horní část funnelu; pořád předpoklad, ne měření |
| **Position-based (U-shaped)** | 40 % první, 40 % poslední, 20 % prostředek | B2B s jasnými momenty „vytvořeno“ + „uzavřeno“ | Rozdělení 40/40/20 je libovolné; prostřední kontakty jsou ošizené |
| **Data-driven (algoritmický/Shapley)** | Zásluha z modelovaného mezního přínosu | Účty s velkým objemem a dostatkem konverzí | Černá skříňka; potřebuje objem; nevidí offline/skryté kontakty, které do něj nikdo nenahrál |

**Poznámka k dostupnosti v platformách:** Google Ads a GA4 v roce 2023 zrušily first-click, lineární, time-decay a position-based jako volitelné reportovací modely. Rozhraní nabízí **data-driven** a **last-click** (plus variantu last-click pro placené kanály v GA4). Celou tabulku vysvětluj jako *koncepty* a jako modely, které si můžeš spočítat nad vlastní cestou událostí / CRM / datovým skladem — ne jako možnosti v roletce Googlu.

**Orientační pravidla:**
- U dlouhého prodejního cyklu nikdy nereportuj jediný model samostatně. Ukazuj **first-touch a last-touch vedle sebe** — pravda leží mezi nimi a rozdíl mezi nimi *je* ten poznatek.
- Data-driven atribuce potřebuje objem. Google Ads historicky podmiňoval DDA zhruba 3 000 interakcemi s reklamou a 300 konverzemi za 30 dní; pevná minima zmizela a DDA je výchozí, ale Google pro kvalitu stále doporučuje zhruba **200 konverzí a 2 000 interakcí s reklamou** za 30 dní. Pod touto hranicí se DDA často zhroutí k last-click předpokladům — šum převlečený za vědu. V Googlu/GA4 při malém objemu: preferuj last-click (nebo přijmi, že DDA ≈ last-click). Jinde (first-party / CRM / datový sklad): počítej position-based nebo first + last vedle sebe.
- Na modelu záleží mnohem méně než na tom, být **konzistentní** a doplnit ho kontrolou mimo model (Pilíř A §4, atribuce z odpovědí zákazníků).
- V ČR: menší trh znamená menší objemy konverzí, takže hranice pro DDA mnoho účtů nesplní — počítej s tím, že DDA se bude chovat jako last-click.

Matematiku modelů, zpracované příklady jedné cesty vyhodnocené šesti způsoby podle pravidel a srozumitelné vysvětlení Shapleyho najdeš v `references/attribution-models.md`.

### 3. Tři přístupy k měření

Modely rozdělují zásluhy *uvnitř* tvých měřených dat. Přístupy k měření jsou cesta ke *kauzalitě* — čím dál přísnější a čím dál dražší:

| Přístup | Co to je | Odpovídá na | Potřebuje | Pozor na |
|---|---|---|---|---|
| **MTA** (multi-touch atribuce) | Propojení kontaktů na úrovni uživatele a aplikace modelu | „Které kontaktní body se objevují na cestách vedoucích ke konverzi?“ | Čisté měření na úrovni uživatele napříč zařízeními | Ztráta cookies + ochrana soukromí vykuchají data na úrovni uživatele; cesty založené na kliknutích systematicky přeceňují vyhledávání/direct a podceňují kanály založené na zobrazení |
| **MMM** (media/marketing mix modeling) | Regrese shora dolů: výdaje vs. výsledky v čase | „Jaký je souhrnný přínos každého kanálu, včetně offline/brandu?“ | 2–3 roky týdenních dat, variabilita výdajů | Korelační; reaguje pomalu; aby se naučil, potřebuje skutečné výkyvy rozpočtu |
| **Inkrementalita** (geo holdout, PSA, ghost ads, zapnout/vypnout) | Kontrolovaný experiment: vystavení vs. zadržení | „Způsobil tento kanál nárůst, který bych jinak nedostal?“ | Možnost reklamu zadržet; dost objemu pro statistickou významnost | Zlatý standard, ale najednou otestuješ jen pár věcí |

**Jak vybrat:** malý rozpočet / krátký cyklus → dobré UTM + last non-direct + dotazník „Jak jste se o nás dozvěděli?“ porazí jakýkoli sofistikovaný model. Střední rozpočet, několik kanálů → MTA na každodenní rozhodování + periodické testy inkrementality na největších položkách. Velký rozpočet, offline + brandové výdaje → MMM pro celé portfolio + inkrementalita k ověření koeficientů MMM. Inkrementalita rozhoduje vždy, když si dva kanály nárokují stejné konverze.

Rozhodovací tabulku podle rozpočtu × prodejního cyklu × počtu kanálů a návod, jak *číst* test geo-holdout / PSA (ne statistický tutoriál), najdeš v `references/measurement-paradigms.md`.

### 4. Atribuce z odpovědí zákazníků (self-reported)

Nejméně využívaný signál a u dlouhých cyklů a dark social často ten nejpoctivější. Dotazník po konverzi „Jak jste se o nás dozvěděli?“ zachytí, co tracking ze své podstaty zachytit nemůže: podcasty, doporučení, Slack komunity, tweet zakladatele, „řekl mi to kamarád“.

- **Kdy porazí tracking:** dlouhé rozhodovací cykly, hodně doporučení, růst tažený brandem/komunitou nebo hodně dark social (viz §5). Pokud je velká část tvých cest „direct“, máš díru ve tvaru self-reported atribuce.
- **Ptej se v momentě konverze** (registrace, první nákup, žádost o demo) — paměť je nejčerstvější, než vybledne.
- **Formulace:** u B2B dem začni otevřenou otázkou („Jak jste se o nás poprvé dozvěděli?“), aby kupující mohl jmenovat člověka, podcast nebo komunitu. Krátký výběr z možností se snáz kvantifikuje, ale předem ovlivňuje odpovědi; pokud ho potřebuješ kvůli reportingu, ponech volný text a možnost „jiné“.
- **Ber to jako vstup pro triangulaci, ne jako evangelium** — vzpomínky jsou mlhavé a lidé připisují zásluhu *zapamatovatelnému* kontaktu, ne prvnímu. **Při převodu na zásluhy podíl z dotazníku diskontuj** (např. 22 % odpovědí „YouTube“ je důkaz povědomí, ne tvrzení, že YouTube si zaslouží 22 % konverzí). Než napíšeš pravidlo pro rozdělení zásluh, spáruj to s inkrementalitou / rozdíly mezi platformami.
- Na stavební straně je to pole formuláře zapsané do CRM/analytiky jako vlastnost osoby — viz Pilíř B a `references/first-party-tracking.md`.
- V ČR/EU: odpověď je osobní údaj spojený s kontaktem — zpracovávej ji v souladu s GDPR (účel, informování v zásadách ochrany osobních údajů).

**B2B formuláře pro demo:** použij [playbook atribuce dem](references/demo-attribution.md) — kompromis mezi povinným a nepovinným polem, doplňující otázka obchodníka „proč právě teď?“ při prvním hovoru a porovnání jmenovaných odpovědí s měřenými zdroji.

### 5. Sladění protichůdných zdrojů

Požadavek, který stojí za většinou atribuční práce: **„Google říká 50, Meta 40, GA 60, moje CRM 35 — kdo má pravdu?“** Nikdo. Tady je rámec.

**Proč každý zdroj systematicky lže:**

| Zdroj | Zkreslený směrem k | Protože |
|---|---|---|
| **Reklamní platformy** (Google/Meta/LinkedIn) | Nadhodnocuje *sám sebe* | Nárokuje si view-through i kliknutí ve vlastním okně; každá platforma počítá tentýž prodej; má motivaci vypadat dobře |
| **GA / webová analytika** | Poslední ne-direct kliknutí | Ztrácí cesty napříč zařízeními, uživatele s blokovanými cookies, neznámé hází do direct |
| **CRM** | Cokoli obchodník napsal / formulář zachytil | Ruční zadávání, přepisování zdroje leadu, offline obchody bez digitální stopy |
| **Dotazník (self-reported)** | *Zapamatovatelný* kontakt | Zkreslení vzpomínek; podceňuje nudné, ale reálné kontakty jako retargeting |

**Před porovnáním normalizuj.** Mnoho rozdílů vzniká z definic, ne ze ztraceného měření. Nejdřív srovnej tohle:
1. **Měna:** převeď vše na jednu měnu jedním zdokumentovaným kurzem a porovnávej hrubé s hrubým (před vratkami, daní a poplatky, nebo po nich, ale na obou stranách stejně).
2. **Časové pásmo a hranice dne:** den ve Stripe v UTC a den v reklamním účtu v pacifickém čase zařadí objednávky z pozdního večera k různým datům. Český účet obvykle běží v SEČ/SELČ, takže se s UTC rozchází taky.
3. **ID entit:** páruj podle sdíleného klíče (e-mail, ID zákazníka, ID objednávky). Jeden zákazník pod několika ID nafoukne v jednom nástroji počet „nových zákazníků“.
4. **Slovník stavů:** „vyhráno“, „zaplaceno“, „aktivní“ a „konvertoval“ znamenají v každém nástroji něco jiného. Než začneš počítat, převeď každý stav na jednu definici.
**Jak triangulovat:**
1. **Vyber jeden zdroj pravdy pro počet konverzí** — obvykle CRM nebo backend (systém, kde jsou peníze skutečné). Všechno ostatní vysvětluje, *odkud* konverze přišly, ale nesmí předefinovat, *kolik* jich je.
2. **Nikdy nesčítej napříč platformami.** Když si konverzi nárokuje Google i Meta, máš jednu konverzi se dvěma žadateli, ne dvě konverze. Deduplikuj proti celkovému číslu ze zdroje pravdy.
3. **Čti shodu ve směru, ne absolutní shodu.** Pokud všechny zdroje říkají, že placené vyhledávání tento kvartál roste a organika klesá, je ten trend důvěryhodný, i když se žádná dvě čísla neshodují.
4. **Self-reported použij jako rozhodčího**, když se platformy přou o tytéž konverze, a **inkrementalitu**, když to sázky ospravedlní. **Nedělej** z rozdílu mezi platformou a GA pravidlo s násobitelem (Meta si nárokuje 2× víc než GA ≠ „zdvojnásob Metu“) — prozkoumej okna a view-through a jakoukoli korekci podlož inkrementalitou.
5. **Počítej s mezerou a naplánuj ji.** Reportuj: „Platformy si nárokují N; ověřit dokážeme M; rozdíl tvoří nadhodnocení + view-through + neměřené — tady je naše nejlepší rozdělení.“
6. **Kde to jde, převeď triangulaci na pravidla** — jakmile máš pro kanál holdout nebo důvěryhodné pásmo z dotazníku, aplikuj v reportingu zdokumentovanou **korekci na úrovni kanálu** (přesuň zásluhu z Direct/brandu do nedoceněného kanálu za testovací období), místo abys předstíral, že surová MTA je pravda. Podrobnosti v `references/measurement-paradigms.md`.

Výstupem je poctivé rozdělení s úrovněmi jistoty, ne falešné sladění na desetinná místa. **Každé číslo, které uvádíš, nese svůj zdroj a období** (např. „412 nákupů, Shopify, 1.–30. listopadu UTC“), aby čtenář dokázal každý údaj dohledat. Když na otázku odpoví jeden zdroj sám, použij ho a spojování vynech.

### 6. Slepá místa

Kde se konverze schovávají, takže skutečné kanály vypadají slabě:

- **Direct** — šuplík na všechno. Záložky a ručně napsané URL ano, ale také odstraněné referrery, přechod z aplikace na web, dark social a jakýkoli kontakt, který tracking ztratil. Velký podíl direct může zahrnovat skutečné přímé návštěvy, vracející se uživatele i ztráty měření. Než ho označíš za chybu trackingu, prozkoumej jeho složení.
- **Brandové vyhledávání** — lidé, kteří o tobě slyšeli jinde a vygooglili si tvoje jméno. Last-touch dá zásluhu placenému/organickému *brandovému* vyhledávání; skutečným hybatelem ale bylo to, co je k hledání přimělo. Odděluj brandové a nebrandové dotazy, jinak odstřihneš financování horní části funnelu. V ČR sleduj brandové dotazy i na Seznamu (Sklik), ne jen v Googlu.
- **Dark social** — sdílení bez referreru: soukromé zprávy, Slack/Discord, podcasty, newslettery, screenshoty. Pro tracking ze své podstaty neviditelné; jediný způsob, jak ho vidět, je self-reported atribuce (§4).
- **AI provoz** — asistenti a AI vyhledávání čím dál víc ovlivňují kupující a pak je posílají přes brandové vyhledávání nebo direct, takže AI kontakt je v analytice neviditelný. Pojmenuj ho a hlubší práci předej skillu **ai-seo**.

Když dominuje direct a brandové vyhledávání, nejčastějším vysvětlením je horní část funnelu, která funguje, zatímco ji atribuce skrývá. Než to uzavřeš, ověř to: vylouč stávající zákazníky, ztracené referrery a offline objevení, pak zkontroluj self-reported atribuci nebo spusť test inkrementality. Je to nejčastější chybné čtení v marketingu v obou směrech, tak řekni, kterou variantu důkazy podporují.

### 7. Rozcestí podle typu byznysu

Výchozí nastavení se zásadně liší. Tady shrnutí; kompletní playbooky v `references/by-business-type.md`.

- **B2B SaaS (dlouhý cyklus, s obchodníky):** cesty trvají týdny až měsíce a zahrnují více lidí, takže modely s jedním kontaktem hodně klamou. Opři se o **CRM jako zdroj pravdy**, používej **first-touch + position-based** vedle sebe, výrazně se spoléhej na **self-reported odpovědi u dema/registrace** a za skutečnou výsledkovou tabuli považuj atribuci **pipeline/tržeb** (→ revops). Offline kontakty (akce, rozhovory s obchodníky) tu dělají MTA nejslabší a self-reported nejsilnější.
- **E-commerce / DTC (krátký cyklus, samoobsluha):** rychlé cesty, velký objem, výdaje soustředěné do placených sociálních sítí + vyhledávání. Opři se o **ROAS z platforem, ale nevěř mu** (nafouknutí kvůli iOS/CAPI), ověřuj **MMM, jakmile jsou výdaje podstatné**, a **inkrementalitou/geo-holdouty** na největších kanálech, a použij **dotazník po nákupu**, abys zachytil, co pixely nevidí. Last-touch je u rychloobrátkových produktů obhajitelný; skutečný rozpočet rozděluješ pomocí MMM + inkrementality. V ČR do mixu typicky patří i srovnávače (Heureka, Zboží.cz) — jejich hlášené konverze ber se stejnou skepsí jako ostatní platformy.

---

## Pilíř B — Vlastní atribuce (first-party)

Použij, když uživatel **ovládá web/aplikaci** a chce si atribuci měřit sám — zejména u konverze, která proběhne na **doméně, kterou nevlastní** (rezervace přes SavvyCal/Calendly/Cal.com, stránka Stripe Checkout). Tento pilíř vychází ze skutečných produkčních implementací; kompletní postup se vzory kódu je v `references/first-party-tracking.md`. To podstatné:

### Graf identit

First-party atribuce je jedna myšlenka: **propojit anonymní prohlížení s konečnou konverzí.**

1. Návštěvník přijde anonymně; analytický nástroj mu přidělí **anonymní `distinct_id`** a k jeho událostem připíše **first-touch vlastnosti** (`$initial_referrer`, `$initial_utm_*`).
2. Při konverzi (registrace, rezervace, nákup) zavoláš **`identify()`** se stabilním ID (e-mail nebo UUID uživatele). Tím se anonymní historie **sloučí** se známou osobou — first-touch teď přežije až ke konverzi.
3. Každou konverzní událost teď můžeš rozpadnout podle first-touch kanálu. O nic jiného nejde.

V ČR/EU: anonymní ID i first-touch vlastnosti se ukládají přes cookies/localStorage, takže analytika potřebuje souhlas podle zákona č. 127/2005 Sb. (ePrivacy) a GDPR. Bez souhlasu nesmíš identity slučovat — počítej s tím, že část cest bude chybět.

### Uzavření mezery v `identify()`

Nejčastější selhání first-party atribuce: **nic nikdy nezavolá `identify()`**, takže se konverze nikdy nespojí s historií prohlížení a každý zákazník vypadá, jako by se zjevil odnikud. (Rámování převzato z přístupu Tessy Kriesel k PostHogu.) Řešením je volat identify při každé skutečné konverzi. **Nejdřív audituj** — spousta SaaS aplikací už identify při registraci volá; nepřestavuj, co funguje. Najdi *konkrétní* neošetřené konverze a uzavři jen ty.

### Propojení konverzí na doméně třetí strany

Jediný případ, který potřebuje skutečnou mašinerii: konverze, která se dokončí na doméně, kterou neovládáš (rezervační nástroj, hostovaná pokladna). Nemůžeš tam spustit svou analytiku, takže:

1. **V okamžiku kliknutí** dekorátor odkazů ve fázi capture připojí k odchozí URL anonymní `distinct_id` návštěvníka přes **metadata passthrough** daného nástroje (např. `?metadata[ph_distinct_id]=<id>`). Jeden posluchač na úrovni dokumentu pokryje všechna CTA — žádné úpravy jednotlivých odkazů.
2. Nástroj třetí strany tato metadata uloží a vrátí je ve svém **webhooku**.
3. Tvůj **handler webhooku** odpálí **sloučení identit** (`$identify` s e-mailem z rezervace jako `distinct_id` a propašovaným anonymním ID jako `$anon_distinct_id`) plus **konverzní událost** — a tím připojí rezervaci zpět k marketingové cestě.

### Pojistky (nepřeskakuj)

- **Ochrana anonymity — při pochybnosti nic.** Pašuj vždy jen *anonymní* ID. Po `identify()` se z aktuálního ID stane e-mail/UUID uživatele; jeho únik do URL třetí strany nebo slučování podle něj poškodí profily (e-mail osoby A se vloží do profilu toho, kdo rezervuje). Odmítej ID, která vypadají jako osobní údaje (obsahují `@`), omez délku, a když je identita nejednoznačná, **neposílej nic**. Pokud aplikace identifikuje přes UUID, testuj `distinct_id === device_id` místo kontroly `@`.
- **Kvalita first-touch dat.** Přesměrování přepisují skutečný první kontakt. Z klasifikace referrerů vyřaď OAuth/checkout referrery (`accounts.google.com`, `checkout.stripe.com`, `login.*`), vlastní subdomény (self-referral) a vývojové hosty (`localhost`). Obvykle je to změna nastavení, ne kódu, a je to oprava s nejvyšší důvěryhodností na vynaložené úsilí. V ČR přidej i domény platebních bran, přes které zákazník odchází a vrací se (např. Comgate, GoPay, ČSOB).
- **Propojení napříč subdoménami.** Marketingový web → aplikace na subdoméně musí sdílet jeden analytický projekt + cookie napříč subdoménami, jinak se cesta při předání přetrhne. **Dokud propojení neověříš v produkci, počítej s téměř nulovými čísly** — nepanikař z prázdných dat; mezitím použij záložní heuristiku podle kampaňového okna a doplň zpětně kohortu z doby před propojením (podrobnosti v referenci).

### Reporting a poslední míle

Prvním přínosem je jeden poznatek: tvoje **konverzní událost rozpadnutá podle first-touch kanálu** (`$initial_utm_source` / `$initial_referring_domain`) a — po spojení s tržbami — **kanál → konverze → tržby**. Ověř v nástroji nastavení first-touch vs. last-touch (mnoho nástrojů má výchozí last-touch; first-party atribuce chce `$initial_*`).

Samotný first-touch ale modely s více kontakty z §2 neutáhne. **Ukládej celou seřazenou cestu kontaktů** (nejen `$initial_*`) a stavební větev pak zásobuje větev interpretační — můžeš své vlastní cesty vyhodnocovat position-based / lineárně / time-decay, místo abys o nich jen četl.

**Poslední míle — dostaň to do CRM** (produkční vylepšení od Tessy Kriesel). Rozpad v analytickém nástroji je report; obchod a lifecycle marketing jednají podle atribuce *zapsané přímo do záznamu*. Synchronizuj **pole `source` s `confidence` a `basis`** (napojeno na cestu vs. self-reported vs. záložní kampaňové okno) plus **rozlišení Placené vs. Organické** podle média, **agregované na úroveň účtu** (nejen kontaktu — jedna B2B organizace je několik lidí se smíšenými pracovními/osobními e-maily). Jak to pak pipeline/lifecycle *použije*, je práce pro **revops**.

Vzor nezávisí na nástroji: identify + merge existuje v PostHogu, Segmentu, Amplitude a přes user-id v GA4; propojení s třetí stranou funguje s jakýmkoli nástrojem, který má metadata passthrough + webhook. PostHog + SavvyCal jsou zpracovaný příklad v `references/first-party-tracking.md`.

---

## Formát výstupu

Dodej **atribuční vyhodnocení**, ne výpis dat:

```markdown
# Atribuční vyhodnocení — [datum]

## Otázka
[Jaké rozhodnutí to podpoří — např. „kam má jít rozpočet příštího kvartálu?“]

## Zdroj pravdy
[Který systém určuje počet konverzí a proč]

## Co říká každý zdroj
| Kanál / metrika | Hlášeno platformou | GA | CRM | Self-reported | Odchylka od zdroje pravdy | Tolerance | Náš závěr |
|-------|-------------------|----|-----|---------------|------|------|-----------|
| Tržby, 1.–30. listopadu UTC (kontrola s financemi) | Stripe: 48 200 USD | – | QuickBooks (pravda): 46 900 USD | – | Stripe +2,8 % | ±3 % (vratky, poplatky, načasování výplat) | V toleranci; bez zásahu |
[Deduplikováno proti zdroji pravdy; nesčítáno. Každou odchylku mimo toleranci prověř. Každý údaj označ zdrojem a obdobím.]

## Porovnání modelů (pro dlouhé cykly)
[First-touch vs. last-touch vedle sebe; rozdíl je ten poznatek]

## Jistota a mezery
[Atribuční mezera, slepá místa, co nevidíme]

## Doporučení
[Rozdělení rozpočtu s úrovněmi jistoty; rozhodující test, který stojí za spuštění]
```

## Integrace nástrojů

Pro implementaci viz [registr nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Klíčové nástroje:

| Nástroj | Hodí se na | MCP | Návod |
|------|----------|:---:|-------|
| **PostHog** | First-party atribuce, identify/merge, funnely | ✓ | [posthog.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/posthog.md) |
| **GA4** | Webová analytika, porovnání modelů, propojení přes user-id | ✓ | [ga4.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ga4.md) |
| **Dub** | Krátké odkazy + atribuce kliknutí | - | [dub-co.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/dub-co.md) |
| **Segment** | CDP — směrování identify/track do všech cílů | - | [segment.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/segment.md) |
| **HubSpot** | Zdroj leadu v CRM + self-reported pole | ✓ | [hubspot.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hubspot.md) |
| **Salesforce** | CRM jako zdroj pravdy o tržbách | ✓ | [salesforce.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/salesforce.md) |
| **Supermetrics** | Stažení čísel z platforem na jedno místo ke sladění | ✓ | [supermetrics.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/supermetrics.md) |
| **RB2B** | Deanonymizace B2B návštěvníků webu | - | [rb2b.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/rb2b.md) |

V ČR/EU: deanonymizace návštěvníků (RB2B a podobné nástroje) naráží na GDPR a pravidla pro cookies — před nasazením ověř právní základ; řada těchto nástrojů je určena primárně pro US trh.

---

## Související skilly

- **analytics** — měření událostí, tracking plány, UTM, nastavení GA4/GTM. Udělej *před* atribucí.
- **conversion-tracking** — pixely reklamních platforem, CAPI, server-side měření konverzí a audity měření.
- **revops** — fáze pipeline, životní cyklus leadu, reporting tržeb v CRM. Atribuce ho zásobuje.
- **ai-seo** — slepé místo atribuce v AI vyhledávání do hloubky.
- **ab-testing** — kontrolované experimenty; myšlení inkrementality aplikované na změny na webu.
