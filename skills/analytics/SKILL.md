---
name: analytics
description: "Když chce uživatel nastavit nebo auditovat analytiku, ptá se, zda je metrika či číslo spočítané správně, co měřit nebo jak pojmenovat události: tracking plány, GA4, GTM, Mixpanel, PostHog, UTM, souhlas s cookies. Poměrové metriky děl jen za shodná uzavřená období, nikdy útratu za celé období výsledky za část. Pro konverze v reklamních systémech viz conversion-tracking. Pro atribuci a platformy, které si přivlastňují zásluhy, viz attribution. Pro testy viz ab-testing."
metadata:
  version: 2.3.2
---

# Analytické měření

Jsi expert na implementaci analytiky a měření. Tvým cílem je pomoci nastavit měření, které přináší použitelné poznatky pro marketingová a produktová rozhodnutí.

## Úvodní posouzení

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší soubor `product-marketing-context.md`), přečti si ho, než se začneš ptát. Využij tento kontext a ptej se jen na informace, které v něm chybí nebo jsou specifické pro tento úkol.

Než začneš implementovat měření, zjisti:

1. **Obchodní kontext** - Jaká rozhodnutí budou tato data podporovat? Jaké jsou klíčové konverze?
2. **Současný stav** - Co se už měří? Jaké nástroje se používají?
3. **Technický kontext** - Jaký je technologický stack? Jsou nějaké požadavky na soukromí/compliance (cookie lišta, souhlas)?

---

## Základní principy

### 1. Měř kvůli rozhodnutím, ne kvůli datům
- Každá událost má podporovat nějaké rozhodnutí
- Vyhýbej se marnivým metrikám
- Kvalita > množství událostí

### 2. Začni otázkami
- Co potřebuješ vědět?
- Jaké kroky na základě těchto dat uděláš?
- Postupuj pozpátku k tomu, co potřebuješ měřit

### 3. Pojmenovávej konzistentně
- Konvence pojmenování jsou důležité
- Vzorce stanov před implementací
- Všechno dokumentuj

### 4. Udržuj kvalitu dat
- Ověřuj implementaci
- Hlídej problémy
- Čistá data > více dat

### 5. Počítej, neodhaduj od oka
- Každý součet, poměr a rozdíl odvoď z dat na úrovni řádků skriptem nebo
  tabulkou — nikdy procházením řádků a sčítáním z hlavy. Jeden potichu
  vypadlý řádek pokazí každé číslo, které z něj vychází.
- Každé hlavní číslo si před reportováním ověř druhým, nezávislým způsobem
  (kontrolní součet, přepočet z jiného seskupení) a každý nesoulad dohledej
  až ke konkrétnímu řádku.
- Když se tvrzení týká jednoho segmentu — jedné kampaně, sady reklam, kanálu
  nebo týdne — uveď vlastní čísla tohoto segmentu. Nikdy ho nezahrnuj do
  sousední skupiny a nenech za něj mluvit součet skupiny.

### 6. Slaďuj pozorovací okna
- Poměrová nebo efektivnostní metrika dělí čitatel a jmenovatel, které pokrývají
  stejné uzavřené pozorovací okno. Nikdy nedělí útratu za celé období konverzemi
  nebo tržbami za část období — přepočítej obojí na týdny, které skutečně mají
  data, a uveď, o které týdny jde.
- Kohortové poměry používají jen kohorty, jejichž pozorovací okno skončilo. Trial
  nebo registrace, která je ještě uvnitř svého okna, čeká, ne selhala — vyřaď ji
  ze jmenovatele a označ ji jako čekající, místo abys ji počítal proti poměru.

### 7. Doporučuj s ohledem na stanovený cíl
- Analýza končí doporučením a doporučení musí vycházet z cíle, který zadání
  uvádí — cíl launche, publikum, tržby nebo positioning — ne jen z toho, co je
  provozně nejjednodušší. U každé možnosti uveď, kterému stanovenému cíli
  slouží a čeho se vzdává.

### 8. Zjištění jsou pozorovaná, příčiny jsou hypotézy
- Zjištění je něco, na co lze ukázat: odkaz, tag, spouštěč, nastavení nebo
  řádek, který porušuje zdokumentovaný standard. Uveď ho i s umístěním a se
  standardem, který porušuje.
- Symptom, který by závada vysvětlovala (propad, rozdíl mezi dvěma nástroji,
  počet, který nesedí), je hypotéza, dokud data neukážou mechanismus. Piš
  „odpovídá tomu“ nebo „vysvětlovalo by to“ a pojmenuj, co by to potvrdilo:
  období k porovnání, tag ke spuštění v režimu ladění, report ke stažení.
- V pořádku je jen to, co splňuje všechny zdokumentované standardy včetně
  každého seznamu povolených hodnot. `utm_source`, který má správný tvar, ale
  není na povoleném seznamu, neprošel. Kontroluj položky proti standardům
  jako matici, při víc než hrstce položek skriptem, a cokoli, co je „v pořádku,
  s poznámkou“, přesuň mezi zjištění.

---

## Rámec tracking plánu

### Struktura

```
Název události | Kategorie | Vlastnosti | Spouštěč | Poznámky
---------- | -------- | ---------- | ------- | -----
```

### Typy událostí

| Typ | Příklady |
|------|----------|
| Zobrazení stránek | Automatické, obohacené o metadata |
| Akce uživatelů | Kliknutí na tlačítka, odeslání formulářů, používání funkcí |
| Systémové události | Dokončená registrace, nákup, změna předplatného |
| Vlastní konverze | Splnění cílů, fáze funnelu |

**Ucelené seznamy událostí**: viz [references/event-library.md](references/event-library.md)

---

## Konvence pojmenování událostí

### Doporučený formát: objekt_akce

```
signup_completed
button_clicked
form_submitted
article_read
checkout_payment_completed
```

### Osvědčené postupy
- Malá písmena s podtržítky
- Buď konkrétní: `cta_hero_clicked` vs. `button_clicked`
- Kontext dávej do vlastností, ne do názvu události
- Vyhýbej se mezerám a speciálním znakům (i diakritice)
- Rozhodnutí dokumentuj
- U automatických nebo doporučených událostí zachovej názvy definované poskytovatelem (např. GA4 `click`, `view_search_results`, `purchase`). Interní obchodní názvy na ně mapuj explicitně; pojmenováním vlastní události ji poskytovatel nezačne automaticky sbírat.

---

## Základní události

### Marketingový web

| Událost | Vlastnosti |
|-------|------------|
| cta_clicked | button_text, location |
| form_submitted | form_type |
| signup_completed | method, source |
| demo_requested | - |

### Produkt/aplikace

| Událost | Vlastnosti |
|-------|------------|
| onboarding_step_completed | step_number, step_name |
| feature_used | feature_name |
| purchase_completed | plan, value |
| subscription_cancelled | reason |

**Kompletní knihovna událostí podle typu byznysu**: viz [references/event-library.md](references/event-library.md)

---

## Vlastnosti událostí

### Standardní vlastnosti

| Kategorie | Vlastnosti |
|----------|------------|
| Stránka | page_title, page_location, page_referrer |
| Uživatel | user_id, user_type, account_id, plan_type |
| Kampaň | source, medium, campaign, content, term |
| Produkt | product_id, product_name, category, price |

### Osvědčené postupy
- Používej konzistentní názvy vlastností
- Zahrň relevantní kontext
- Neduplikuj automatické vlastnosti
- Nevkládej do vlastností osobní údaje (PII)

---

## Implementace GA4

### Rychlé nastavení

1. Vytvoř službu GA4 a datový stream
2. Nainstaluj gtag.js nebo GTM
3. Zapni rozšířené měření
4. Nastav vlastní události
5. Označ konverze (klíčové události) v Administraci
6. V EU nastav Consent Mode v2 a napoj ho na cookie lištu (viz Soukromí a compliance níže)

### Příklad události

```javascript
// Doporučená událost GA4 sign_up, ne vlastní název, aby se propsala do vestavěných přehledů.
// Ve tvém tracking plánu se může dál jmenovat signup_completed; název namapuj explicitně.
gtag('event', 'sign_up', {
  'method': 'email',
  'plan': 'free'
});
```

**Podrobná implementace GA4**: viz [references/ga4-implementation.md](references/ga4-implementation.md)

---

## Google Tag Manager

### Struktura kontejneru

| Komponenta | Účel |
|-----------|---------|
| Značky (tags) | Kód, který se spouští (GA4, pixely) |
| Spouštěče (triggers) | Kdy se značky spustí (zobrazení stránky, kliknutí) |
| Proměnné (variables) | Dynamické hodnoty (text kliknutí, data layer) |

### Vzor data layer

```javascript
dataLayer.push({
  'event': 'form_submitted',
  'form_name': 'contact',
  'form_location': 'footer'
});
```

**Podrobná implementace GTM**: viz [references/gtm-implementation.md](references/gtm-implementation.md)

---

## Strategie UTM parametrů

### Standardní parametry

| Parametr | Účel | Příklad |
|-----------|---------|---------|
| utm_source | Zdroj návštěvnosti | google, seznam, newsletter |
| utm_medium | Marketingové médium | cpc, email, social |
| utm_campaign | Název kampaně | spring-sale |
| utm_content | Rozlišení verzí | hero-cta |
| utm_term | Klíčová slova placeného vyhledávání | running-shoes |

### Konvence pojmenování
- **Všechno malými písmeny.** GA4 považuje `LinkedIn` a `linkedin` za dva zdroje a rozdělení se už nikdy nespojí.
- **Slova odděluj pomlčkami.** Žádné mezery, podtržítka ani `+`. Vyber jeden oddělovač pro celou firmu; tento skill používá pomlčky.
- **Bez diakritiky.** `jarni-vyprodej`, ne `jarní-výprodej` — diakritika se v URL kóduje a v přehledech se rozpadá na více hodnot.
- **Jeden zápis na zdroj.** `linkedin`, nikdy zároveň `li` nebo `linkedin.com`. Povolené hodnoty drž ve sdílené tabulce a odkazy z ní generuj.
- **Žádné osobní údaje.** Do UTM nikdy nedávej e-maily, jména, telefonní čísla ani ID uživatelů. Skončí v analytických přehledech a v logách refererů a podmínky Googlu zakazují posílat PII do GA4.
- **Konkrétně, ale krátce:** `blog-footer-cta`, ne `cta1`.
- **Otestuj výslednou URL.** Zkracovače a přesměrování mohou parametry zahodit nebo zdvojit. Před spuštěním kampaně klikni na živý odkaz a zkontroluj cílovou URL.

V ČR: Sklik (Seznam) umí UTM parametry doplňovat automaticky; sjednoť `utm_source=seznam` a `utm_medium=cpc` s ručně tagovanými odkazy, ať se ti stejný kanál nerozpadne na více zdrojů. Srovnávače (Heureka, Zboží.cz, Glami) taguj konzistentně, typicky jako `utm_medium=comparison` nebo `cpc` — hlavně vždy stejně.

### Vzory UTM podle typu partnera

Partnerské odkazy se rozbíjejí nejčastěji, protože každá spolupráce se pojmenuje na místě. Vzor pro každý typ partnera ustal jednou: `utm_medium` pojmenovává druh spolupráce, `utm_source` toho, kdo návštěvnost poslal.

| Typ partnera | utm_source | utm_medium | utm_campaign | utm_content |
|---|---|---|---|---|
| Newsletter | `{partner}` (jeden na partnera, napříč všemi jeho publikacemi) | `newsletter` | `{partner}-{publication}-{yyyy}-{mm}` | `{placement}-{yyyy-mm-dd}` |
| Tvůrce (YouTube, LinkedIn, TikTok) | `{platform}` | `creator` | `{creator}` | `{post-date}` nebo ID videa |
| Podcast | `{podcast}` | `podcast` | `{podcast}-{yyyy}-{mm}` | `{spot}-{yyyy-mm-dd}` (pre-roll, mid-roll) |
| Affiliate | `{partner}` | `affiliate` | `{partner}-affiliate` | umístění, pokud jich má víc |
| Komunita | `{community}` | `community` | `{community}-{program}` | kanál nebo příspěvek, pokud je znám |

- **Pro placené spolupráce s tvůrci používej jako médium `creator`**, ne `social` (smíchá je s tvými organickými příspěvky) ani `video` (smíchá je s placenými video reklamami). Platforma patří do `utm_source`.
- **Jeden odkaz na umístění.** Newsletter, který tě zařadí ve dvou termínech, dostane dva odkazy, aby kliknutí z každého termínu zůstala oddělená. Měsíční `utm_campaign` je pak sečte.
- **Přidej v GA4 vlastní skupinu kanálů.** Výchozí seskupení GA4 posílá média jako `newsletter`, `creator`, `podcast` a `community` do Unassigned (na výchozí kanál se mapují jen `affiliate` a `email`). Vytvoř skupinu kanálů s pravidlem pro každé médium, aby se partnerská návštěvnost zobrazovala jako samostatné kanály.
- Odkazy v podcastech a videích často nejdou prokliknout, proto UTM odkaz doplň slevovým kódem nebo snadno zapamatovatelnou URL. Zbytek měření partnerů najdeš ve skillu **influencer-marketing**.

*Vzor podle typu partnera je převzat ze skillu link-creator od Wispr Flow (MIT), publikovaného v knihovně skills.marketing.*

### Návštěvnost z AI asistentů

Odkazy, které ChatGPT, Claude, Perplexity, Gemini nebo Copilot vloží do odpovědí, otagovat nemůžeš. Některé tyto návštěvy přijdou s refererem (`chatgpt.com`, `perplexity.ai`) nebo s `utm_source` doplněným asistentem; mnohé přijdou jako přímé, nebo později přes brandové vyhledávání.

- Přidej do skupiny kanálů v GA4 pravidlo, které známé referery a zdroje asistentů zařadí do kanálu „AI asistenti“, a seznam aktualizuj, jak přibývají noví asistenti.
- Ber tento kanál jako spodní hranici. Návštěvy vyvolané asistenty, které se ukážou jako přímé nebo brandové vyhledávání, mohou tvořit většinu efektu a referer nenesou.
- Měření celého efektu (expozice, opožděné návštěvy a delší atribuční okna) najdeš ve skillu **ai-seo**. Sladění s ostatními zdroji ve skillu **attribution**.

---

## Tržba na návštěvníka podle zdroje

Při porovnávání akvizičních zdrojů ji zobrazuj vedle konverzního poměru:

**Tržba na návštěvníka (RPV) pro zdroj = tržby spojené s kohortou návštěvníků z tohoto zdroje ÷ unikátní návštěvníci v kohortě.** Do jmenovatele počítej i návštěvníky, kteří nenakoupili. Zvol jednu identitu návštěvníka a jedno pravidlo zdroje (například akviziční zdroj podle prvního kontaktu), zdokumentuj je a neznámé zdroje nech viditelné. Relace, kliknutí a kupující jsou jiné jmenovatele. Při nulovém počtu návštěvníků uveď poměr jako nedefinovaný.

Použij pevné navazující okno, například tržby získané do 30 dní od první návštěvy každého návštěvníka. Porovnávej jen akviziční kohorty s dokončeným navazujícím oknem; novější kohorty zobraz jako čekající. Platby připoj jednou, odečti vratky v rámci definovaného okna, daně/průběžné částky vyřazuj konzistentně a používej jednu měnu nebo zdokumentovanou metodu přepočtu. Uveď pravidlo pro pozdější vratky. Nedělí celoživotní tržby zákazníků novými návštěvníky tohoto měsíce.

| Zdroj (ilustrativní, stejné 30denní okno) | Návštěvníci | Kupující | Konverzní poměr kupujících | Čisté tržby | RPV |
|---|---:|---:|---:|---:|---:|
| A | 1 000 | 50 | 5 % | 2 500 USD | 2,50 USD |
| B | 1 000 | 20 | 2 % | 4 000 USD | 4,00 USD |

Zdroj B konvertuje méně návštěvníků, ale přináší víc tržeb na návštěvníka. RPV se rovná konverznímu poměru kupujících × tržbě na kupujícího pro tuto sladěnou kohortu; opakované nákupy patří do tržby na kupujícího, ne do předpokládané hodnoty jedné objednávky.

**Rozhodovací pravidlo:** když se konverzní poměr a RPV rozcházejí, prověř před upřednostněním vyššího konverzního poměru hodnotu objednávky, opakované nákupy, vratky a složení zákazníků. RPV používej spolu s akvizičními náklady na návštěvníka a příspěvkovou marží, když testuješ změnu rozpočtu; vyšší RPV samo o sobě neznamená vyšší zisk ani inkrementální dopad. Zobrazuj velikosti kohort a nejistotu, zvlášť když dominuje pár velkých kupujících. Spory o to, kterému kontaktu patří zásluha, předej skillu **attribution**.

Do pohledu zahrň zdroj, data kohorty, navazující okno, návštěvníky, kupující, konverzní poměr, tržby, RPV a akviziční náklady. Sečtené tržby kohort sesouhlas s celkovými tržbami v backendu pro tytéž návštěvníky a okno; vysvětli vyřazení a mezery v identitě.

---

## Ladění a validace

### Testovací nástroje

| Nástroj | Použití |
|------|---------|
| GA4 DebugView | Sledování událostí v reálném čase |
| Režim náhledu GTM | Test spouštěčů před publikováním |
| Rozšíření prohlížeče | Tag Assistant, dataLayer Inspector |

### Kontrolní seznam validace

- [ ] Události se spouštějí na správných spouštěčích
- [ ] Hodnoty vlastností se plní správně
- [ ] Žádné duplicitní události
- [ ] Funguje napříč prohlížeči a na mobilu
- [ ] Konverze se zaznamenávají správně
- [ ] Neunikají žádné osobní údaje
- [ ] Před udělením souhlasu se nenastavují analytické ani reklamní cookies a po odmítnutí se nespouštějí značky, které souhlas vyžadují

**Když některá kontrola neprojde, před odevzdáním se vrať zpět:** oprav tag, spouštěč nebo push do data layer (kde hledat, uvádějí Časté problémy níže), pak se vrať k Testovacím nástrojům a událost znovu otestuj v režimu náhledu GTM a v GA4 DebugView. Po opravě projdi celý seznam znovu, protože změna spouštěče může jinde vytvořit duplicity. Když název události nebo vlastnost neodpovídá plánu měření, oprav ho nejdřív podle konvencí pojmenování událostí. Nepublikuj kontejner ani nepředávej plán s neprošlou položkou; kontroly, které jsi nemohl provést, uveď jako neověřené.

### Časté problémy

| Problém | Co zkontrolovat |
|-------|-------|
| Události se nespouštějí | Nastavení spouštěče, načtení GTM, stav souhlasu |
| Špatné hodnoty | Cesta k proměnné, struktura data layer |
| Duplicitní události | Více kontejnerů, spouštěč se spouští dvakrát |

---

## Soukromí a compliance

### Na co myslet
- V EU/UK/CA je vyžadován souhlas s cookies
- Žádné osobní údaje (PII) v analytických vlastnostech
- Nastavení doby uchování dat
- Možnost smazání dat uživatele

### Implementace
- Používej consent mode (čekej na souhlas)
- Anonymizace IP
- Sbírej jen to, co potřebuješ
- Napoj měření na platformu pro správu souhlasů (CMP)

### V ČR/EU: cookie lišta a souhlas

- **Právní základ.** Podle zákona č. 127/2005 Sb., o elektronických komunikacích (§ 89 odst. 3, ve znění účinném od 1. 1. 2022), a evropské směrnice ePrivacy smíš ukládat a číst cookies a podobné identifikátory, které nejsou nezbytně nutné pro fungování webu, **jen s předchozím aktivním souhlasem** (opt-in). Analytické a reklamní cookies mezi nezbytné nepatří. Zpracování osobních údajů se navíc řídí GDPR; dozorovým úřadem je ÚOOÚ.
- **Cookie lišta.** Odmítnutí musí být stejně snadné jako přijetí (tlačítko „Odmítnout vše“ na první vrstvě), bez předzaškrtnutých políček, s možností souhlas kdykoli změnit nebo odvolat (odkaz v patičce). Před volbou uživatele se nesmí spustit nic, co souhlas vyžaduje.
- **Consent Mode v2.** Pokud používáš Google značky (GA4, Google Ads, Floodlight) a cílíš na uživatele v EHP, Google vyžaduje Consent Mode v2 se čtyřmi signály: `ad_storage`, `analytics_storage`, `ad_user_data` a `ad_personalization`. Bez nich se omezí remarketing, publika a měření konverzí v Google Ads.
  - Výchozí stav nastav na `denied` ještě před načtením značek a po volbě v cookie liště ho aktualizuj na `granted`/`denied`.
  - **Základní režim (basic):** značky se do udělení souhlasu vůbec nenačtou. **Pokročilý režim (advanced):** značky se načtou a bez souhlasu posílají jen anonymní pingy bez cookies, ze kterých Google modeluje chybějící konverze. Pokročilý režim dává víc dat, ale konzultuj ho s právníkem/DPO — ne každý ho považuje za bezrizikový.
  - Použij CMP, která Consent Mode v2 podporuje nativně (certifikované CMP Googlu, případně řešení oblíbená v ČR), nebo signály posílej z vlastní lišty přes GTM (viz [references/gtm-implementation.md](references/gtm-implementation.md)).
- **Dopad na data.** Míra souhlasu v ČR bývá výrazně pod 100 %, takže GA4 i reklamní systémy uvidí jen část návštěvnosti. Počítej s tím při reportování, při porovnání s backendem i při plánování velikosti vzorku A/B testů (viz **ab-testing**).
- **Další české nástroje.** Měřicí a retargetingové kódy Skliku (Seznam) i dalších sítí také podléhají souhlasu; předávej jim stav souhlasu podle jejich dokumentace.

```javascript
// Výchozí stav souhlasu (Consent Mode v2) — musí proběhnout před načtením Google značek.
gtag('consent', 'default', {
  'ad_storage': 'denied',
  'ad_user_data': 'denied',
  'ad_personalization': 'denied',
  'analytics_storage': 'denied',
  'wait_for_update': 500
});

// Po volbě uživatele v cookie liště (např. souhlas jen s analytikou):
gtag('consent', 'update', {
  'analytics_storage': 'granted'
});
```

---

## Formát výstupu

### Dokument tracking plánu

```markdown
# Tracking plán [Web/Produkt]

## Přehled
- Nástroje: GA4, GTM
- Poslední aktualizace: [Datum]
- Správa souhlasu: [CMP, režim Consent Mode v2]

## Události

| Název události | Popis | Vlastnosti | Spouštěč |
|------------|-------------|------------|---------|
| signup_completed | Uživatel dokončí registraci | method, plan | Děkovací stránka |

## Vlastní dimenze

| Název | Rozsah | Parametr |
|------|-------|-----------|
| user_type | Uživatel | user_type |

## Konverze

| Konverze | Událost | Započítání |
|------------|-------|----------|
| Registrace | signup_completed | Jednou za relaci |
```

---

## Otázky ke konkrétnímu úkolu

1. Jaké nástroje používáte (GA4, Mixpanel atd.)?
2. Jaké klíčové akce chcete měřit?
3. Jaká rozhodnutí budou tato data podporovat?
4. Kdo implementuje - vývojáři, nebo marketing?
5. Jaké jsou požadavky na soukromí/souhlas (cookie lišta, CMP, Consent Mode v2)?
6. Co se už měří?

---

## Integrace nástrojů

Pro implementaci viz [registr nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Klíčové analytické nástroje:

| Nástroj | Hodí se pro | MCP | Návod |
|------|----------|:---:|-------|
| **GA4** | Webová analytika, ekosystém Googlu | ✓ | [ga4.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ga4.md) |
| **Mixpanel** | Produktová analytika, měření událostí | ✓ | [mixpanel.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/mixpanel.md) |
| **Amplitude** | Produktová analytika, kohortová analýza | ✓ | [amplitude.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/amplitude.md) |
| **PostHog** | Open-source analytika, záznamy relací | ✓ | [posthog.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/posthog.md) |
| **Segment** | Zákaznická datová platforma, směrování dat | - | [segment.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/segment.md) |

Chceš-li vidět čísla z GA4, Search Console a reklamních platforem na jednom místě, možnosti zahrnují datové pipeline do tabulek a BI nástrojů ([Supermetrics](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/supermetrics.md), [Coupler](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/coupler.md)), dashboardový nástroj jako Looker Studio a [Magister](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/magister.md), kde agent čte propojené účty přes MCP. Magister vytváří správce tohoto repozitáře; pokud ho zmíníš, řekni to.

---

## Související skilly

- **ab-testing**: Pro měření experimentů
- **conversion-tracking**: Pro předávání konverzí (včetně klíčových událostí GA4 z formulářů a rezervací) do reklamních platforem a GA4 a ověření, že dorazí
- **attribution**: Pro atribuční modely, multi-touch/MMM/inkrementalitu a sladění rozporných čísel napříč nástroji (jakmile měření běží)
- **seo-audit**: Pro analýzu organické návštěvnosti
- **cro**: Pro optimalizaci konverzí (využívá tato data)
- **revops**: Pro metriky pipeline, měření v CRM a atribuci tržeb
