# Směrování postupů

Každý postup (play) v rozboru jmenuje skill, který ho spustí, a u opakované práce smyčku, která ho udrží v chodu. Podle této tabulky každý postup nasměruj. Prompt postupu napiš tak, aby začínal tímto skillem a předával konkrétnosti z rozboru (vzorec, rodinu stránek, odkaz na důkaz).

## Obsah
- Směrovací tabulka
- Psaní promptu
- Příklad

---

## Směrovací tabulka

Názvy smyček jsou ponechané anglicky, jak je uvádí skill marketing-loops.

| Co rozbor našel | Skill, který to spustí | Smyčka, která to udrží v chodu (marketing-loops) |
|---|---|---|
| Rodina stránek nesoucí nebrandovou návštěvnost (šablony, integrace, případy použití, lokality) | **programmatic-seo** | The programmatic-SEO quality loop |
| Umisťující se srovnávací stránky nebo stránky s alternativami | **competitors** | The keyword-gap loop |
| Slovník, návody nebo blog, které přivádějí návštěvnost | **content-strategy**, pak **copywriting** | The content-calendar refill loop |
| Jmenovaní a citovaní jako první v AI odpovědích | **ai-seo** | The AI-answer check loop |
| Odkazy z mnoha domén na jeden obsah | **link-building** | The backlink-prospecting loop |
| Bezplatný nástroj nebo kalkulačka, která získává návštěvnost | **free-tools** | (žádná; jednorázová stavba) |
| Dlouho běžící reklamy v síti | **ads** pro strukturu, **ad-creative** pro kreativu | The daily-creative-drop loop, the ad-fatigue loop |
| Příspěvky zakladatele s čísly, které generují dosah | **social** | The content-repurposing loop |
| Formát nebo vzorec obsahu, který na kanálu vítězí | **social** (krátké scénáře a příspěvky), **video** pro produkci | The niche-outlier loop |
| Tvůrci, kteří učí produkt | **influencer-marketing** | The creator-scouting loop |
| Launch, launch týden nebo skok z Product Hunt | **launch** | The launch-reaction loop |
| Vlny v tisku nebo podcastech | **public-relations** | The newsjacking loop |
| Vlákna v komunitách, která přivádějí registrace | **community-marketing** | The community-engagement loop |
| Odznak „vytvořeno pomocí“ nebo smyčka sdílených výstupů | **referrals** (návrh smyčky), **signup** (vstupní krok) | The referral-nudge loop |
| Affiliate nebo doporučovací program | **referrals** | The referral-nudge loop |
| Zápisy v katalozích a na marketplacech | **directory-submissions** | The directory-submission loop |
| Rychlý první výsledek, lehká registrace | **signup**, **onboarding** | The onboarding drop-off loop |
| Změna ceníku nebo balíčků, která se shodovala s růstem | **pricing** | The pricing-page-experiment loop |
| Model trialu nebo kreditů, který konvertuje | **paywalls** | The trial-conversion loop |
| Zápisy partnerů nebo integrací | **co-marketing** | The partner-pipeline loop |
| Lifecycle e-maily nebo postrčení v aplikaci | **emails** | The lifecycle-email-refresh loop |
| Lead magnet nebo obsah za formulářem | **lead-magnets** | The lead-capture-asset loop |
| Outbound na definovaný seznam účtů | **prospecting**, **cold-email** | The signal-sweep loop |
| Onboardingová e-mailová sekvence, která konvertuje (fáze 3) | **emails** | The lifecycle-email-refresh loop |
| Záchranné nabídky v toku zrušení (fáze 3) | **churn-prevention** | The churn-signal loop |
| Téma stížností v jejich recenzích, které uživatel řeší | **competitors** (stránka s alternativou), **product-marketing** (positioning) | The keyword-gap loop |
| Bolest z ceny po jejich zdražení | **offers** (nabídka k přechodu), **pricing** | (žádná; jednorázová nabídka) |
| Námitky, které jejich zákazníci zmiňují v recenzích a příspěvcích o přechodu | **sales-enablement** (battlecard), **customer-research** | (žádná; obnovuj v režimu Watch) |
| Rychlý, dobře vedený prodejní proces (fáze 3) | **sales-enablement**, **revops** | (žádná; jednorázová stavba) |
| Posun positioningu, který předcházel růstu (fáze 5) | **product-marketing** pro positioning, **copywriting** pro homepage | The claim-drift loop |
| Sponzoring newsletterů, podcastů nebo na YouTube (fáze 5) | **influencer-marketing** | The creator-scouting loop |
| Distribuce přes kupóny nebo doživotní licence (fáze 5) | **offers** | (žádná; jednorázový test) |
| Akce, virtuální akce nebo sponzoring konferencí (fáze 5) | **events** | (žádná; podle akce) |
| Kampaň na recenze (skok recenzí ve fázi 5) | **referrals** (programy recenzí) | The review-site-management loop |
| Zápis na marketplace nebo integrace (fáze 5) | **co-marketing**, **directory-submissions** | The partner-pipeline loop |
| Sekvence order bump, upsell nebo downsell (Funnel Hack) | **offers**, **cro** | The pricing-page-experiment loop |
| Tok opuštěného košíku nebo opt-inu (Funnel Hack) | **emails**, **sms** | The lifecycle-email-refresh loop |
| Kvízový nebo webinářový funnel (Funnel Hack) | **lead-magnets**, **events** | The lead-capture-asset loop |
| Conquesting reklamy na jména konkurentů (Funnel Hack) | **ads**, **competitors** | The paid-search query-mining loop |
| Oborově specifický postup z oborového balíčku | Skill, který balíček jmenuje | Smyčka, kterou postup z balíčku potřebuje, pokud nějakou |

Každý postup také potřebuje sledovanou metriku. Pokud ji uživatel dnes neumí změřit, přidej do promptu krok **analytics**.

Některé postupy se nepřenesou. Postup, který stál na investicích, publiku nebo slávě zakladatele cílové firmy, patří mezi postupy k přeskočení, s důvodem.

## Psaní promptu

Dobrý prompt dá skillu vše, na co by se jinak ptal:

1. **Skill:** „Použij skill programmatic-seo.“
2. **Důkaz:** co cíl udělal a odkaz.
3. **Verze uživatele:** konkrétní výstup, přizpůsobený fázi uživatele.
4. **Vzorec nebo styl značky** z fáze 6, pokud jde o obsahový postup.
5. **Metrika** a kdy ji zkontrolovat.

## Příklad

> Použij skill programmatic-seo. Rodina `/templates/*` firmy Acme (480 stránek, pozorováno v jejich sitemapě 2026-10-30) nesla zhruba 41 % jejich nebrandové návštěvnosti z vyhledávání a existovala čtyři měsíce před inflexním bodem jejich růstu. My máme 12 stránek se šablonami. Naplánuj rodinu stránek se šablonami pro náš fakturační produkt: typy šablon, které naši zákazníci hledají, strukturu stránky, data, která každá stránka potřebuje, a interní odkazy ze stránek s ceníkem a funkcemi. Začni 20 klíčovými slovy šablon s nejvyšším objemem. Každý týden sleduj zobrazení pro `/templates/` v Search Console a vyhodnoť po 60 dnech.
