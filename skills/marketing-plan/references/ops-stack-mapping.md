# Marketingový operační stack — skilly + MCP podle fází AARRR

Tento dokument přiřazuje každý marketingový skill a každou relevantní MCP/API integraci k fázi (fázím) AARRR, které primárně slouží. Je zdrojem pro sekci 11 každého plánu.

> **Poznámka k rozsahu.** Skilly níže jsou v tomto repozitáři `marketingskills`. Několik odkazů míří na volitelné nástroje ze sousedních marketplace pro Claude Code (např. `vercel:agent-browser`, `compound-engineering:diagram-maker`) — pokud nejsou nainstalované, nahraď je ekvivalenty. Když plán odkazuje na skill nebo nástroj, který není k dispozici, vrať se k podkladové taktice a uveď to v otevřených rozhodnutích sekce 13.

## Obsah

- [Teze](#teze)
- [Marketingové skilly přiřazené k AARRR](#marketingové-skilly-přiřazené-k-aarrr)
- [MCP a API přiřazené k AARRR](#mcp-a-api-přiřazené-k-aarrr)
- [Odemykání schopností podle fáze financování](#odemykání-schopností-podle-fáze-financování)
- [Test konkrétního příkladu](#test-konkrétního-příkladu)
- [Když stack (zatím) neplatí](#když-stack-zatím-neplatí)

## Teze

Malý tým + fCMO + agentní nástroje = výkon tradičního marketingového oddělení o 15–20 lidech. Skilly + MCP zachycují postupy, které dřív vyžadovaly samostatného člověka na každý kanál.

Sekce 11 plánu tuto tezi zviditelní tím, že:
1. Přiřadí skilly k fázím, aby zakladatel viděl, které skilly provádějí kterou práci
2. Přiřadí MCP/API k fázím, aby zakladatel viděl nástrojovou vrstvu
3. Uvede konkrétní provozní příklad, který dokazuje, že stack funguje
4. Ukáže odemykání schopností podle fáze financování (pre-seed → seed → Series A)

## Marketingové skilly přiřazené k AARRR

### Skilly pro akvizici

| Skill | Co dělá | Hlavní využití v akvizici |
|---|---|---|
| `seo-audit` | Audit technického a on-page SEO webu | Čtvrtletní kontroly zdraví webu |
| `ai-seo` | Optimalizace obsahu pro AI vyhledávače / citace v LLM | Strategie obsahu odolná do budoucna |
| `programmatic-seo` | Tvorba SEO stránek ze šablon ve velkém | Systémy stránek pro lokality, srovnání, integrace |
| `schema` | Přidání strukturovaných dat | Rich snippets, způsobilost pro citace v AI |
| `content-strategy` | Plánování témat, pilířů a rytmu obsahu | Nastavení redakčního kalendáře |
| `competitors` | Tvorba stránek „vs.“ a „alternativa k“ | Zachycení SERPů s vysokým záměrem proti konkurentům |
| `ads` | Plánování a struktura placených kampaní | Apple Search Ads, Meta, Google, LinkedIn (v ČR i Sklik) |
| `ad-creative` | Generování variant reklam a kreativ | Iterace reklamních kreativ napříč platformami |
| `social` | Plánování a psaní obsahu pro sociální sítě | LinkedIn, Twitter/X, Instagram, TikTok |
| `typefully` | Plánování/publikace tweetů, vláken, obsahu na LinkedIn | Provoz rytmu kanálů vedených zakladatelem |
| `cold-email` | Psaní studeného B2B outreache + sekvencí | Outbound pro B2B SaaS / hybridní byznysy (v ČR/EU v souladu s GDPR a zákonem č. 480/2004 Sb.) |
| `analytics` | Nastavení měření, GA4, konverzních událostí | Měření funnelu |
| `free-tools` | Plánování nástrojů zdarma (engineering as marketing) | Tvorba nástrojů, které generují odkazy + leady |
| `marketing-website-design` | Záměrný design marketingových webů | Design pilířových stránek / landing pages |
| `launch` | Plánování a provedení launchů (Product Hunt, GA, launche funkcí) | GTM momenty — strategie + taktická exekuce |

### Skilly pro aktivaci

| Skill | Co dělá | Hlavní využití v aktivaci |
|---|---|---|
| `onboarding` | Optimalizace onboardingových flow | Přestavba onboardingu, testy míry aktivace |
| `signup` | Optimalizace registrace | Snížení tření na začátku aktivace |
| `cro` | Optimalizace jakékoli marketingové stránky nebo formuláře | Testování konverzí napříč stránkami, formuláři, landing pages |
| `paywalls` | Optimalizace paywallů a obrazovek upgradu | Konverze trial → placený (také tržby) |
| `popups` | Optimalizace popupů, modálních oken, vysouvacích panelů | Sběr leadů + aktivační výzvy |
| `copywriting` | Psaní marketingového copy | Onboardingové obrazovky, copy paywallu, CTA |
| `copy-editing` | Editace a vylepšení existujícího copy | Kontrola hlasu / srozumitelnosti před spuštěním |
| `copycraft` | Překryv pro varianty copy v reálném čase | Živá iterace copy během revizí |
| `website-copy` | Psaní kompletního copy webu (fáze 8 z procesu CF) | Komplexní produkce copy webu |
| `ab-testing` | Plánování A/B testů | Struktura testů variant onboardingu |
| `marketing-psychology` | Uplatnění behaviorální vědy v copy a CRO | Principy přesvědčování v aktivačních momentech |

### Skilly pro udržení

| Skill | Co dělá | Hlavní využití v udržení |
|---|---|---|
| `emails` | Návrh e-mailových sekvencí | Stavba flow v Customer.io / Mailchimpu / Resendu (v ČR SmartEmailing / Ecomail) |
| `churn-prevention` | Tvorba flow pro zrušení, záchranných nabídek, win-backu | Snížení churnu, záchrana neúspěšných plateb |
| `copywriting` / `copy-editing` | Produkce copy e-mailů | Obsah lifecycle e-mailů |
| `paywalls` | (průřezové) — výzvy k upgradu v retenčních e-mailech | Upsell v rámci lifecycle |
| `ab-testing` | Testování variant e-mailů | Testy předmětu, CTA, načasování |

### Skilly pro doporučení

| Skill | Co dělá | Hlavní využití v doporučení |
|---|---|---|
| `referrals` | Plánování a spuštění doporučovacích / affiliate / ambasadorských programů | Hlavní skill pro sekci 7 |
| `social` | Tvorba obsahu, který ambasadoři mohou sdílet | Podklady, šablony příspěvků |
| `copywriting` | Copy e-mailů pro ambasadory / affiliate partnery | Nábor, onboarding, komunikace |
| `marketing-website-design` | Landing pages pro jednotlivé ambasadory | Plocha pro atribuci |
| `emails` | Lifecycle e-maily pro ambasadory | Onboarding, měsíční přehled, oznámení o výplatách |

### Skilly pro tržby

| Skill | Co dělá | Hlavní využití v tržbách |
|---|---|---|
| `pricing` | Audit a optimalizace pricingu | Struktura tarifů, výchozí roční tarify, metriky hodnoty |
| `paywalls` | Optimalizace paywallu | Konverze trial → placený, free → placený |
| `sales-enablement` | Tvorba obchodních decků, one-pagerů, dem | Podpůrné materiály pro B2B prodej |
| `revops` | Revenue operations, životní cyklus leadu | Předávka marketing → obchod |
| `ab-testing` | Cenové experimenty | Testy výchozího ročního tarifu, úvodních cen, konsolidace tarifů |

### Průřezové skilly / základ značky

| Skill | Co dělá | Hlavní využití |
|---|---|---|
| `product-marketing` | Zakládá kontextový soubor `.agents/product-marketing.md` (positioning, ICP, voice) | Základ — spusť jako první; odkazuje na něj každá sekce plánu |
| `customer-research` | Rozhovory se zákazníky + průzkumy | Sekce 2 + sekce 3 (Současný stav) |
| `marketing-psychology` | Uplatnění behaviorální vědy | Prolíná copy, CRO, paywally |
| `marketing-ideas` | Knihovna 139 nápadů | Sekce 12 plánu (Banka nápadů) |

## MCP a API přiřazené k AARRR

### Nástroje pro akvizici

| Nástroj | Co poskytuje | Kontrola napojení u klienta |
|---|---|---|
| **Ahrefs API** | SEO data: průzkum klíčových slov, backlinky, analýza konkurence | Vyžaduje `AHREFS_API_KEY` v `.env` |
| **DataForSEO API** | Data ze SERPů, objemy klíčových slov, analýza SERPů konkurence | Vyžaduje API klíč |
| **GA4 MCP** | Návštěvnost podle kanálů, konverzní události, křivky udržení | Napojení přes GCP projekt + service account |
| **GitHub MCP** | Práce v repozitáři: marketingový web (vzory `site-name-promo`), tvorba obsahu | Standardní autentizace `gh` CLI + MCP server |
| **Typefully MCP** | Publikace na sociální sítě (LinkedIn, X, Threads, Bluesky) | Účet Typefully + API klíč |
| **Google Ads MCP** | Správa reklamního účtu, tvorba kampaní, stahování výkonu | Napojit po odemčení rozpočtu |
| **agent-browser** | Automatizace prohlížeče (vyplňování formulářů, screenshoty, scraping) | Instalace CLI: `npm install -g agent-browser` |
| **dev-browser** | Univerzální automatizace prohlížeče | Instalace MCP serveru |
| **defuddle** | Čistá extrakce markdownu z webových stránek | Instalace CLI |
| **Notion** | Přístup k internímu znalostnímu adresáři | Notion API klíč |
| **Stripe MCP** | Výpočty LTV, sladění placeného CAC (přesah do tržeb) | Účet Stripe + omezený klíč |

### Nástroje pro aktivaci

| Nástroj | Co poskytuje |
|---|---|
| **App Store Connect** | Konverzní poměr podle varianty listingu, funnel instalací | Obvykle ručně + `dev-browser` pro screenshoty |
| **GitHub MCP** | Repozitář mobilní aplikace pro úpravy kódu onboardingu |
| **Figma / Pencil MCP** | Design + iterace onboardingových obrazovek |
| **Customer.io MCP** | Zprávy v aplikaci + koordinace lifecycle e-mailů |
| **Stripe MCP** | Stav předplatného pro logiku paywallu |
| **GA4 MCP** | Měření aktivačních událostí |

### Nástroje pro udržení

| Nástroj | Co poskytuje |
|---|---|
| **Customer.io MCP** | Infrastruktura udržení — stavba flow, segmentace, odesílání |
| **Shopify** | Události kupujících hardwaru jako spouštěče lifecycle |
| **Stripe MCP** | Stav předplatného, kohorty churnu, změny tarifů |
| **GA4 MCP** | Události relací, křivky udržení |
| **Resend / Mailchimp / SendGrid** | Alternativy k Customer.io pro jiné stacky (v ČR také SmartEmailing / Ecomail) |

### Nástroje pro doporučení

| Nástroj | Co poskytuje |
|---|---|
| **Dub.co** | Atribuce ambasadorů, krátké odkazy, sledování jednotlivých ambasadorů |
| **Stripe MCP** | Účtování provizí + výplaty přes Connect |
| **GitHub MCP** | Landing pages pro jednotlivé ambasadory |
| **Customer.io MCP** | Lifecycle ambasadorů (nábor → onboarding → měsíční přehled → oznámení o výplatách) |
| **Rewardful / Tolt / Mention Me** | Alternativy k Dub pro správu affiliate |

### Nástroje pro tržby

| Nástroj | Co poskytuje |
|---|---|
| **Stripe MCP** | Cenové testy, analytika předplatného, analýza kohort churnu, výpočty blended CAC |
| **Shopify** | Transakce s hardwarem (v ČR často Shoptet; platby Comgate / GoPay / ČSOB) |
| **GA4 MCP** | Události tržeb |
| **Customer.io MCP** | Lifecycle související s paywallem / pricingem |
| **Notion** | Obchodní znalostní adresář |

### Průřezové nástroje

| Nástroj | Co poskytuje |
|---|---|
| **Notion** | Sdílená znalostní báze |
| **GitHub MCP** | Sdílený kontextový repozitář (`{client-org}/{client-context}`) |
| **defuddle** | Extrakce pro research |
| **obsidian-cli** | Pracovní poznámky fCMO |
| **Pencil MCP** | Designové soubory |
| **Figma MCP** | Designové soubory (pokud se používá Figma) |

## Odemykání schopností podle fáze financování

Sekce 11 plánu musí obsahovat tuto tabulku (nebo ekvivalent), specifickou pro současnou a očekávanou fázi financování klienta.

| Fáze | Lidé | Nástroje | Aktivní kanály |
|---|---|---|---|
| **Pre-seed / bootstrapping** | fCMO + tým zakladatelů | Všechny současné nástroje + knihovna marketingových skillů + vrstva MCP | Jen organika (SEO, obsah, App Store, sociální sítě vedené zakladatelem, eventy, WOM, ambasadoři) |
| **Uzavření seedu** | + první marketingový nábor (vlastník lifecycle/obsahu) | + reklamní účty (Apple Search Ads, Meta, LinkedIn) + aktivovaný skill `ads` | + pilot placené akvizice (5–15 tis. $/měs. — kanonické úrovně viz `funding-stage-unlocks.md`) |
| **Nasazení seedu** | + designér (případně na částečný úvazek) | + rozšíření analytiky (Mixpanel / Amplitude, pokud je potřeba) | + škálování placených kanálů (20–50 tis. $/měs.) + první launche (PH, GA) |
| **Series A** | + vedoucí performance marketingu + vedoucí obsahu | + vyhrazené výdaje na nástroje (2–5 tis. $/měs. za software) + rozpočet na sponzorované eventy | + škálování placených kanálů (50–150 tis. $/měs.) + úvahy o mezinárodní expanzi + rozšíření do B2B vertikál |
| **Series B+** | Kompletní marketingové oddělení (10+ lidí) | + partnerství s agenturami + PR agentura | + brandové kampaně + akvizice + sponzoring na úrovni kategorie |

## Test konkrétního příkladu

Sekce 11 plánu musí obsahovat alespoň jeden konkrétní provozní příklad, který dokazuje tezi o stacku. Příklad by měl být:
- Konkrétní událost (ne abstraktní tvrzení)
- Pokud možno ze skutečné historie tohoto klienta (nejvěrohodnější)
- Spojený s netechnickým člověkem, který něco provedl přes stack (dokazuje, že to funguje bez vyhrazeného vývojáře)

Příklady ze skutečných spoluprací:
- *„Na kickoff hovoru Alex živě sestavil funkční flow pro opuštěný košík v Customer.io pomocí Claude MCP od Customer.io. Ověřil tím, že netechnický zakladatel zvládne samostatně spouštět lifecycle práci podle vzoru skillů.“*
- *„Za dva týdny tým vyrostl z 0 na 14 klíčových slov v žebříčcích pomocí `programmatic-seo` nad Ahrefs API + GitHub MCP — bez náboru samostatného SEO specialisty.“*
- *„První e-mailová kampaň měla 24% míru odpovědí poté, co skill `cold-email` + GA4 MCP + Stripe MCP daly týmu ověřený cílový seznam uživatelů s vysokým LTV, ale bez nedávné aktivity.“*

Pokud klient takový moment ve své historii ještě nemá, podej příklad jako *první krok* — „Tohle je ukázka, kterou tým v prvním týdnu provede, aby stack ověřil:“

## Když stack (zatím) neplatí

U klientů bez nastavených MCP připojení podej sekci 11 jinak:
- Vyjmenuj skilly, které se současnými nástroji platí
- Pojmenuj, které MCP by odemkly které sekce plánu
- Nastavení MCP ber jako prioritu pro Q1 spolu s opravami základů

Plán nemůže tvrdit tezi o agentním stacku, pokud stack není napojený. Buď ke stavu upřímný.
