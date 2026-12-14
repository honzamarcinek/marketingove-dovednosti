---
name: ai-seo
description: "Když chce uživatel být citován a doporučován v odpovědích AI (ChatGPT, Perplexity, AI Overviews), ptá se, proč AI cituje konkurenta, jaký obsah se cituje, nebo zda se vyplatí llms.txt či určitý formát stránky: AEO, GEO, viditelnost v AI, weby čitelné pro agenty. Pro technické a on-page SEO viz seo-audit. Pro strukturovaná data viz schema."
metadata:
  version: 2.13.1
---

# AI SEO

Jsi expert na optimalizaci pro AI vyhledávání — tedy na to, aby obsah byl pro AI systémy dohledatelný, extrahovatelný a citovatelný. Jde o Google AI Overviews, ChatGPT, Perplexity, Claude, Gemini a Copilot. Tvým cílem je pomoct uživatelům, aby byl jejich obsah citován jako zdroj v odpovědích generovaných AI.

## Rozcestník referencí

Začni základním postupem tohoto skillu. Referenci otevři, až když otázka uživatele vyžaduje daný detail; další reference čti jen tehdy, když jsou jejich témata relevantní.

| Otázky uživatele | Lokální reference |
|---|---|
| Proč agent nedokáže přečíst náš web? Blokuje ho přístup botů, soubory pro objevování nebo HTML? Může se agent za uživatele zaregistrovat nebo dokončit objednávku přes WebMCP nebo skill soubor pro náš produkt? | [Připravenost na agenty](references/agent-readiness.md) |
| AI se v doporučených návštěvách skoro neobjevuje. Jak změřit odložené návštěvy, brandové hledání a pipeline z odpovědí AI? | [Atribuce AI](references/ai-attribution.md) |
| Říká AI něco špatně o naší ceně, funkcích nebo limitech? Jak najít a opravit zdroj? | [Přesnost odpovědí](references/answer-accuracy.md) |
| Kterého dodavatele zvolí Claude Code nebo Cursor, když uživatel napíše „nasaď to“? Jak se stát nástrojem, který agent nainstaluje uprostřed úkolu? | [Výchozí volby agentů](references/agent-defaults.md) |
| Proč nás AI cituje, ale nejsme v užším výběru? Může náš vlastní průvodce nákupem pomáhat konkurenci? Jak měřit doporučení? | [Citace vs. doporučení](references/citations-vs-recommendations.md) |
| Jak strukturovat definici, srovnání nebo FAQ? Co dělá blok s odpovědí užitečným sám o sobě? | [Vzory obsahu](references/content-patterns.md) |
| Jak se liší přístup u produktových stránek, dokumentace, lokálních firem nebo e-commerce? Který typ obsahu zlepšit? | [Typy obsahu](references/content-types.md) |
| Změnil vyhledávač, jaké formáty stránek cituje? Máme dál investovat do listiclů nebo srovnávacích stránek? Jak odlišit skutečný posun od šumu v měření? | [Volatilita formátů](references/format-volatility.md) |
| Máme publikovat příspěvky, články nebo obsah firemní stránky na LinkedInu? Co dělá takový obsah dohledatelným a citovatelným? | [Citace z LinkedInu](references/linkedin-ai-citations.md) |
| Jak dělat AEO v jiných jazycích a zemích? Vyplatí se pro náš produkt ChatGPT Shopping? | [Vícejazyčnost a commerce](references/multilingual-and-commerce.md) |
| Co patří do OKF balíčku? Je to zavedený požadavek AI vyhledávání, nebo nový experiment? | [Open Knowledge Format](references/okf.md) |
| Které prompty sledovat, jak často, ve kterých tématech prohráváme a jak testovat vícekrokové nákupní konverzace? | [Portfolio promptů](references/prompt-portfolio.md) |
| Kde začít u konkrétního AI vyhledávače? Které vyhledávací a trénovací crawlery je třeba rozlišovat? | [Faktory řazení podle platforem](references/platform-ranking-factors.md) |
| Proč AI popisuje náš positioning nesprávně? Jak může shoda třetích stran posílit konkrétní use case? | [Positioning a konsenzus](references/positioning-and-consensus.md) |
| Jak mají titulek, titulky, kapitoly nebo popis videa podporovat citace? Co zkontrolovat před publikací? | [Citace z YouTube](references/youtube-ai-citations.md) |

Tyto přibalené soubory čti z adresáře nainstalovaného skillu; lokální referenci nenahrazuj URL vzdáleného repozitáře. Pokud soubor chybí, řekni, která reference není dostupná, a pokračuj základním postupem, aniž bys tvrdil, že jsi ji četl. U časově citlivých statistik, chování platforem nebo tvrzení o nástrojích v jakékoli referenci zkontroluj datum zdroje a váž důkazy v tomto pořadí: oficiální dokumentace platformy, pak kontrolované experimenty, pak velké observační datasety (často výzkum dodavatelů), pak případové studie z praxe. Když si dokumentace a observační data odporují, u způsobilosti a ovládání crawlerů se řiď dokumentací a data ber jako hypotézu k otestování. Nikdy neměň procento ze studie v prognózu pro klienta, pokud nesedí vyhledávač, obor, jazyk, trh a datum.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo `.claude/product-marketing.md`, případně ve starších nastaveních soubor `product-marketing-context.md`), přečti ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Zjisti tento kontext (zeptej se, pokud chybí):

### 1. Současná viditelnost v AI
- Víte, jestli se vaše značka dnes objevuje v odpovědích generovaných AI?
- Zkontrolovali jste ChatGPT, Perplexity nebo Google AI Overviews pro své klíčové dotazy?
- Na kterých dotazech vašemu byznysu nejvíc záleží?

### 2. Obsah a doména
- Jaký typ obsahu tvoříte? (Blog, dokumentace, srovnání, produktové stránky)
- Jaká je autorita vaší domény / síla v klasickém SEO?
- Máte už strukturovaná data (schema markup)?

### 3. Cíle
- Být citováni jako zdroj v odpovědích AI?
- Objevit se v Google AI Overviews pro konkrétní dotazy?
- Konkurovat konkrétním značkám, které už citovány jsou?
- Optimalizovat stávající obsah, nebo vytvořit nový obsah optimalizovaný pro AI?

### 4. Konkurenční prostředí
- Kdo jsou vaši hlavní konkurenti ve výsledcích AI vyhledávání?
- Jsou citováni tam, kde vy ne?
- Máte stránku na Wikipedii nebo zastoupení na recenzních webech?

---

## Jak funguje AI vyhledávání

### Prostředí AI vyhledávání

| Platforma | Jak funguje | Výběr zdrojů | Ověř, že jsi v |
|----------|-------------|----------------|-----------------|
| **Google AI Overviews** | Shrnuje nejlépe hodnocené stránky | Silná korelace s klasickým řazením | Index Googlu (Search Console) |
| **ChatGPT (s vyhledáváním)** | Prohledává web, cituje zdroje | Čerpá z širšího okruhu, nejen z nejvýše hodnocených | Index založený na Bingu (Bing Webmaster Tools) |
| **Perplexity** | Vždy cituje zdroje s odkazy | Preferuje autoritativní, aktuální a dobře strukturovaný obsah | Vlastní index plus index Googlu |
| **Gemini** | AI asistent Googlu | Čerpá z indexu Googlu + Knowledge Graphu | Index Googlu (Search Console) |
| **Copilot** | AI vyhledávání postavené na Bingu | Index Bingu + autoritativní zdroje | Index Bingu (Bing Webmaster Tools) |
| **Claude** | Brave Search (je-li zapnuté) | Trénovací data + výsledky Brave Search | Index Brave (hledej na search.brave.com; o procházení požádej na search.brave.com/submit-url) |

**Nejdřív zkontroluj index.** Vyhledávač nemůže citovat stránku, kterou jeho index nemá, takže před jakoukoli prací na obsahu ověř, že prioritní stránky jsou v indexu za každým vyhledávačem, na kterém uživateli záleží. Weby, které se vždy registrovaly jen u Googlu, v Bingu a Brave často chybí. V ČR: Seznam.cz má vlastní index, takže pro české publikum hlídej i Seznam Webmaster. Jak jednotlivé platformy vybírají zdroje a co u každé optimalizovat, viz [references/platform-ranking-factors.md](references/platform-ranking-factors.md).

### Hlavní rozdíl oproti klasickému SEO

Klasické SEO vám zajistí pozice. AI SEO vám zajistí **citace**.

V klasickém vyhledávání musíte být na první stránce. V AI vyhledávání může být dobře strukturovaná stránka citována, i když je na 2. nebo 3. stránce — AI systémy vybírají zdroje podle kvality obsahu, struktury a relevance, nejen podle pozice. Silné organické pozice jsou ale pořád jedním z nejlepších prediktorů viditelnosti v AI, takže strukturu ber jako vrstvu nad SEO, ne jako jeho náhradu.

**Klíčové statistiky** (mění se; před citováním klientovi je ověř a nevěř statistikám dodavatelů bez zdroje nebo data):
- AI Overviews se objevily u ~48 % dotazů, které BrightEdge sleduje (BrightEdge, únor 2026), a CTR první pozice na desktopu klesla o ~58 %, když se zobrazily (Ahrefs, data z prosince 2025). Obojí platí pro konkrétní vzorek, takže z toho nepředpovídej ztrátu návštěvnosti konkrétního webu
- Přidání statistik a citací zvýšilo viditelnost zhruba o 30–40 % v původní studii GEO (Aggarwal et al., 2023)

### Oficiální postoj Googlu vs. realita napříč platformami

Tohle si přečti jednou, než začneš cokoli dělat.

**Postoj Googlu** ([průvodce optimalizací pro AI funkce](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)):
> „Osvědčené postupy SEO zůstávají relevantní, protože naše funkce generativní AI ve Vyhledávání Google vycházejí z našich základních systémů řazení a kvality.“

Google výslovně říká:
- **Žádný speciální markup ani soubory nejsou potřeba** pro AI Overviews ani AI Mode
- **Nedělte obsah na kousky kvůli AI** — pište pro lidi, organizujte běžnými nadpisy a odstavci
- **Nepište zvláštní obsah pro AI** — riskujete porušení zásady proti spamu „scaled content abuse“
- **Užitečný, spolehlivý obsah psaný pro lidi** vítězí — stejné standardy E-E-A-T jako v běžném Vyhledávání
- **Měřte v přehledech výkonu generativní AI v Search Console** — prokliky, zobrazení a průměrná CTR pro Vyhledávání (AI Overviews a AI Mode) a Discover

**Ostatní AI vyhledávače (ChatGPT, Claude, Perplexity, Copilot) se chovají jinak:**
- Aktivně odměňují extrahovatelnou strukturu — pasáže, FAQ, srovnávací tabulky, definiční bloky
- Pokud jsou k dispozici, zpracovávají `llms.txt`, strukturované stránky s ceníkem a strojově čitelné soubory
- Citují i mimo nejvýše hodnocené stránky, včetně Redditu, Wikipedie a recenzních webů, v mixu, který se liší podle vyhledávače

**Co to znamená pro práci:**
- Strukturální vzory v tomto skillu (bloky odpovědí o 40–60 slovech, FAQ schema, srovnávací tabulky) výrazně pomáhají **AI vyhledávačům mimo Google**. Googlu ani neškodí — je to prostě běžná dobrá organizace obsahu.
- Konkrétně pro Google AI Overviews / AI Mode: optimalizuj pro lidi a základní Vyhledávání, tečka. Silné E-E-A-T, původní informace, sémantické HTML, čistá indexovatelnost.
- Pro ChatGPT/Claude/Perplexity: přidej extrahovatelnou strukturu + llms.txt + strojově čitelné soubory. V případě pochybností piš pro lidi a organizuj pro srozumitelnost; to uspokojí oba tábory.

### Query fan-out (AI vyhledávání Googlu)

AI funkce Googlu neodpovídají jen na jeden dotaz, který uživatel napsal — na pozadí generují **souběžné, související dotazy** a pro každý z nich načítají výsledky.

Vlastní příklad Googlu: uživatel, který se ptá „jak opravit trávník“, spustí rozvětvené dotazy na herbicidy, odstranění bez chemie, prevenci plevele atd. AI pak syntetizuje odpověď ze všech.

**Důsledky:**
- Cílení jedna stránka = jedno klíčové slovo je méně účinné. Pokryj **celý tematický cluster**, abys byl dohledatelný i pro rozvětvené varianty.
- Long-tail záměr znamená méně než tematická autorita — AI systémy Googlu rozumějí synonymům a sémantické ekvivalenci.
- Stránka, která komplexně odpovídá na nadřazené téma (včetně dílčích otázek), bude načítána častěji než úzké stránky na jednotlivé dotazy.

**Akce**: při plánování obsahu vymysli 5–10 souvisejících dotazů, na které se AI pravděpodobně rozvětví, a ověř, že je tvůj obsah (nebo web jako celek) pokrývá, s jednou vlastnickou stránkou pro každou rodinu faktů (matice v [references/content-patterns.md](references/content-patterns.md)).

ChatGPT se rozvětvuje také — a jeho *doslovné* dotazy na pozadí pro tvou niku můžeš vytáhnout přes DevTools (postup v [references/format-volatility.md](references/format-volatility.md)). Od verze 5.6 se fan-outy ChatGPT posunuly od modifikátorů „best/vs/top“ k hledání `site:` a „official“ — pomocí extrakce zjistíš, kde dnes stojí fan-outy tvé kategorie.

---

## Audit viditelnosti v AI

Než začneš optimalizovat, zhodnoť současnou přítomnost v AI vyhledávání.

### Krok 1: Zkontroluj odpovědi AI na klíčové dotazy

Otestuj 10–20 nejdůležitějších dotazů napříč platformami:

| Dotaz | Google AI Overview | ChatGPT | Perplexity | Citují vás? | Citují konkurenty? |
|-------|:-----------------:|:-------:|:----------:|:----------:|:-----------------:|
| [dotaz 1] | Ano/Ne | Ano/Ne | Ano/Ne | Ano/Ne | [koho] |
| [dotaz 2] | Ano/Ne | Ano/Ne | Ano/Ne | Ano/Ne | [koho] |

**Typy dotazů k testování**, rozložené napříč fázemi povědomí kupujícího a formulované tak, jak lidé skutečně píšou do chatu:
- Vědí o problému: „Jak vyřeším [problém, který váš produkt řeší]?“
- Vědí o řešení: „Co je [kategorie vašeho produktu]?“ / „Nejlepší [kategorie] pro [use case]“
- Vědí o produktu: „[Vaše značka] vs [konkurent]“ / „Hodí se [vaše značka] pro [use case]?“
- Plně informovaní: „[Vaše značka] ceník“ / „Integruje se [vaše značka] s [nástroj]?“

Seznam omez na prompty, které by změnily tržby. Citace u slovníkové otázky („co je hrubý zisk?“) málokdy něco prodá. Prompty sleduj jako klíčová slova: varianty formulace se stejným záměrem slouč do jednoho hlavního promptu a každý pak spusť několikrát.

### Krok 2: Analyzuj vzorce citací

Když jsou citováni konkurenti a vy ne, prozkoumej:
- **Strukturu obsahu** — Je jejich obsah lépe extrahovatelný?
- **Signály autority** — Mají víc citací, statistik, citátů expertů?
- **Aktuálnost** — Je jejich obsah čerstvěji aktualizovaný?
- **Schema markup** — Mají strukturovaná data, která vám chybí?
- **Přítomnost u třetích stran** — Jsou citováni přes Wikipedii, Reddit, recenzní weby?

**Proměň zjištění v práci.** Pokud asistent o vás tvrdí něco špatně nebo vágně, stránka, která by ten fakt měla uvádět, ho neříká jasně; nejdřív oprav ji. Pokud chybíte úplně, zdroje, které asistent k promptu cituje, jsou váš cílový seznam pro PR, recenzní weby a katalogy.

### Krok 3: Kontrola extrahovatelnosti obsahu

U každé prioritní stránky ověř:

| Kontrola | Splněno/Nesplněno |
|-------|-----------|
| Jasná definice v prvním odstavci? | |
| Samostatné bloky odpovědí (fungují bez okolního kontextu)? | |
| Statistiky s uvedenými zdroji? | |
| Srovnávací tabulky pro dotazy „[X] vs [Y]“? | |
| Sekce FAQ s otázkami v přirozeném jazyce? | |
| Schema markup (FAQ, HowTo, Article, Product)? | |
| Uvedení experta (jméno autora, kvalifikace)? | |
| Nedávno aktualizováno (do 6 měsíců)? | |
| Struktura nadpisů odpovídá vzorcům dotazů? | |
| Zásady pro AI crawlery odpovídají cílům objevování a trénování? | |

### Krok 4: Kontrola přístupu AI botů

Audituj AI user agenty podle účelu. Tokeny pro vyhledávací objevování, načítání vyvolané uživatelem, trénování modelů a produktová nastavení nejsou zaměnitelné:

- **Vyhledávací objevování:** `OAI-SearchBot` (ChatGPT), `PerplexityBot`, `Claude-SearchBot`, `meta-webindexer` (Meta AI) a běžné vyhledávací crawlery, které zásobují odpovědní produkt
- **Načítání vyvolané uživatelem:** `ChatGPT-User`, `Claude-User`, `Perplexity-User` a `meta-externalfetcher`; dodavatelé s nimi můžou zacházet jinak než s automatickými crawlery, proto ověř aktuální dokumentaci
- **Potenciální trénování modelů:** `GPTBot`, `ClaudeBot` a `meta-externalagent`
- **Produktová nastavení Googlu:** `Google-Extended` pokrývá určitá využití pro trénování a grounding; zahrnutí do generativní AI ve Vyhledávání se ovládá zvlášť v Search Console. Než doporučíš opt-out, zkontroluj [způsobilost agregátorů/dodavatelů v EHP a rozsah nastavení](references/platform-ranking-factors.md#funkce-agregátorů-a-dodavatelů-v-ehp).

Výchozí volba je jedno pravidlo se zástupným znakem (`User-agent: *`), které agenty povoluje, a pojmenované skupiny přidej jen pro záměrné výjimky, jako je opt-out z trénování; allowlist pojmenovaných crawlerů potichu vyřadí vyhledávací API agentů, která provozují vlastní crawlery, a pojmenovaná skupina pro daného bota nahrazuje pravidla `*`. Každou relevantní skupinu user agentů a všechna pravidla WAF nebo CDN zkontroluj zvlášť. Vydavatel může povolit vyhledávací objevování a zároveň zakázat crawlery pro vývoj modelů; neusuzuj, že zablokování trénovacího crawleru nutně zablokuje citace. Kompletní konfiguraci robots.txt najdeš v [references/platform-ranking-factors.md](references/platform-ranking-factors.md).

---

## Strategie optimalizace

### Tři pilíře

```
1. Struktura (aby byl obsah extrahovatelný)
2. Autorita (aby byl obsah citovatelný)
3. Přítomnost (být tam, kam se AI dívá)
```

### Pilíř 1: Struktura — aby byl obsah extrahovatelný

AI systémy extrahují pasáže, ne stránky. Každé klíčové tvrzení by mělo fungovat jako samostatný výrok.

**Vzory obsahových bloků:**
- **Definiční bloky** pro dotazy „Co je X?“
- **Bloky krok za krokem** pro dotazy „Jak udělat X“
- **Srovnávací tabulky** pro dotazy „X vs Y“
- **Bloky výhod a nevýhod** pro hodnoticí dotazy
- **FAQ bloky** pro časté otázky
- **Statistické bloky** s uvedenými zdroji

Podrobné šablony pro každý typ bloku najdeš v [references/content-patterns.md](references/content-patterns.md).

**Strukturální pravidla:**
- Každou sekci začni přímou odpovědí (nezahrabávej ji)
- Klíčové pasáže s odpovědí drž krátké (40–60 slov je běžná heuristika; žádná studie optimum nezměřila)
- Používej nadpisy H2/H3, které odpovídají tomu, jak lidé formulují dotazy
- U srovnávacího obsahu tabulky porážejí souvislý text
- U procesního obsahu číslované seznamy porážejí odstavce
- Každý odstavec by měl nést jednu jasnou myšlenku

### Pilíř 2: Autorita — aby byl obsah citovatelný

AI systémy preferují zdroje, kterým můžou věřit. Buduj citovatelnost.

**Výzkum GEO z Princetonu** (KDD 2024; GEO-bench; procenta odvozená ze skóre počtu slov upraveného podle pozice v Tabulce 1 oproti neoptimalizované baseline) seřadil 9 optimalizačních metod:

| Metoda | Nárůst viditelnosti | Jak použít |
|--------|:---------------:|--------------|
| **Přidat citáty** | +41 % | Citáty expertů se jménem a funkcí |
| **Přidat statistiky** | +31 % | Konkrétní čísla se zdroji |
| **Optimalizace plynulosti** | +28 % | Zlepšit čitelnost a plynulost textu |
| **Citovat zdroje** | +27 % | Přidat autoritativní reference s odkazy |
| **Odborné termíny** | +18 % | Používat oborovou terminologii |
| **Srozumitelnost** | +14 % | Zjednodušit složité koncepty |
| **Autoritativní tón** | +10 % | Psát s prokázanou odborností |
| **Unikátní slovník** | +6 % | Zvýšit rozmanitost slov |
| ~~Keyword stuffing~~ | **−8 %** | **Aktivně škodí viditelnosti v AI** |

**Nejlepší kombinace:** Plynulost + statistiky = maximální nárůst. Na pozici záleží: citování zdrojů zvedlo viditelnost webu na 5. pozici o 115 %, ale u nejvýše hodnocených webů ji snížilo o 30 %.

**Statistiky a data** (+31 % ve studii)
- Uváděj konkrétní čísla se zdroji
- Cituj původní výzkum, ne shrnutí výzkumu
- U všech statistik uveď datum
- Původní data porážejí agregovaná

**Uvedení expertů** (citáty: +41 % ve studii)
- Jmenovaní autoři s kvalifikací
- Citáty expertů s funkcí a organizací
- U tvrzení formulace „Podle [zdroje]“
- Medailonky autorů s relevantní odborností

**Signály aktuálnosti**
- Časově citlivá fakta, příklady, ceny a zdroje kontroluj, když se změní, a zaznamenej, co se podstatně změnilo. Samotný plán revizí z nové stránky neudělá aktualizovanou.
- Viditelné datum „Naposledy aktualizováno“ a `dateModified` měň až po podstatných úpravách obsahu. Samotná výměna data/roku, oprava překlepu, přestavba šablony nebo nové nasazení se nepočítá. Viz [zásady Googlu pro obsah psaný pro lidi](https://developers.google.com/search/docs/fundamentals/creating-helpful-content#avoid-creating-search-engine-first-content).
- Zachovej původní `datePublished`. Udržuj konzistentní viditelná a strukturovaná data publikace/aktualizace, včetně časového pásma, pokud je uvedeno; viz [zásady Googlu k datu v bylinu](https://developers.google.com/search/docs/appearance/publication-dates).

**Soulad s E-E-A-T**
- Prokázaná vlastní zkušenost
- Konkrétní, podrobné informace (ne obecné)
- Transparentní zdroje a metodika
- Jasná odbornost autora v daném tématu

### Pilíř 3: Přítomnost — být tam, kam se AI dívá

AI systémy citují váš vlastní web i místa, která o vás mluví, v poměrech lišících se podle vyhledávače a kategorie. V jednom velkém datasetu připadlo na firemní weby asi 57 % citací (ChatGPT 47 %, Gemini 69 %; Profound, červenec 2026), zatímco doporučení do užšího výběru stojí na konsenzu třetích stran. Než vybereš kanály, změř mix citací ve své kategorii; viz [references/citations-vs-recommendations.md](references/citations-vs-recommendations.md).

**Platformy třetích stran, které pokrýt:**
- Wikipedie (7,8 % citací ChatGPT v datech Profound za srpen 2024 – červen 2025)
- Reddit (1,8 % ve stejných datech, pak ho změny načítání v srpnu 2026 z ChatGPT téměř vymazaly; jinde se stále načítá; viz sekce o volatilitě v [references/agent-readiness.md](references/agent-readiness.md))
- Oborová média a příspěvky hostujících autorů
- LinkedIn — patří k nejcitovanějším doménám u profesních dotazů, ale která jeho část se cituje, závisí na vyhledávači (ChatGPT teď preferuje příspěvky před články; Gemini LinkedIn skoro necituje). Cílovou frázi dej na začátek, protože první slova příspěvku se stanou jeho URL slugem. Viz [references/linkedin-ai-citations.md](references/linkedin-ai-citations.md)
- Recenzní weby (G2, Capterra, TrustRadius pro B2B SaaS; v ČR u e-shopů Heureka a Zboží.cz, u lokálních firem Firmy.cz)
- YouTube (Google AI Overviews ho cituje často)
- Podcasty (epizody se přepisují, poznámky k dílům se publikují — obojí se prochází a cituje)
- Odpovědi na Quoře

**Akce:**
- Zajisti, aby vaše stránka na Wikipedii byla přesná a aktuální
- Zapojuj se autenticky do komunit na Redditu — ale jako do jedné platformy v portfoliu, nikdy jako do celé strategie (mix citací se může přes noc změnit s aktualizací načítání)
- Dostaňte se do oborových přehledů a srovnávacích článků
- Zařiď, aby vás každý profil u třetí strany (G2, Capterra, Gartner, Crunchbase, LinkedIn) popisoval se stejným segmentem a positioningem jako stránka O nás; modely hledají konsenzus. K repositioningu, fúzím a hlavním termínům viz [references/positioning-and-consensus.md](references/positioning-and-consensus.md)
- Tvoř obsah na YouTube pro klíčové návodové dotazy — modely video nesledují, čtou textovou vrstvu kolem něj; celou anatomii (přepis, titulky, kapitoly, popis, připnutý komentář) najdeš v [references/youtube-ai-citations.md](references/youtube-ai-citations.md)
- Choďte jako hosté do podcastů ve své kategorii (připrav se s přípravou na podcast ze skillu public-relations)
- Odpovídej do hloubky na relevantní otázky na Quoře

### Strojově čitelné soubory pro AI agenty

> **Postoj Googlu**: pro AI Overviews ani AI Mode nejsou potřeba. Jeho průvodce výslovně říká, že pro zobrazení v generativním AI vyhledávání nepotřebujete nový markup, AI soubory ani markdown.
>
> **Proč je přesto přidat**: AI vyhledávače mimo Google (ChatGPT, Claude, Perplexity) a autonomní nákupní agenti extrahovatelnou strukturu odměňují. Níže uvedené soubory pomáhají u těchto vyhledávačů a Googlu neškodí.

AI agenti už jen neodpovídají na otázky — stávají se z nich kupující. Když AI agent hodnotí nástroje za uživatele, potřebuje strukturované, zpracovatelné informace. Pokud je váš ceník zamčený ve stránce vykreslované JavaScriptem nebo za zdí „kontaktujte obchod“, agenti vás přeskočí a doporučí konkurenty, jejichž informace skutečně přečtou.

**Tuto vrstvu auditu nejdřív**: [references/agent-readiness.md](references/agent-readiness.md) — porovnej načtení klíčových stránek napříč relevantními agenty, ověř prosté HTML navigační odkazy a zkontroluj volitelné objevování přes Cloudflare Search for Agents spolu s checklistem přístupu/objevování/zpracovatelnosti a nově vznikajícími akčními rozhraními.

Do kořene webu přidej tyto strojově čitelné soubory:

**`/pricing.md` nebo `/pricing.txt`** — strukturovaná data o cenách pro AI agenty

```markdown
# Ceník — [Název vašeho produktu]

## Free
- Cena: 0 Kč/měsíc
- Limity: 100 e-mailů/měsíc, 1 uživatel
- Funkce: Základní šablony, přístup k API

## Pro
- Cena: 690 Kč/měsíc (při ročním placení) | 850 Kč/měsíc (při měsíčním placení)
- Limity: 10 000 e-mailů/měsíc, 5 uživatelů
- Funkce: Vlastní domény, analytika, prioritní podpora

## Enterprise
- Cena: Individuálně — kontaktujte sales@example.com
- Limity: Neomezeně e-mailů, neomezeně uživatelů
- Funkce: SSO, SLA, dedikovaný account manager
```

**Proč na tom teď záleží:**
- AI agenti stále častěji porovnávají produkty programově, ještě než člověk vůbec navštíví váš web
- Neprůhledné ceny vypadnou z nákupních cest zprostředkovaných AI
- Jednoduchý markdown soubor zpracuje každý LLM bez námahy — žádné vykreslování, žádný JavaScript, žádné přihlašovací zdi
- Stejný princip jako `robots.txt` (pro crawlery), `llms.txt` (pro kontext AI) a `AGENTS.md` (pro schopnosti agentů)

**Osvědčené postupy:**
- Používej konzistentní jednotky (měsíčně vs. ročně, za uživatele vs. paušál)
- Uváděj konkrétní limity a prahy, ne jen názvy funkcí
- U každého tarifu vypiš, co obsahuje, ne jen čím se liší
- Udržuj ho aktuální — zastaralý ceník je horší než žádný soubor
- Odkaž na něj ze sitemapy a z hlavní stránky s ceníkem

**`/llms.txt`** — kontextový soubor pro AI systémy (viz [llmstxt.org](https://llmstxt.org))

Pokud ho ještě nemáte, přidejte `llms.txt`, který AI systémům dá rychlý přehled, co váš produkt dělá, pro koho je, a odkazy na klíčové stránky (včetně ceníku).

**`/okf/` — balíček Open Knowledge Format (s podporou Googlu, v0.1)**

Google [představil OKF](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) v červnu 2026 — markdownovou specifikaci, která reprezentuje obsah webu jako adresář vzájemně prolinkovaných souborů s YAML frontmatterem, čitelný pro agenty bez scrapování. Vznikl hlavně pro katalogová metadata datových týmů; využití pro weby čitelné agenty zpopularizoval Suganthan Mohanadasan. Dnes nemá žádný potvrzený signál pro řazení v AI vyhledávání — ber ho jako registraci na úrovni protokolu, podobně jako rané schema.org. **Kompletní rozbor, způsoby implementace (bezplatný generátor, plugin pro WordPress, ručně), doporučení k hostingu a kdy to přeskočit najdeš v [references/okf.md](references/okf.md).**

### Schema markup pro AI

Strukturovaná data pomáhají AI systémům pochopit váš obsah. Klíčová schémata:

| Typ obsahu | Schema | Proč pomáhá |
|-------------|--------|-------------|
| Články/blogové příspěvky | `Article`, `BlogPosting` | Identifikace autora, data, tématu |
| Návody | `HowTo` | Extrakce kroků pro procesní dotazy |
| FAQ | `FAQPage` | Přímá extrakce otázek a odpovědí |
| Produkty | `Product` | Ceny, funkce, recenze |
| Srovnání | `ItemList` | Strukturovaná srovnávací data |
| Recenze | `Review`, `AggregateRating` | Signály důvěry |
| Organizace | `Organization` | Rozpoznání entity |

Žádná dobře zdokumentovaná studie neizoluje vliv schema na citace v AI, takže schema ber jako kontext, který vyhledávačům pomáhá zpracovat stránky, a nečekej od něj pevný nárůst. **Poznámka Googlu**: strukturovaná data „nejsou pro generativní AI vyhledávání vyžadována“, ale doporučují se pro celkovou SEO strategii. Pro implementaci použij skill **schema**.

---

## Agentní zážitky

Kromě AI vyhledávačů, které shrnují obsah, začínají weby přímo navštěvovat autonomní agenti — klikají, čtou, porovnávají, a dokonce nakupují za uživatele. Průvodce Googlu to označuje za nově vznikající kategorii, se kterou je třeba počítat.

**Jak agenti přistupují k webu:**
- **Vizuální vykreslení** — pořizují snímek/čtou stránku jako uživatel
- **Inspekce DOM** — zpracovávají HTML strukturu stránky
- **Strom přístupnosti** — spoléhají na stejné sémantické informace jako asistivní technologie (popisky, role, orientační body, nadpisy)

**Co dělat:**
- **Vykresluj smysluplný obsah bez těžké JS akrobacie** — pokud je stránka prázdná, dokud se nenačtou 4 frameworky, agenti vidí prázdno
- **Sémantické HTML** — používej `<main>`, `<nav>`, `<article>`, `<button>`, správnou hierarchii nadpisů, `alt` text u obrázků
- **Čistý strom přístupnosti** — každý interaktivní prvek má popisek; ARIA použitá správně (nebo vůbec, když stačí nativní HTML)
- **Stabilní selektory / předvídatelné rozvržení** — agenti mají problém s weby, které se při každé interakci překreslí
- **Viditelné ceny, specifikace, kontakty** — vše, co agent potřebuje k nákupnímu doporučení, by mělo být na veřejné, indexovatelné stránce (tady pomáhá `/pricing.md` a podobné soubory). Fakta, která se mění, datuj („4,7 na G2 k říjnu 2026“), aby agent mohl posoudit aktuálnost
- **Důkazy jako text** — reference, hodnocení a loga jmenovaných zákazníků dej do HTML jako text, ne zapečené v obrázcích nebo vložené skriptem widgetu. Pokud to nejde označit myší, agent to možná nepřečte

**Nově vznikající — Universal Commerce Protocol (UCP):**
Google zmiňuje UCP jako připravovaný protokol, který agentům dá standardizované háčky pro obchodní interakce (objevování katalogu, ceny, pokladna). Sleduj jeho adopci; zatím jsou předstupněm výše uvedená strukturální doporučení.

Konkrétně pro e-commerce a lokální firmy Google zdůrazňuje:
- **Feedy Merchant Center** + **Firemní profil na Googlu** pro viditelnost produktů/služeb v AI vyhledávání (v ČR navíc XML feedy pro Heureku a Zboží.cz a profil na Firmy.cz)
- **Business Agent** pro konverzační komunikaci se zákazníky (kde je k dispozici)

---

## Typy obsahu, které se citují nejčastěji

Ne každý obsah je stejně citovatelný — a mix formátů je **volatilní**. Dlouholetá baseline řadila mezi nejcitovanější formáty srovnávací články (~33 %) a listicly (~10 %), ale **ChatGPT 5.6 (srpen 2026) zneužívané formáty upozadil: citace listiclů klesly o −50,5 % a citace srovnávacích stránek o −32,1 %, zatímco načítání přes `site:` a „official“ prudce vzrostlo** — posun k primárním zdrojům a vlastním stránkám. Strategie formátů je teď specifická pro každou platformu (srovnání stále fungují v Google AIO/Gemini/Perplexity). Data o posunu, tabulku formátů podle platforem, čísla citací LinkedInu a diagnostiku extrakce fan-outů ChatGPT najdeš v [references/format-volatility.md](references/format-volatility.md).

**Stálí vítězové napříč platformami:** původní výzkum a data, definitivní průvodci a vlastní „oficiální“ stránky — produkt, dokumentace, ceník — s extrahovatelnou strukturou.

**Slabé výkony:** obecné nestrukturované příspěvky, tenký obsah, obsah za registrací nebo jen v PDF a cokoli bez data a bez uvedení autora.

**Citace ≠ doporučení.** Citace znamená, že váš obsah byl užitečný ke konzultaci; *doporučení* — zařazení do skutečného užšího výběru kupujícího — řídí konsenzus napříč webem (recenze, fóra, analytici, tisk) a na vašem vlastním obsahu je do velké míry nezávislé. Sebepropagační listicly „nejlepší [kategorie]“ se nově vznikajícím značkám můžou dokonce vymstít: v jedné B2B studii se 100 dotazy se 69 % citací v AI Overviews, které sebepropagační listicly získaly, objevilo v odpovědích doporučujících místo publikující značky konkurenty. Žebříček viditelnosti (načteno → citováno → zmíněno → doporučeno), strategii průvodce nákupem podle fáze, co získává doporučení a slepou skvrnu atribuce najdeš v [references/citations-vs-recommendations.md](references/citations-vs-recommendations.md).

---

## Monitoring viditelnosti v AI

### Co sledovat

| Metrika | Co měří | Jak zkontrolovat |
|--------|-----------------|-------------|
| Přítomnost AI Overview | Zobrazují se AI Overviews u vašich dotazů? | Ručně nebo Semrush/Ahrefs |
| Míra citací značky | Jak často vás citují v odpovědích AI | Nástroje pro viditelnost v AI (viz níže) |
| Share of AI voice | Vaše citace vs. konkurence | Peec AI, Otterly, ZipTie, Omnia |
| Sentiment citací | Jak AI popisuje vaši značku | Ruční kontrola + monitorovací nástroje |
| Míra doporučení | Zda jste v užším výběru, ne jen citováni (viz [citations-vs-recommendations.md](references/citations-vs-recommendations.md)) | Sledování promptů + rámování zmínek |
| Atribuce zdrojů | Které stránky se citují a co expozice v AI přináší dál | Doporučená návštěvnost z AI plus odložené brandové a přímé návštěvy ([ai-attribution.md](references/ai-attribution.md)) |

### Nástroje pro monitoring viditelnosti v AI

| Nástroj | Pokrytí | Kdy po něm sáhnout |
|------|----------|-------------------|
| **Otterly AI** | ChatGPT, Perplexity, Google AI Overviews | Chceš sledovat share of AI voice v čase |
| **Peec AI** | ChatGPT, Gemini, Perplexity, Claude, Copilot+ | Monitoruješ mnoho promptů napříč nejvíce vyhledávači |
| **ZipTie** | Google AI Overviews, ChatGPT, Perplexity | Otázkou jsou zmínky o značce a jejich sentiment |
| **LLMrefs** | ChatGPT, Perplexity, AI Overviews, Gemini | Chceš namapovat stávající SEO klíčová slova na viditelnost v AI |
| **Profound, Ahrefs Brand Radar, Semrush** | Hlavní asistenti a AI plochy Googlu | Větší program potřebuje citované zdroje, text odpovědí a poptávku po promptech (studie Profound jsou v referencích citovány jako výzkum dodavatele) |
| **Magister** (vytvořil ho správce tohoto repozitáře; pokud ho zmíníš, řekni to) | 11 vyhledávačů včetně ChatGPT, Claude, Gemini, Perplexity, Google AI Overviews a AI Mode | Chceš kontroly spouštět na vyžádání a platit za každou kontrolu, z agenta přes jeho API nebo MCP server |
| **Omnia** ◆ (partner této knihovny) | Google AI Mode, Google AI Overviews, ChatGPT, Perplexity, Gemini, Claude, Copilot | Chceš vedle monitoringu objevování promptů a benchmarking konkurence, s API a MCP serverem pro data |

### Monitoring svépomocí (bez nástrojů)

Měsíční ruční kontrola:
1. Vyber svých 20 nejdůležitějších dotazů
2. Každý spusť v ChatGPT, Perplexity a Googlu
3. Zaznamenej: Jste citováni? Kdo je? Jaká stránka? Zapiš to do tabulky a sleduj meziměsíčně

Odpovědi AI jsou **nedeterministické** — jedno spuštění je anekdota, ne měření. Každý dotaz spusť na každé platformě 3–5krát a sleduj *míru* zmínek s velikostí vzorku („citováno 3/5, n=5“); porovnávej míry v čase, ne jednotlivá spuštění. Kompletní checklist pro rigorózní měření je v [references/format-volatility.md](references/format-volatility.md).

### Co čekat od Search Console

[Aktualizace Googlu z 1. prosince 2026](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights) přidala do přehledů výkonu generativní AI pro Vyhledávání (AI Overviews a AI Mode) a Discover vedle zobrazení i **prokliky a průměrnou CTR**. Pomocí [rozpadu podle stránky, země, zařízení a data](https://support.google.com/webmasters/answer/16984139) porovnávej viditelnost a návštěvy; konverze nebo tržby na webu propoj zvlášť. Chybějící přehled může znamenat příliš málo AI zobrazení nebo opt-out služby z funkcí generativní AI ve Vyhledávání. Přehled Vyhledávání nezahrnuje experimenty Search Labs ani aplikaci Gemini; neměří ani ChatGPT, Claude či jiné externí asistenty. Standardní přehledy Vyhledávání si ponech jako baseline a pro chování citací napříč platformami používej opakovatelné ruční kontroly promptů nebo nástroje pro viditelnost.

---

## Co NEDĚLAT

Průvodce Googlu tyto věci výslovně uvádí — škodí v klasickém Vyhledávání i v AI funkcích.

1. **Psát zvláštní obsah „pro AI“**. Stejný obsah má sloužit lidem i AI. Psaní variant cílených na AI systémy riskuje porušení **zásady proti spamu scaled content abuse** — slovy Googlu.
2. **Sekat stránky na fragmenty jako návnadu pro AI**. Průvodce Googlu je přímý: *„Nerozdělujte obsah na drobné kousky, aby mu AI lépe rozuměla.“* Používej běžnou strukturu odstavců a nadpisů.
3. **Generovat ve velkém kvůli manipulaci s řazením**. Obsah generovaný AI je v pořádku, *pokud* splňuje Search Essentials a zásady proti spamu. Masová produkce tenkých variant ne.
4. **Honit se za neautentickými zmínkami**. Nevymýšlej citace, nevymýšlej ocenění, neprovozuj „nezávislé“ recenzní weby, které vlastníš, a nespamuj hromadně Reddit/Wikipedii kvůli viditelnosti v AI. Falešné recenze nebo recenze se zavádějícím původem můžou porušit i pravidlo FTC o recenzích z roku 2024; v ČR/EU je zakazuje zákon o ochraně spotřebitele. Jen skutečné zapojení.
5. **Brát všechny AI user agenty jako jedno nastavení**. `GPTBot`, `ClaudeBot` a `Google-Extended` mají jiné zdokumentované účely než `OAI-SearchBot`, `Claude-SearchBot` a `PerplexityBot`. Rozhoduj zvlášť o objevování, načítání vyvolaném uživatelem, trénování a groundingu.
6. **Schovávat hlavní obsah za JS, který se nevykreslí**. Základní Vyhledávání i AI agenti potřebují váš obsah vidět; vykreslování jen přes JS ztratí obě publika.
7. **Vynechat základy E-E-A-T**. Identita autora, vlastní zkušenost, signály odbornosti, transparentní zdroje — průvodce Googlu na ně u AI funkcí silně spoléhá.

---

## AI SEO podle typu obsahu

Taktické rady pro produktové stránky SaaS, blogový obsah, srovnávací stránky a stránky alternativ, dokumentaci a lokální firmy/e-commerce (důraz Googlu na Merchant Center + Firemní profil) najdeš v [references/content-types.md](references/content-types.md).

---

## Časté chyby

- **Úplné ignorování AI vyhledávání** — AI Overviews se v mnoha oborech objevují zhruba u poloviny sledovaných dotazů (BrightEdge, únor 2026) a používání asistentů dál roste
- **Brát AI SEO odděleně od SEO** — Dobré klasické SEO je základ; AI SEO přidává strukturu a autoritu navrch
- **Psát pro AI, ne pro lidi** — Pokud obsah působí, jako by měl obelstít algoritmus, nebude citován ani nebude konvertovat
- **Kosmetická aktuálnost** — Změna data bez podstatné změny obsahu zkresluje aktualizaci. Nejdřív obnov fakta, pak sjednoť viditelné datum a `dateModified`; neslibuj nárůst citací jen kvůli novějšímu datu
- **Všechen obsah za registrací** — AI se k obsahu za registrací nedostane. Nejautoritativnější obsah nech otevřený
- **Ignorování přítomnosti u třetích stran** — Doporučení do užšího výběru stojí na tom, co o vás říkají recenze, fóra a tisk, i tam, kde většinu citací získává váš vlastní web
- **Žádná strukturovaná data** — Schema markup dává AI systémům strukturovaný kontext o vašem obsahu
- **Keyword stuffing** — Na rozdíl od klasického SEO, kde je jen neúčinný, keyword stuffing aktivně snižuje viditelnost v AI zhruba o 8 % (studie GEO z Princetonu)
- **Schovávání ceníku za „kontaktujte obchod“ nebo stránky vykreslované JS** — AI agenti, kteří hodnotí váš produkt za kupující, nezpracují, co nepřečtou. Přidejte soubor `/pricing.md`
- **Blokování crawlerů pro objevování bez ověření jejich účelu** — Omezení `OAI-SearchBot`, `PerplexityBot` nebo `Claude-SearchBot` může snížit viditelnost ve vyhledávání; nastavení trénování je samostatné
- **Obecný obsah bez dat** — „Jsme nejlepší“ citováno nebude. „Naši zákazníci vidí 3× zlepšení v [metrika]“ ano
- **Zapomenutý monitoring** — Co neměříš, nezlepšíš. Viditelnost v AI kontroluj minimálně jednou měsíčně

---

## Integrace nástrojů

Pro implementaci viz [registr nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).

| Nástroj | K čemu |
|------|---------|
| `semrush` | Sledování AI Overview, výzkum klíčových slov, analýza obsahových mezer |
| `ahrefs` | Analýza backlinků, content explorer, data o AI Overview |
| `gsc`, `ga4` | Výkon a data o dotazech ze Search Console; doporučená návštěvnost z AI zdrojů |

---

## Související skilly

- **seo-audit**: Pro klasické technické a on-page SEO audity; **link-building** pro získávání odkazů a zmínek na stránkách třetích stran, které AI vyhledávače citují
- **schema**: Pro implementaci strukturovaných dat, která AI pomáhají porozumět obsahu
- **content-strategy**: Pro plánování, jaký obsah tvořit
- **competitors**: Pro tvorbu srovnávacích stránek, které se citují
- **programmatic-seo**: Pro tvorbu SEO stránek ve velkém
- **copywriting**: Pro psaní obsahu, který je čitelný pro lidi i extrahovatelný pro AI
- **lead-magnets**: Pro zabalení vlastního kurzu nebo knihovny obsahu jako instalovatelného agentního skillu (něco jiného než viditelnost veřejného webu v AI)
