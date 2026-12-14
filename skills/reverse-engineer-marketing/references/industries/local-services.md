# Lokální služby: balíček pro rozbor

Tento balíček načti, když cíl prodává službu poskytovanou na adrese zákazníka nebo v místní provozovně: instalatérství, vytápění a klimatizace (HVAC), elektro, střechy, úklid, deratizace, zahradnictví, garážová vrata a franšízy s více pobočkami. Růst se tu vyhrává na telefonu a na mapě. Většina poptávky je naléhavá a lokální, takže rychlost odpovědi, počet recenzí a lokální plochy Googlu znamenají víc než značka.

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

- Telefonní číslo v hlavičce, často s textem „nonstop“ nebo „ještě dnes“, a tlačítka pro volání na mobilu.
- Stránky měst a obsluhovaných oblastí (`/locations/<city>`, `/service-areas/`, `/<service>-<city>`), které obvykle najde `teardown.mjs site <domain>`.
- Rezervační widgety nebo widgety pro odhad ceny ze softwaru pro řízení techniků v terénu (ServiceTitan, Housecall Pro, Jobber, Workiz) a widgety recenzí (Podium, Birdeye, NiceJob), které najde `teardown.mjs stack <domain>`.
- Skripty pro sledování hovorů (CallRail, CallTrackingMetrics, Invoca, WhatConverts), které najde `teardown.mjs phones <url>`.
- Odznaky financování (GreenSky, Synchrony, Wisetack, Service Finance) a stránky „členského plánu“ nebo „servisního klubu“.
- Znaky franšízy: stránky `/franchise` nebo `/own-a-franchise`, vyhledávač poboček a podstránky nebo subdomény jednotlivých poboček. Většinu z toho označí `teardown.mjs detect <domain>`.

## Co tu pohání růst

- **Konverzí je hovor.** Většina tržeb začíná telefonátem, takže mix kanálů firmy se projeví v nastavení sledování hovorů, ne v její analytice.
- **Horní část stránky vlastní Google.** Local Services Ads, mapový balíček a recenze na profilu Google Business berou většinu kliknutí na „[služba] v okolí“. Počet recenzí, jejich čerstvost a odpovědi jsou páka růstu, ne metrika pro ego. V ČR k tomu patří i Firmy.cz a Mapy.com (Seznam), kde hledá velká část lidí.
- **Průměrná zakázka určuje playbook.** Levná opakovaná práce (úklid, deratizace) roste přes členství a hustotu tras. Drahá práce (střechy, výměna HVAC) roste přes financování, prodej u zákazníka doma a nárazové sezónní nebo bouřkové vlny.
- **Konsolidace mění příběh.** Private equity platformy skupují lokální značky, ponechávají staré názvy a centralizují marketing. Náhlý skok v počtu poboček nebo rebranding je často akvizice, ne organický růst.
- **Tržiště leadů jsou daň i signál.** Silná přítomnost na Angi, Thumbtack nebo v reklamách na Yelpu znamená, že vlastní kanály zatím nestačí. V ČR obdobnou roli hrají poptávkové portály typu Nejřemeslníci.cz nebo HledamRemeslnika.cz.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| Local Services Ads a odznak Google Verified | Pro každý trh vyhledej „[služba] [město]“ ručně nebo přes SERP API | Zda na Googlu platí za lead a ve kterých městech. Google 20. října 2025 nahradil odznaky Google Guaranteed a Google Screened jedním odznakem Google Verified, takže starší záznamy ukazují staré odznaky |
| Recenze na profilu Google Business podle pobočky | Oficiální Places API nebo ruční čtení, měsíčně | Rychlost přibývání recenzí a míra odpovědí; skok je recenzní kampaň, tah v moves.csv |
| ★ Výměny čísel pro sledování hovorů | `teardown.mjs phones <url>`, pak otevři testovací URL s UTM v prohlížeči | Které kanály sledují zvlášť a jaký nástroj používají; datum prvního výskytu ze `stack` se stává tahem |
| Spouštění stránek obsluhovaných oblastí | `teardown.mjs sitemap-growth <domain>` | Kdy vznikly stránky měst a jak rychle se škálovaly; každá vlna je tah |
| Kvalita stránek měst | Přečti tři až pět stránek měst | Skutečný lokální důkaz (technici, zakázky, fotky) vs. jen vyměněné názvy měst |
| ★ Počet poboček v čase | Záznamy vyhledávače poboček nebo mapy franšízy ve Wayback | Tempo expanze a vlny akvizic; každý skok dej s datem jako tah |
| Akvizice a rebrandingy | Tiskové zprávy, patičky „nyní součástí…“, záznamy pošty a ověření v `teardown.mjs dns` sdílené s mateřskou firmou | Vlastnictví PE a centralizovaný marketing |
| Přítomnost na tržištích leadů | Angi, Thumbtack, HomeAdvisor, Yelp, firemní stránky na Nextdoor | Závislost na placených leadech a rozložení recenzí napříč platformami |
| Nabídky financování a členství | Stránky cen, financování a členství; `teardown.mjs history` na nich | Strategie velikosti zakázky a tlak na opakované tržby; změny jsou tahy |
| ★ Sezónní a bouřkové vlny | Data startu v knihovnách reklam, změny bannerů v `hero`, landing pages pro konkrétní události (krupobití, mráz, vlna veder) | Jak rychle reagují na skoky poptávky |
| Nástroje pro práci v terénu a rezervace | `teardown.mjs stack <domain>` | Online rezervace vs. jen telefon a jak zachycují leady mimo pracovní dobu |
| Polepy aut, cedule u zakázek, direct mail | Jejich příspěvky na sociálních sítích a fotky zakázek | Offline kanály, které neumíš změřit, ale vidíš je |
| Nábor techniků vs. marketingu | Kariérní stránka a pracovní portály | Zda je omezením kapacita, nebo poptávka |
| ★ Záznamy o licencích dodavatelů | Státní vyhledávání licencí dodavatelů (např. CSLB v Kalifornii); v ČR živnostenský rejstřík (RŽP) | Data vydání licencí, přidané obory, záruky a stížnosti. Nový obor (přidání solárů nebo HVAC) datuje spuštění nové služby |

## Pohled zevnitř

- **Kontaktuj je jen tehdy, když by uživatel službu opravdu koupil.** Falešná poptávka nebo rezervace stojí malou firmu skutečné peníze: čas technika, výjezd, ztracený termín. Pokud uživatel není skutečný zákazník, zůstaň u veřejných signálů.
- Pokud je uživatel skutečný zákazník (např. službu potřebuje na vlastní adrese), se souhlasem: zavolej na sledované číslo a zaznamenej, jak rychle zvednou telefon, pozdrav a průběh objednání. Odešli online formulář a změř odezvu hovorem, SMS a e-mailem.
- Zaznamenej follow-up: doručení cenové nabídky, nabídku financování, nabídku členství, žádost o recenzi po zakázce.
- Nikdy nenahrávej hovor bez souhlasu tam, kde to zákon vyžaduje. Místo toho si dělej poznámky.

## Pravidla, která omezují kopírování

- **Google Local Services Ads** vyžadují ověření firmy, pojištění a v mnoha kategoriích kontrolu licencí a prověrky. Odznak Google Verified v říjnu 2025 nahradil Google Guaranteed i s jeho zárukou vrácení peněz. Odznak nemůžeš zkopírovat, jen se pro něj kvalifikovat, a texty, které stále uvádějí „Google Guaranteed“, jsou zastaralé.
- **Pravidla profilu Google Business** zakazují názvy firem nacpané klíčovými slovy, falešné adresy a virtuální kanceláře jako místa poskytování služeb. Kopírování konkurentova nacpaného názvu riskuje pozastavení.
- **Recenze:** pravidlo FTC o spotřebitelských recenzích a referencích (účinné od 21. října 2024) zakazuje falešné recenze, nákup pozitivních nebo negativních recenzí a potlačování negativních. Google navíc zakazuje selektivně žádat o recenze jen spokojené zákazníky. Kopíruj jejich frekvenci žádostí, ne zkratky. V ČR: zákon o ochraně spotřebitele zakazuje falešné recenze a jejich objednávání.
- **Pravidla pro licence a reklamu** se liší podle státu a oboru. Mnoho států vyžaduje číslo licence v reklamách. Konzultuj s právníkem.
- **Reklamy na financování** spadají pod Truth in Lending Act. „Financování 0 %“ potřebuje povinné údaje. Konzultuj s právníkem. V ČR/EU: zákon o spotřebitelském úvěru (povinné údaje včetně RPSN v reklamě).
- **Telemarketing a SMS** se řídí pravidly souhlasu TCPA. Pravidlo FCC o souhlasu one-to-one pro generátory leadů bylo v lednu 2025 zrušeno, ale předchozí výslovný písemný souhlas se stále vyžaduje u marketingových hovorů a SMS posílaných přes autodialer nebo s předem nahraným či umělým hlasem. Vlastní omezení přidávají pravidla do-not-call a státní zákony. Bezpečnou praxí je získat písemný opt-in pro každou marketingovou SMS. V ČR: obchodní sdělení e-mailem a SMS jen se souhlasem podle zákona č. 480/2004 Sb. (výjimka pro stávající zákazníky, vždy s možností odhlášení).

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Rodina stránek měst a služeb se skutečným lokálním důkazem | **programmatic-seo**, **site-architecture** |
| Žádost o recenzi po každé zakázce, s odpověďmi | **referrals**, **sms** |
| Sledování hovorů podle kanálu s importem offline konverzí | **conversion-tracking**, **attribution** |
| Nabídka členství nebo servisního plánu | **offers**, **pricing** |
| Sdělení o financování na stránkách drahých služeb | **cro**, **copywriting** |
| Sezónní a bouřkové landing pages a reklamy | **ads**, **ad-creative** |
| Lokální schema na každé stránce pobočky | **schema** |

## Metriky, na které se ptát

- **Náklady na objednanou zakázku:** marketingové výdaje dělené skutečně naplánovanými zakázkami, ne leady.
- **Míra objednání:** podíl hovorů a formulářů, ze kterých se stane naplánovaná zakázka.
- **Rychlost reakce na lead:** minuty od poptávky do prvního kontaktu s člověkem.
- **Průměrná zakázka a míra uzavření:** podle typu služby a kanálu.
- **Rychlost přibývání recenzí:** nové recenze na pobočku za měsíc a míra odpovědí.
- **Míra připojení členství:** podíl zákazníků s opakovaným plánem.
- **Tržby na technika:** ukazuje, zda růst omezuje kapacita, nebo poptávka.
