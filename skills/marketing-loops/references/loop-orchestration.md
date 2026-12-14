# Orchestrace a zavádění smyček

Smyčky nejsou nezávislé skripty — skládají se do marketingového operačního systému. Tato reference popisuje, jak do sebe zapadají a v jakém pořadí je zavádět, abys je nikdy nestavěl všechny najednou.

## Systémový pohled

Smyčky spadají do čtyř vrstev. Data tečou dolů a poznatky zpět nahoru.

```
SNÍMÁNÍ        analytics-anomaly · tracking-QA · weekly-marketing-review
                  │  (zjisti, co se změnilo; nejdřív věř číslům)
                  ▼
DIAGNOSTIKA    hlídače jednotlivých fází — onboarding drop-off, churn-signal,
               ranking-drop, landing-page regression, ad-fatigue, …
                  │  (zjisti, co s tím dělat)
                  ▼
AKCE           připravené koncepty, připomínky, outreach, přesuny rozpočtu
                  │  (většinou s lidským checkpointem)
                  ▼
UČENÍ          experiment-backlog · campaign-postmortem · voice-of-customer
                  │  (zachyť, co fungovalo)
                  └──────────────► vrací se do SNÍMÁNÍ a DIAGNOSTIKY
```

Klíčové spojovací prvky:
- **weekly-marketing-review je router.** Čte hlavní metriky a každou výraznou změnu posílá smyčce, která ji vlastní. Je to jediná smyčka, která vidí celou šachovnici.
- **tracking-QA + analytics-anomaly jsou základ.** Každá další smyčka čte z analytiky. Pokud je měření rozbité, každá navazující smyčka jedná na základě lží. Tyhle jdou první.
- **experiment-backlog je sběrné místo.** Hypotézy z mnoha smyček (signup-leak, pricing, onboarding, voice-of-customer) se sbíhají sem a pak se předávají skillu `ab-testing`. Nenech každou smyčku spouštět vlastní testy.
- **voice-of-customer je zdroj.** Jazyk zákazníků, který vytěží, živí copy pro smyčky ad-fatigue, lifecycle-email, landing-page a pricing.
- **campaign-postmortem uzavírá smyčku.** Jeho poznatky se stávají hypotézami a vstupy pro plán příštího čtvrtletí a ty, které obstojí, se navrhují do tabulky **Learnings** v kontextovém dokumentu product-marketing, kde je čte každý skill na psaní.

Vyhni se dvojímu vlastnictví: když by na stejný signál mohly reagovat dvě smyčky, jedna vlastní akci a druhá jen upozorňuje. (Např. ohrožený účet patří smyčce churn-signal, ne expansion/upsell — nikdy neupselluj účet, který odchází.)

## Postup zavádění (v tomto pořadí)

Smyčku přidej, jen když předchozí běží a vydělávají si na sebe. Každá fáze předpokládá, že předchozí je pevná.

**Fáze 0 — Základ (věř datům + vidíš celou šachovnici).**
`tracking-QA`, `weekly-marketing-review`.
Žádnou smyčku nemůžeš zodpovědně provozovat na nedůvěryhodných datech nebo bez přehledu o celém funnelu. To je nevyjednatelné a jde to první.

**Fáze 1 — Ucpi díry (nejvyšší ROI, chrání stávající tržby).**
`failed-payment/dunning`, `churn-signal`, `lifecycle-email-refresh`.
Udržet zákazníky, které už máš, je levnější než získat nové. Samotný dunning často zaplatí celý systém.

**Fáze 2 — Konvertuj to, co už přichází (oprav kbelík, než přileješ vodu).**
`onboarding drop-off`, `signup-funnel-leak`, `trial-conversion`.
Víc návštěvnosti do děravého funnelu je plýtvání. Jako další utěsni aktivaci a konverzi.

**Fáze 3 — Rozšiř vrchol funnelu (teď škáluj akvizici).**
`keyword-gap`, `content-repurposing`, `ad-fatigue`, `social-listening`, `analytics-anomaly`.
S utěsněným kbelíkem zapni generování poptávky a záchrannou síť v podobě hlídače anomálií.

**Fáze 4 — Optimalizuj monetizaci.**
`pricing-page-experiment`, `paywall-optimization`, `PQL/upgrade-intent`, `expansion/upsell`.
Až bude objem zdravý, laď tržby na uživatele — hodnocené podle kvality tržeb, ne jen podle konverze.

**Fáze 5 — Kumulace a advokacie.**
`referral-nudge`, `review-and-UGC-harvest`, `review-site-management`, `case-study-sourcing`, `partner-pipeline`, `brand-mention/reputation`, `experiment-backlog`, `campaign-postmortem`.
Setrvačník: spokojení zákazníci a earned media, které se vracejí do akvizice, plus učící smyčky, díky kterým se všechno kumuluje.

Zbývající smyčky z katalogu (content-decay, striking-distance push, AI-answer check, AI-answer accuracy audit, claim-drift, signal-sweep, reply-triage, cold-domain health, sequence-retro, internal-linking, programmatic-SEO quality, content-calendar refill, weekly ads-check, paid-search query-mining, retargeting-hygiene, landing-page regression, community-engagement, competitor-watch, backlink-prospecting, directory-submission, feature-adoption, lead-capture-asset, email-deliverability, voice-of-customer, agent-default check, niche-outlier, format-finding, creator-scouting, launch-reaction) zařaď do fáze, která odpovídá jejich funkci, jakmile se příslušný kanál stane prioritou.

## Pravidla zavádění

- **Jednu po druhé.** Ověř, že si smyčka na sebe vydělá (někdo podle jejího výstupu jedná, hýbe svou metrikou), než přidáš další.
- **Základ před růstem.** Akviziční smyčky bez pevného měření a udržení = lití vody do děravého kbelíku.
- **Omez celkový počet.** Pokud provozuješ víc smyček, než stíháš kontrolovat jejich výstup, máš smyčky pro parádu. Vyřaď ty, podle kterých nikdo nejedná.
- **Čtvrtletně přeaudituj.** Překalibruj prahy, zruš mrtvé smyčky, povyš ty, které spolehlivě vedou k akci.

Rozpracované příklady několika smyček složených do jednoho operátora kanálu najdeš v `seo-operator.md` a `outbound-operator.md`.
