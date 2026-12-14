# Skryté signály

Fáze 5 v plném rozsahu: důkazy, na které se většina rozborů nikdy nepodívá. Infrastruktura, archivy a stopy u třetích stran ukazují kroky, které firma nikdy neoznámila, často s přesnými daty. Většina je zdarma.

## Obsah
- Infrastruktura
- Archivy
- Placená propagace
- Počítadla růstu mimo web
- Jak vidí trh

---

## Infrastruktura

| Signál | Příkaz nebo zdroj | Co ukazuje |
|---|---|---|
| **DNS záznamy** | `teardown.mjs dns <domain>` | Odesílatele e-mailů ze SPF a MX (HubSpot, Customer.io, SendGrid), ověření domén pro připojené nástroje (Meta Business, TikTok, Stripe, dodavatelé AI) a platformy za `go.`, `help.`, `docs.`, `community.` a dalšími marketingovými subdoménami |
| **Logy certifikátů** | `teardown.mjs subdomains <domain>` | Každou subdoménu s datem vydání jejího prvního certifikátu, obvykle dny před spuštěním: bezplatné nástroje, showcase, programy pro tvůrce, kampaně, enterprise stránky, nové produkty |
| **Skripty na stránce** | `teardown.mjs stack <domain>` | Reklamní pixely, analytiku, A/B testování, affiliate a lifecycle nástroje, datované z archivovaných homepage |
| **UTM parametry** | Odkazy v jejich příspěvcích, reklamách, e-mailech a na partnerských stránkách | Jak pojmenovávají kampaně (`utm_source=newsletter_sponsor`, `utm_campaign=q3_creator`), což ukazuje, jak organizují kanály a které partnery sledují |
| **robots.txt a llms.txt** | `target.com/robots.txt`, `/llms.txt` | Které AI crawlery povolují a zda publikují AI čitelné shrnutí nebo soubory pro agenty (viz **ai-seo**) |

Každá nová subdoména, ověření a poštovní nástroj je kandidátní krok. Datuj ho, označ jako Inferred a kde to jde, potvrď druhým zdrojem: nová subdoména `creators.` plus stránka programu pro tvůrce je Observed.

## Archivy

| Signál | Příkaz nebo zdroj | Co ukazuje |
|---|---|---|
| **Historie titulků** | `teardown.mjs hero <domain> --months 24` | Každou změnu H1, title a meta description na homepage. Posuny positioningu datované proti křivce. Změny vedené klíčovými slovy („Postavte něco“ → „AI tvůrce aplikací“) znamenají, že positioning začalo řídit vyhledávání |
| **Historie ceníku** | `teardown.mjs history <url>/pricing` | Kdy se měnily ceny a tarify |
| **Růst sitemapy** | `teardown.mjs sitemap-growth <domain>` | Velikost sitemapy po měsících a kdy se poprvé objevila každá rodina stránek: datované zavádění programatických a obsahových stránek |
| **Zeď log zákazníků** | Otevři záznamy z `hero` | Koho získali a kdy. Přechod od log startupů k logům korporací datuje posun na vyšší segment trhu |
| **Případové studie** | Wayback pro `/customers` | Jak se měnil ideální zákazník: obor, velikost, případ použití |
| **Staré landing pages** | Wayback CDX pro `target.com/lp/*`, `/go/*`, `/try/*` | Vyřazené kampaňové stránky a nabídky, které na nich běžely |

## Placená propagace

Komu firma platí, aby o ní mluvil. Jsou to datované kroky, které se v knihovně reklam nikdy neobjeví.

| Signál | Jak ho najít |
|---|---|
| **Sponzoring newsletterů** | Hledej `"sponsored by [company]"`, `"presented by [company]"` a `"[company]" sponsor` spolu s newsletterovými platformami (`site:beehiiv.com`, `site:substack.com`), plus archivy velkých newsletterů v kategorii |
| **Reklamy v podcastech** | Prohledej přepisy a poznámky k epizodám kvůli `"brought to you by [company]"` a vanity URL typu `"[company].com/[show]"` |
| **Sponzoring na YouTube** | Popisky videí s odkazem firmy a označením #ad, sponzorováno nebo partner; vyhledávání YouTube přes ScrapeCreators |
| **Affiliate** | Hledej doménu firmy s odkazy `?via=`, `?ref=`, `?aff=`, `?fpr=` nebo `/go/`; affiliate stránky na recenzních a srovnávacích webech |
| **Slevové a kupónové weby** | Hledej `"[company] coupon"`, `"[company] promo code"`, AppSumo a nabídky doživotních licencí. Silná přítomnost znamená akvizici postavenou na slevách |
| **Konference a akce** | Stránky sponzorů hlavních akcí v kategorii; vlastní stránka akcí firmy a subdoména `events.` |
| **Programy pro influencery a tvůrce** | Stránky `creators.`, `ambassadors.` nebo `/partners`, plus videa tvůrců nalezená ve fázi 2 |

> U českých cílů hledej i česky („partnerem je“, „sponzor“, „slevový kód“, „#spolupráce“, „#reklama“) a na českých slevových portálech (Slevomat) a affiliate sítích (CJ, Dognet, eHUB).

U každého: datum, umístění, nabídka nebo kód a landing page. Vanity URL a kódy ti řeknou, která umístění kupovali opakovaně.

## Počítadla růstu mimo web

Veřejná čísla, která se hýbou s růstem a jsou datovaná:

| Počítadlo | Kde |
|---|---|
| Počet a rychlost přibývání recenzí | `teardown.mjs reviews` pro App Store; exporty z G2, Capterra, Trustpilot a Google Play přes `reviews --from`. Náhlé skoky obvykle znamenají kampaň na sběr recenzí, což je krok |
| Pořadí a hodnocení v obchodech s aplikacemi | Historie App Store a Google Play (viz **aso**) |
| Adopce mezi vývojáři | `teardown.mjs adoption --npm <pkg> --pypi <pkg> --github <owner/repo>`: měsíční stažení a historie hvězdiček (hvězdičky vyžadují `GITHUB_TOKEN`). Stažení z Dockeru a přispěvatele ručně |
| Rozšíření prohlížeče | Počty uživatelů v Chrome Web Store (Wayback má staré počty) |
| Velikost komunity | Počty členů na pozvánkových stránkách Discordu a Slacku, odběratelé subredditu, počty členů fór |
| Zápisy na marketplacech | Marketplacy Zapier, Slack, HubSpot, Shopify, Salesforce, Atlassian a Chrome: kdy se každý zápis objevil a počty instalací, kde jsou uvedené |
| Otevřené metriky | Veřejné dashboardy tržeb nebo návštěvnosti, které některé firmy publikují. Jsou to čísla Observed, ne odhady |
| Návštěvnost z AI | Referraly ze chatgpt.com a perplexity.ai v Similarweb |
| Viditelnost v AI v čase | Tracker promptů z fáze 2, jako podíl hlasu po měsících |

> U českých cílů přidej počet a vývoj recenzí na Heurece, Google recenze a hodnocení na Firmy.cz.

Počítadlo přidej na časovou osu, když má data. Skok v recenzích, spuštění na marketplace nebo skok v hvězdičkách na GitHubu je krok. Stížnosti uvnitř těchto recenzí živí čtení slabých míst ve fázi 8 ([weak-spots.md](weak-spots.md)).

## Jak vidí trh

- **Na které konkurenty cílí:** firmy jmenované na jejich stránkách `/vs`, `/compare` a `/alternatives` a v jejich reklamách ve vyhledávání. To jsou ti, se kterými podle sebe bojují.
- **Za které segmenty platí:** landing pages za jejich reklamami, podle publika nebo oboru.
- **Co o konkurentech říká jejich chatbot a obchodní tým** (z fáze 3).
- **Se kterými partnery dělají společný marketing:** stránky integrací, společné webináře, partnerské adresáře.

Použij to ve fázi mezer: pokud cílí přímo na uživatele, postupy by měly zahrnovat vlastní srovnávací stránky uživatele (viz **competitors**).
