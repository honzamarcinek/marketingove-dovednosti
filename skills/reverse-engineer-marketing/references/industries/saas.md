# SaaS: balíček pro rozbor

Tento balíček načti, když cíl prodává software formou předplatného nebo podle využití: produktově vedené (product-led) nástroje, platformy vedené obchodem (sales-led), vývojářské nástroje a AI aplikace. Růst se tu násobí přes samotný produkt, takže bezplatný tarif, integrace a obchodní model znamenají stejně tolik jako marketingový web.

## Obsah
- Jak segment poznat
- Co tu pohání růst
- Signály ke sběru
- Pohled zevnitř
- Pravidla, která omezují kopírování
- Postupy, které se obvykle dají převzít
- Metriky, na které se ptát

---

## Jak segment poznat

- Subdomény `app.`, `dashboard.`, `console.` nebo `api.` v `teardown.mjs subdomains <domain>` a cesta `/login` nebo `/signup` v sitemapě.
- Stránka `/pricing` s tarify podle počtu uživatelů (seats), využití nebo kreditů a bezplatný tarif nebo trial.
- Rodiny stránek jako `/integrations`, `/templates`, `/changelog`, `/docs`, `/vs`, `/alternatives`.
- Skripty produktové analytiky a lifecycle komunikace v `teardown.mjs stack <domain>` (Segment, PostHog, Amplitude, Intercom, Customer.io).
- `teardown.mjs detect <domain>` podle těchto vzorců vrátí náznaky SaaS.
- **Podtyp:** CTA „Domluvit demo“ před „Začít zdarma“ znamená sales-led. Dokumentace, API reference a odkaz na npm nebo GitHub znamenají vývojářský nástroj. Ceny založené na kreditech a názvy modelů na stránce s ceníkem znamenají AI aplikaci.

## Co tu pohání růst

- **Product-led:** registrace přicházejí z vyhledávání, šablon a sdílení; tržby od bezplatných uživatelů, kteří narazí na limit nebo pozvou tým. Důkladně se podívej na limity bezplatného tarifu a na to, co vidí neuživatelé.
- **Sales-led:** pipeline přichází z outboundu, placeného vyhledávání na výrazy s vysokým záměrem, akcí, partnerů a pokrytí analytiky. Obchodní proces a koho cílí znamenají víc než homepage.
- **Vývojářské nástroje:** adopce začíná v dokumentaci, na GitHubu, v registrech balíčků a nově v AI asistentech pro programování. Návštěvnost dokumentace z vyhledávání a stažení balíčků předbíhají tržby.
- **AI aplikace:** růst často přichází ve skocích z uvedení na trh, příspěvků zakladatelů a ukázek od tvůrců a pak závisí na udržení. Zkontroluj, zda křivka po každém skoku drží.
- **Rozšiřování (expansion):** ve vyspělém SaaS přichází velká část růstu ze stávajících účtů (uživatelé, využití, upgrady), ne z nových zákazníků. Hledej týmové a enterprise tarify, doplňky podle využití a prahy „Kontaktujte obchod“ přidané v čase.
- **V ČR:** malý trh znamená, že české SaaS firmy obvykle cílí od začátku mezinárodně (angličtina, globální kanály) a domácí trh slouží jako testovací; lokální SaaS pro české firmy roste spíš přes integrace s českými systémy (účetní software, Shoptet, banky) a doporučení.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| Limity bezplatného tarifu v čase | `teardown.mjs history <domain>/pricing` a archivované záznamy (kvůli limitům otevři záznamy, protože příkaz porovnává jen ceny) | Kdy bezplatný tarif uvolnili nebo zpřísnili, což je běžná páka růstu. Každá změna se stává tahem |
| ★ Výpisy v tržištích integrací | Zapier, Slack, HubSpot, Salesforce AppExchange, Atlassian Marketplace, Chrome Web Store; Wayback pro data výpisů | Distribuce přes uživatele jiných produktů. Každý nový výpis je datovaný tah |
| Velikost galerie šablon | `teardown.mjs sitemap-growth <domain>`, čtení rodiny `/templates` | Motor vyhledávání a aktivace; datum spuštění a tempo růstu |
| Frekvence changelogu | Stránka changelogu a její archiv | Rychlost dodávání a která uvedení oznamovali jako marketingové momenty |
| ★ Experimenty na straně klienta | `teardown.mjs experiments <domain>` | Běžící A/B testy, často se čitelnými názvy (výchozí ceny, kroky onboardingu): jejich plán testů |
| Srovnávací stránky | Rodiny `/vs`, `/alternatives`, `/compare` ze `site` | Na které konkurenty cílí a kdy začali |
| Návštěvnost dokumentace z vyhledávání | Klíčová slova, na která se umisťuje `docs.` nebo `/docs`, z SEO nástroje | U vývojářských nástrojů hlavní horní část funnelu |
| Adopce balíčků a repozitářů | Hvězdičky a přispěvatelé na GitHubu v čase, počty stažení z npm, PyPI nebo Dockeru | Adopce mezi vývojáři, která u vývojářských nástrojů předbíhá tržby |
| ★ Přítomnost v AI asistentech | Tracker promptů a dotaz na asistenty pro programování, jak udělat úkol, který produkt řeší | Zda AI nástroje produkt doporučují nebo pro něj píšou kód |
| Umístění na recenzních webech | Kategoriové mřížky a počty recenzí na G2 a Capterra v čase | Důvěryhodnost ve středním segmentu; skoky v recenzích odpovídají recenzním kampaním (často načasovaným před kvartální report G2) a stávají se tahy |
| ★ Změny jednotek na stránce s ceníkem | Archivované ceníky: od ceny za uživatele k ceně podle využití, kreditům nebo ceně za výsledek | Změna balíčkování, často největší datovaný tah u AI nástrojů a nástrojů s cenou podle využití |
| ★ Podání veřejně obchodovaných firem | `teardown.mjs filings <company>` pro veřejně obchodované srovnatelné firmy | Skutečné počty zákazníků, výdaje na obchod a marketing a údaje o udržení pro kontrolu odhadů |
| Nábor do obchodu | Pracovní inzeráty na SDR, AE a solutions engineery podle regionu | Posun k sales-led nebo nový trh, datovaný prvním inzerátem |
| Partnerský a affiliate program | `/partners`, `/affiliates` a `stack` (PartnerStack, Rewardful, Tolt) | Distribuce přes agentury a affiliate partnery a jejich odměna |

## Pohled zevnitř

Se souhlasem a pod skutečnou identitou uživatele:
- **Bezplatný tarif nebo trial:** čas do prvního výsledku, otázky v onboardingu (prozrazují segmentaci) a první výzva k upgradu. Zaznamenej, zda a kdy tě produkt žádá o pozvání kolegů.
- **Limity:** narazi na bezplatný limit a pořiď snímek upgradové zdi a tarifu, který tlačí.
- **Výzvy k přidání uživatelů a využití:** pokud je to zdarma, přidej druhý workspace nebo projekt a sleduj, jak se spouští rozšiřování.
- **Sales-led:** demo si domluv jen pod jménem uživatele. Zaznamenej směrování (okamžitý kalendář, nebo „ozveme se“), rychlost odpovědi a follow-up sekvenci.
- **Lifecycle e-maily:** zaznamenej sekvenci během trialu, zejména den před koncem trialu a den po něm.
- Nezakládej další účty, abys prodlužoval bezplatný trial, a nepoužívej API způsobem, který podmínky zakazují.

## Pravidla, která omezují kopírování

- **Podmínky služby** často zakazují konkurentům registraci nebo benchmarking. Nejdřív si je přečti (viz go-inside).
- **Recenzní platformy:** G2 a Capterra mají pravidla pro recenze za odměnu. Převezmi strukturu programu, ne pobídku, která porušuje jejich pravidla.
- **Srovnávací stránky:** tvrzení o jmenovaném konkurentovi musí být přesná a aktuální. Nepravdivá srovnávací tvrzení vytvářejí právní riziko podle reklamního práva (FTC v USA a ekvivalenty jinde; v ČR srovnávací reklama podle zákona o regulaci reklamy a občanského zákoníku — nekalá soutěž); u agresivních srovnání konzultuj s právníkem.
- **E-mailové oslovení:** CAN-SPAM stanoví americká pravidla pro obchodní e-maily (přesné hlavičky, fyzická adresa, funkční odhlášení). GDPR a PECR omezují nevyžádané e-maily v EU a Spojeném království přísněji; v ČR zákon č. 480/2004 Sb. Převezmi design sekvence, ne seznam.
- **Ochranné známky:** podle pravidel Google Ads pro ochranné známky je licitování na název konkurenční značky jako klíčové slovo povolené, ale vlastník může podat stížnost, která omezí použití známky v textu reklamy. Nad rámec pravidel platformy dál platí známkové právo; konzultuj s právníkem.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Rodina stránek šablon nebo případů užití | **programmatic-seo** |
| Srovnávací stránky a stránky alternativ | **competitors** |
| Limity bezplatného tarifu a upgradová zeď | **pricing**, **paywalls** |
| Rychlejší první výsledek a výzvy k pozvání | **onboarding**, **signup** |
| Výpisy integrací a co-marketing | **co-marketing**, **directory-submissions** |
| E-mailová sekvence pro trial a lifecycle | **emails** |
| Přítomnost v AI odpovědích a asistentech pro programování | **ai-seo** |
| Affiliate a agenturní partnerský program | **referrals** |

## Metriky, na které se ptát

- **Míra aktivace po registraci:** podíl registrací, které dojdou k prvnímu smysluplnému výsledku.
- **Konverze z bezplatné verze na placenou:** podíl uživatelů bezplatného tarifu nebo trialu, kteří zaplatí, a jak dlouho to trvá.
- **Net revenue retention (NRR):** tržby kohorty o rok později, včetně rozšíření a churnu.
- **Návratnost CAC:** počet měsíců hrubé marže potřebných k pokrytí nákladů na získání zákazníka.
- **Pipeline podle zdroje:** u sales-led podíl kvalifikované pipeline z každého kanálu.
- **Čas do hodnoty (time to value):** minuty nebo dny od registrace k prvnímu výsledku.
- **Rozšíření uživatelů nebo využití:** růst počtu uživatelů nebo využití v rámci platících účtů.
