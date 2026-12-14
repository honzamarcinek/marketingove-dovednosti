# Knihovna variant positioningu

Publikum katalogů reaguje na různá podání. Nikdy nekopíruj všude stejný popis – identický text nepřidává AI žádný nový signál a každý typ katalogu odměňuje jiný úvod.

Tuto knihovnu použij ke generování variant pro jednotlivé tiery. `[produkt]`, `[kategorie]`, `[konkurenti]`, `[případ použití]` a `[publikum]` nahraď skutečnými hodnotami.

**Jazyk:** šablony níže jsou česky. Do mezinárodních katalogů (Product Hunt, G2, AlternativeTo, MCP registry…) piš zápisy anglicky – stejná struktura, anglický text. České verze použij pro české katalogy a srovnávače a jako podklad pro překlad.

---

## Framework: úvodní věta se liší podle tieru

| Tier | Vzor úvodní věty | Proč |
|---|---|---|
| Startup / launch | „[Produkt] je nejjednodušší způsob, jak [výsledek] pro [publikum].“ | Zakladatelé hledají jasný výsledek. |
| SaaS katalog | „[Produkt] je [rozlišující vlastnost] alternativa k [konkurenti].“ | Zachytí záměr hledání „[konkurent] alternativa“. |
| AI katalog | „[Produkt] využívá [AI schopnost] k [výsledek].“ | Publikum TAAFT/Futurepedia výslovně chce AI. |
| Agent / MCP | „[Produkt] je [kategorie] postavená nativně pro MCP / agenty.“ | Úzké, ale s vysokým záměrem. Vylučuje konkurenty. |
| No-code | „[Produkt] vám umožní postavit [výstup] bez kódu.“ | Publikum cení rychlost, ne technickou hloubku. |
| Vývojářský nástroj | „[Produkt] je [technická kategorie] s [rozlišující vlastnost].“ | Vývojáři chtějí podstatu hned. |
| B2B recenze | „[Produkt] pomáhá [publikum] [měřitelný byznysový výsledek].“ | Recenzenti chtějí jazyk ROI. |
| České katalogy a srovnávače | „[Produkt] – [kategorie] pro [publikum] v Česku, [lokální přínos].“ | Lidé chtějí češtinu, ceny v Kč a lokální podporu. |

---

## Šablona: startupové / launch katalogy

**Cíl:** Product Hunt, BetaList, Fazier, Uneed, DevHunt, Microlaunch, OpenHunts, LaunchVault, Firsto, PitchWall

**Slogan (do 10 slov):**
> [Rozlišující vlastnost] způsob, jak [výsledek] pro [publikum].

**Krátký popis (60 znaků):**
> [Jednovětá věta zaměřená na výsledek s názvem produktu]

**Dlouhý popis (150 slov):**
> [Produkt] je nejjednodušší způsob, jak [výsledek] pro [publikum]. Je postavený pro týmy, které [bolest], a odstraňuje [tření] tím, že [jak].
>
> Na rozdíl od [kategorie konkurentů] [produkt] [klíčová rozlišující vlastnost 1] a [klíčová rozlišující vlastnost 2]. Můžete [akce 1] za méně než [čas], [akce 2] bez [omezení] a [akce 3], která by normálně vyžadovala [náklady nebo technické dovednosti].
>
> [Produkt] jsme postavili, protože [příběh vzniku jednou větou]. Dnes ho používají [příklady publika] k [příklady použití].
>
> Vyzkoušejte ho zdarma na [url]. Bez platební karty, bez nastavování.

**Tagy:** [kategorie produktu], [typ publika], [případ použití 1], [případ použití 2], [rozlišující vlastnost], [technologie]

---

## Šablona: SaaS / softwarové katalogy

**Cíl:** AlternativeTo, SaaSHub, G2, Capterra, GetApp, SourceForge, Slashdot, Startup Stash, F6S

**Slogan:**
> [Rozlišující vlastnost] alternativa k [hlavní konkurenti].

**Dlouhý popis:**
> [Produkt] je [rozlišující vlastnost] alternativa k [konkurent 1], [konkurent 2] a [konkurent 3] – postavená pro [publikum], které potřebuje [mezeru, kterou konkurenti nezaplňují].
>
> Tam, kde [konkurent 1] [omezení 1] a [konkurent 2] [omezení 2], [produkt] [řeší]. Dostanete [funkce 1], [funkce 2] a [funkce 3] v jednom prostoru za [cena v porovnání s konkurenty].
>
> Klíčové funkce:
> • [Funkce 1] – [přínos]
> • [Funkce 2] – [přínos]
> • [Funkce 3] – [přínos]
> • [Funkce 4] – [přínos]
> • Integrace s [integrace 1], [integrace 2], [integrace 3]
>
> Důvěřují nám [příklady publika]. Začněte zdarma na [url].

**Tagy:** alternativa k [konkurent], [kategorie], [publikum], [rozlišující vlastnost], [3 hlavní funkce]

---

## Šablona: AI katalogy

**Cíl:** TAAFT, Futurepedia, Toolify, Future Tools, aitools.inc, AIStage, LogicBalls, SaasAITools

**Slogan:**
> [Kategorie] poháněná AI pro [publikum].

**Dlouhý popis:**
> [Produkt] je [kategorie] poháněná AI, která [hlavní AI schopnost]. Využívá [konkrétní modely / techniky] k [výsledek] – takže [publikum] zvládne [úkol] za zlomek času.
>
> Čím je postavený na AI:
> • [AI funkce 1] – [co dělá] pomocí [model/přístup]
> • [AI funkce 2] – [co dělá]
> • [AI funkce 3] – [co dělá]
> • [AI funkce 4] – [co dělá]
>
> [Produkt] stojí na [tech stack] a podporuje [modely/poskytovatele]. Případy použití: [případ 1], [případ 2], [případ 3], [případ 4].
>
> K dispozici je bezplatná verze. Pro začátek nepotřebujete API klíče.

**Tagy:** AI [kategorie], [AI schopnost 1], [AI schopnost 2], AI pro [publikum], [případ použití 1], [případ použití 2], [poskytovatel LLM], [rozlišující vlastnost]

---

## Šablona: registry agentů / MCP

**Cíl:** oficiální MCP Registry (popis v `server.json`), Smithery, Glama, MCP.so, MCP Market, APITracker, AI Agents List, AI Agent Store, AgentHunter

**Slogan:**
> [Kategorie] postavená nativně na MCP pro AI agenty.

**Dlouhý popis:**
> [Produkt] je [kategorie] postavená nativně na MCP, která AI agentům umožňuje [schopnost]. Zpřístupňuje [schopnosti MCP serveru] přes Model Context Protocol, takže agenti v Claude, ChatGPT, Cursoru a jakémkoli klientovi kompatibilním s MCP můžou [akce].
>
> Schopnosti MCP:
> • [Nástroj 1] – [co agent může udělat]
> • [Nástroj 2] – [co agent může udělat]
> • [Nástroj 3] – [co agent může udělat]
> • [Zdroj 1] – [zpřístupněný kontext]
> • [Prompt 1] – [předpřipravený prompt]
>
> Autentizace: [metoda]. Transporty: stdio, HTTP, SSE. Bezpečnost: [bezpečnostní nastavení].
>
> Instalace: [jednořádkový instalační příkaz]. Dokumentace: [URL dokumentace].

**Tagy:** MCP, MCP server, AI agent, agent [kategorie], integrace s Claude, Model Context Protocol, [doména], [typ autentizace]

---

## Šablona: no-code katalogy

**Cíl:** NoCodeFinder, No Code MBA Tools Directory, We Are No Code, NoCode.Tech

**Slogan:**
> Postavte [výstup] bez kódu.

**Dlouhý popis:**
> [Produkt] vám umožní postavit [výstup] bez psaní kódu. Přetáhněte prvky nebo popište, co chcete, a o zbytek se [produkt] postará – [technický koncept 1] a [technický koncept 2] jsou automatické.
>
> Co můžete postavit:
> • [Ukázkový projekt 1] – postavený za [čas]
> • [Ukázkový projekt 2] – postavený za [čas]
> • [Ukázkový projekt 3] – postavený za [čas]
>
> Funkce přívětivé pro no-code:
> • [Vizuální funkce 1]
> • [Vizuální funkce 2]
> • [Funkce s asistencí AI]
> • [Předpřipravené šablony]
>
> Začněte zdarma. Bez platební karty. Šablony v ceně.

**Tagy:** no code, no-code [kategorie], vizuální [nástroj], drag and drop, [typ výstupu], [typ publika]

---

## Šablona: vývojářské / technické katalogy

**Cíl:** DevHunt, Stackshare, GitHub, Dev.to, Hacker News Show HN

**Slogan:**
> [Technická kategorie] s [technická rozlišující vlastnost].

**Dlouhý popis:**
> [Produkt] je [technická kategorie] postavená na [tech stack]. Řeší [technický problém] pomocí [technický přístup].
>
> Architektura:
> • [Komponenta 1] – [použitá technologie]
> • [Komponenta 2] – [použitá technologie]
> • [Komponenta 3] – [použitá technologie]
>
> Čím se liší: [technický vhled nebo nový přístup]. Zvolili jsme [kompromis], protože [důvod].
>
> Open source: [ano/ne/částečně]. Self-hosting: [ano/ne]. Licence: [licence].
>
> API: [REST / GraphQL / MCP / gRPC]. SDK: [jazyky]. Dokumentace: [url].

**Tagy:** [jazyk], [framework], [kategorie], open source, API, [komponenta tech stacku], [architektonický přístup]

---

## Šablona: B2B recenzní platformy

**Cíl:** G2, Capterra, TrustRadius, GetApp, Gartner Digital Markets, Crozdesk

**Slogan:**
> [Byznysový výsledek] pro [publikum].

**Dlouhý popis:**
> [Produkt] pomáhá [publikum] [dosáhnout měřitelného byznysového výsledku]. Týmy ho používají k [případ použití 1], [případ použití 2] a [případ použití 3] – snižují [metrika] o [procenta] a zvyšují [metrika] o [procenta].
>
> Klíčové přínosy:
> • [Byznysový přínos 1] s [jak se měří]
> • [Byznysový přínos 2] s [jak se měří]
> • [Byznysový přínos 3] s [jak se měří]
>
> Integrace: [firemní integrace – HubSpot, Salesforce, Slack atd.]
>
> Bezpečnost: [SOC 2 / GDPR / soulad s předpisy]. Podpora: [úroveň podpory]. Ceny: [cenové rozpětí].
>
> Důvěřují nám [loga zákazníků / velikost firem]. Case studies na [url].

**Tagy:** [byznysový případ použití], [obor], [role publika], [soulad s předpisy], enterprise [kategorie], [integrace 1]

---

## Šablona: české katalogy a srovnávače

**Cíl:** Firmy.cz, Najisto.cz, Heureka, Zboží.cz

**Název / slogan:**
> [Produkt] – [kategorie] pro [publikum] v Česku.

**Popis firmy / produktu:**
> [Produkt] pomáhá [publikum] [výsledek]. [Jedna věta o tom, co přesně dostanete.]
>
> Proč my:
> • [Přínos 1] – [konkrétně]
> • [Přínos 2] – [konkrétně]
> • Česká podpora, faktura s DPH, ceny v Kč
>
> [Cena od X Kč / zkušební verze zdarma]. Více na [url].

U Firmy.cz a Najisto.cz vyplň i kategorie oboru, kontakty a otevírací dobu, pokud jsou relevantní. U Heureky a Zboží.cz rozhoduje kvalita produktového XML feedu (názvy, parametry, kategorie, ceny) a hodnocení obchodu; popis je až druhý. Uvedené slevy musí odpovídat pravidlům pro referenční cenu (nejnižší cena za posledních 30 dní).

**Tagy / kategorie:** vyber z vlastního stromu kategorií daného katalogu; nevymýšlej vlastní.

---

## Knihovna tagů kategorií

Pro každý zápis vyber 5–8 tagů z relevantních sekcí. Nikdy neopakuj přesně stejnou sadu tagů ve dvou katalozích stejného tieru. Do anglických katalogů zadávej tagy anglicky (v závorce).

### Univerzální
[kategorie], [publikum], [rozlišující vlastnost], [případ použití], AI, no-code, SaaS, [tech stack]

### Obor
B2B, B2C, DTC, e-commerce (ecommerce), fintech, edtech, healthtech, martech, devtools, produktivita (productivity), nástroje pro tvůrce (creator tools), nástroje pro agentury (agency tools)

### Úkol (job-to-be-done)
generování leadů (lead generation), kvalifikace leadů (lead qualification), onboarding zákazníků (customer onboarding), doporučování produktů (product recommendation), sales enablement, automatizace marketingu (marketing automation), dotazník (survey), hodnocení (assessment), kalkulačka (calculator), kvíz (quiz), vstupní formulář (intake form)

### Specifické pro AI
AI agent, LLM, generativní AI (generative AI), konverzační AI (conversational AI), RAG, MCP, framework pro agenty (agent framework), AI formulář (AI form), AI kvíz (AI quiz), AI asistent (AI assistant), AI automatizace (AI automation)

### Technické
open source, self-hosted, API-first, webhook, Zapier, no-code, low-code, vložitelné (embeddable), white-label, multi-tenant, SSO, SAML

---

## Rychlý přehled: dělej / nedělej

**DĚLEJ:**
- Obměňuj úvodní větu napříč tiery
- Používej skutečná čísla a konkrétní rozlišující vlastnosti
- Tón přizpůsob publiku (technický pro vývojáře, byznysový pro G2, nadšený pro PH)
- Ve startupových katalozích zahrň úhel zakladatele/vzniku
- V AI katalozích začni úhlem „postaveno na AI“

**NEDĚLEJ:**
- Nekopíruj všude stejný popis na 150 slov
- Nepoužívej vágní tvrzení („bleskově rychlý“, „převratný“)
- Nezmiňuj každou funkci – vyber 3–5 na tier a střídej je
- Nelži o funkcích konkurentů (AI tvrzení porovnává a posouvá dolů)
- Nevynechávej seznam tagů – podle něj tě moderátoři zařadí do správné kategorie
