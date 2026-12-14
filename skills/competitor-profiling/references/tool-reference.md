# Reference MCP nástrojů pro profilování konkurence

Rychlá reference k MCP nástrojům Firecrawl a DataForSEO používaným při profilování konkurence.

## Obsah
- Nástroje Firecrawl (scraping webu)
- Nástroje DataForSEO (SEO a tržní data)
- Doporučené pořadí kroků
- Ošetření chyb

---

## Nástroje Firecrawl

### firecrawl_map
**Účel**: Zjistit všechny URL na webu konkurenta a identifikovat klíčové stránky.
**Kdy použít**: První krok u každého konkurenta — před scrapováním jednotlivých stránek.
**Klíčový výstup**: Seznam URL s typy/cestami stránek.
**Tip**: Hledej cesty obsahující `/pricing`, `/features`, `/about`, `/customers`, `/integrations`, `/blog`, `/changelog`. U českých webů také `/cenik`, `/funkce`, `/o-nas`, `/reference`, `/integrace`.

### firecrawl_scrape
**Účel**: Vytěžit obsah jedné stránky jako čistý markdown.
**Kdy použít**: Po zmapování scrapuj každou klíčovou stránku zvlášť.
**Klíčový výstup**: Obsah stránky ve formátu markdown — titulky, text, strukturovaná data.
**Tip**: Homepage scrapuj jako první — odhalí positioning, publikum a sociální důkaz najednou.

**Strukturovaná data (režim JSON)**
**Účel**: Vytěžit ze stránky strukturovaná data podle schématu — ve volání scrape si vyžádej formát `json`.
**Kdy použít**: Když potřebuješ konkrétní datové body v konzistentním formátu (např. detaily cenových tarifů, seznamy funkcí).
**Tip**: Definuj jasné schéma toho, co chceš vytěžit — je to spolehlivější než parsování surového markdownu.

### firecrawl_search
**Účel**: Vyhledat na webu konkrétní obsah o konkurentovi.
**Kdy použít**: Hledání recenzních stránek, mediálních zmínek nebo zmínek o konkurentovi mimo jeho vlastní web.
**Ukázkové dotazy**:
- `"[Competitor Name]" site:g2.com`
- `"[Competitor Name]" review`
- `"[Competitor Name]" funding OR raised`
- Pro české konkurenty: `"[Competitor Name]" site:heureka.cz`, `"[Competitor Name]" recenze`, `"[Competitor Name]" investice`

### firecrawl_crawl
**Účel**: Procházet více stránek webu v jedné operaci.
**Kdy použít**: Hloubkové profily, kde chceš analyzovat mnoho stránek (např. všechny stránky funkcí, všechny články blogu). Dražší — používej uvážlivě.
**Tip**: Nastav limit stránek, abys neprocházel celé weby. Cil na konkrétní vzory URL.

---

## Nástroje DataForSEO MCP

### Data na úrovni domény

#### backlinks_summary
**Účel**: Získat autoritu domény, celkový počet backlinků, odkazující domény, spam skóre.
**Vstup**: Cílová doména (např. `competitor.com`)
**Klíčové metriky**: `domain_rank`, `total_backlinks`, `referring_domains`, `backlinks_spam_score`

#### backlinks_referring_domains
**Účel**: Vypsat nejlepší odkazující domény — ukazuje, odkud plyne jejich odkazová hodnota.
**Vstup**: Cílová doména + limit
**Klíčové metriky**: Pro každou doménu: `rank`, `backlinks`, název `domain`

#### dataforseo_labs_google_domain_rank_overview
**Účel**: Přehled organického vyhledávání — návštěvnost, klíčová slova, hodnota návštěvnosti.
**Vstup**: Cílová doména
**Klíčové metriky**: `organic_count` (klíčová slova), `organic_traffic` (odhad měsíčně), `organic_cost` (hodnota návštěvnosti v $)
**Tip**: U českých webů nastav lokaci a jazyk na Česko/češtinu; data pokrývají jen Google, ne Seznam.

#### dataforseo_labs_google_ranked_keywords
**Účel**: Na jaká klíčová slova se doména umisťuje a na jakých pozicích.
**Vstup**: Cílová doména
**Klíčové metriky**: Pro každé klíčové slovo: `keyword`, `position`, `search_volume`, `url` (umisťující se stránka)
**Tip**: Seřaď podle návštěvnosti a najdeš jejich nejhodnotnější klíčová slova.

#### dataforseo_labs_google_keywords_for_site
**Účel**: Klíčová slova relevantní pro doménu — širší než klíčová slova s pozicí, zahrnuje příležitosti.
**Vstup**: Cílová doména
**Klíčové metriky**: `keyword`, `search_volume`, `competition`, `cpc`

### Konkurenční analýza

#### dataforseo_labs_google_competitors_domain
**Účel**: Najít nejbližší organické konkurenty domény podle překryvu klíčových slov.
**Vstup**: Cílová doména
**Klíčové metriky**: `domain`, `avg_position`, `intersections` (sdílená klíčová slova), `full_domain_rank`
**Tip**: Může odhalit konkurenty, se kterými uživatel nepočítal.

#### dataforseo_labs_google_domain_intersection
**Účel**: Najít klíčová slova, na která se umisťují obě domény — ukazuje přímou konkurenci.
**Vstup**: Dvě cílové domény
**Klíčové metriky**: `keyword`, pozice pro každou doménu, `search_volume`
**Tip**: Použij k porovnání domény uživatele s každým konkurentem.

#### dataforseo_labs_google_relevant_pages
**Účel**: Najít nejdůležitější stránky domény podle organické návštěvnosti.
**Vstup**: Cílová doména
**Klíčové metriky**: `page`, `metrics` (návštěvnost, klíčová slova na stránku)
**Tip**: Odhaluje jejich obsahovou strategii — které stránky přinášejí nejvíc hodnoty.

### Detekce technologií

#### domain_analytics_technologies_domain_technologies
**Účel**: Zjistit technologický stack, který doména používá.
**Vstup**: Cílová doména
**Klíčové metriky**: Technologie seskupené podle kategorie (CMS, analytika, marketing, platby atd.)

### Hloubkový pohled na backlinky

#### backlinks_backlinks
**Účel**: Vypsat jednotlivé backlinky na doménu.
**Vstup**: Cílová doména + limit
**Klíčové metriky**: `url_from`, `url_to`, `anchor`, `domain_from_rank`, `is_new`

#### backlinks_bulk_ranks
**Účel**: Porovnat domain rank více domén najednou.
**Vstup**: Pole cílových domén
**Klíčové metriky**: `domain_rank` pro každou doménu
**Tip**: Použij pro souhrnnou srovnávací tabulku.

---

## Doporučené pořadí kroků

### Rychlý přehled (na konkurenta)

```
1. firecrawl_map → získat URL webu
2. Paralelně:
   a. firecrawl_scrape → homepage
   b. firecrawl_scrape → stránka s ceníkem
   c. dataforseo_labs_google_domain_rank_overview → organické metriky
   d. backlinks_summary → autorita domény
3. Sestavit zkrácený profil
```

### Hloubkový profil (na konkurenta)

```
1. firecrawl_map → získat URL webu
2. Paralelně (dávka 1 — scraping):
   a. firecrawl_scrape → homepage
   b. firecrawl_scrape → stránka s ceníkem
   c. firecrawl_scrape → stránka/stránky funkcí
   d. firecrawl_scrape → stránka o firmě
   e. firecrawl_scrape → stránka se zákazníky/případovými studiemi
   f. firecrawl_scrape → stránka s integracemi
3. Paralelně (dávka 2 — SEO data):
   a. dataforseo_labs_google_domain_rank_overview
   b. dataforseo_labs_google_ranked_keywords
   c. backlinks_summary
   d. backlinks_referring_domains
   e. dataforseo_labs_google_relevant_pages
   f. dataforseo_labs_google_competitors_domain
4. Paralelně (dávka 3 — volitelné doplňky):
   a. domain_analytics_technologies_domain_technologies
   b. firecrawl_search → recenze na G2/Capterra (u českých firem i Heureka, Firmy.cz)
   c. dataforseo_labs_google_domain_intersection (vs. doména uživatele)
5. Sestavit plný profil
```

### Více konkurentů (3+)

```
1. Paralelně zmapovat weby všech konkurentů
2. Paralelně scrapovat všechny homepage, pak paralelně stránky s ceníkem
3. Paralelně stáhnout domain_rank_overview pro všechny
4. Najednou stáhnout backlinks_bulk_ranks pro všechny
5. Profily sestavovat postupně (syntéza vyžaduje soustředění)
6. Souhrnné srovnání sestavit nakonec
```

---

## Ošetření chyb

| Problém | Postup |
|-------|--------|
| Firecrawl scrape vrací prázdný/blokovaný výsledek | U webů silně závislých na JS zkus `firecrawl_browser_create` |
| Stránka s ceníkem v mapě chybí | Hledej `/pricing`, `/plans`, `/packages` (u českých webů `/cenik`, `/tarify`) — některé weby používají jiné cesty |
| DataForSEO pro doménu nevrací data | Doména může být příliš nová nebo malá — do profilu poznamenej „nedostatek dat“ |
| Narazíš na limity požadavků | Rozlož požadavky v čase; nejdřív stahuj nejhodnotnější data |
| Scraping recenzní stránky je blokován | Pomocí `firecrawl_search` najdi cachované nebo alternativní zdroje recenzí |

---

## Alternativní sada: jiný zdroj SEO dat + WebFetch

Pokud Firecrawl nebo DataForSEO nejsou k dispozici, použij pro SEO a tržní data jakýkoli připojený zdroj SEO dat (Ahrefs nebo Semrush MCP, Ubersuggest MCP či podobný) a pro scraping stránek **WebFetch**. Mapování nástrojů níže používá jako vypracovaný příklad Ubersuggest MCP; stejná pole se mapují i na ostatní. Pokrytí je o něco méně komplexní — bez mapování webu, bez strukturované extrakce, bez detekce technologií — ale pro rychlé přehledy a většinu potřeb profilování konkurence stačí.

### Kdy použít kterou sadu

| Schopnost | Primární (preferovaná) | Alternativní |
|---|---|---|
| Scraping stránek | Firecrawl MCP | WebFetch (vestavěný v Claude Code) |
| Zjištění URL webu | `firecrawl_map` | Ruční zkoušení běžných cest |
| SEO metriky | DataForSEO MCP | Ubersuggest MCP |
| Data o backlinkách | Nástroje backlinks v DataForSEO | Ubersuggest `backlinks_overview` + `linking_domains` |
| Detekce technologií | `domain_analytics_technologies_domain_technologies` | V alternativní sadě není k dispozici |
| Těžení recenzí | `firecrawl_search` → G2/Capterra | WebFetch přímo na URL G2/Capterra |

Na začátku každé relace zkontroluj, které MCP jsou k dispozici, a podle toho zvol sadu. Pokud jsou k dispozici obě, preferuj primární.

---

### WebFetch (alternativa k Firecrawlu)

**Účel**: Stáhnout a přečíst jakoukoli veřejnou webovou stránku jako text.
**Součást**: Claude Code — MCP není potřeba.
**Omezení oproti Firecrawlu**: Žádné mapování webu (zjišťování URL); žádná strukturovaná extrakce; stránky silně závislé na JavaScriptu nemusí vykreslit dobře.

Protože WebFetch URL webu nemapuje, zkoušej u každého konkurenta ručně běžné cesty:

| Typ stránky | Cesty k vyzkoušení |
|---|---|
| Homepage | `https://[domain]/` |
| Ceník | `/pricing`, `/plans`, `/packages`, `/pricing-plans`, `/cenik`, `/tarify` |
| O firmě | `/about`, `/about-us`, `/company`, `/team`, `/o-nas` |
| Funkce / produkt | `/features`, `/product`, `/platform`, `/solutions`, `/funkce`, `/reseni` |
| Zákazníci | `/customers`, `/case-studies`, `/clients`, `/success-stories`, `/reference` |
| Integrace | `/integrations`, `/apps`, `/connect`, `/integrace` |
| Blog | `/blog`, `/resources`, `/insights` |

Nejdřív stáhni homepage. Její navigační odkazy často odhalí skutečné cesty ke stránkám s ceníkem, funkcemi a „o nás“ — použij je, místo abys hádal.

---

### Nástroje Ubersuggest MCP (alternativa k DataForSEO)

Mapování z ekvivalentů DataForSEO:

#### domain_overview
**Ekvivalent v DataForSEO**: `dataforseo_labs_google_domain_rank_overview`
**Účel**: Odhad organické návštěvnosti na úrovni domény, počet klíčových slov, skóre domény a souhrn backlinků v jednom volání.
**Vstup**: `root_domain` (např. `competitor.com`), `country` (výchozí: `us`; pro Česko nastav příslušný kód země, pokud ho nástroj podporuje)
**Klíčové metriky**: `domain_score`, `organic_monthly_traffic`, `organic_keywords`, `paid_keywords`

#### backlinks_overview
**Ekvivalent v DataForSEO**: `backlinks_summary`
**Účel**: Autorita domény, celkový počet backlinků, počet odkazujících domén.
**Vstup**: `root_domain`
**Klíčové metriky**: `domain_authority`, `total_backlinks`, `referring_domains`

#### linking_domains
**Ekvivalent v DataForSEO**: `backlinks_referring_domains`
**Účel**: Seznam nejlepších domén odkazujících na cíl — ukazuje, odkud plyne odkazová hodnota.
**Vstup**: `root_domain`

#### domain_keywords
**Ekvivalent v DataForSEO**: `dataforseo_labs_google_ranked_keywords`
**Účel**: Klíčová slova, na která se doména umisťuje, s pozicí a odhadem hledanosti.
**Vstup**: `root_domain`, `country`
**Tip**: Seřaď podle návštěvnosti a najdeš jejich nejhodnotnější klíčová slova.

#### domain_top_pages
**Ekvivalent v DataForSEO**: `dataforseo_labs_google_relevant_pages`
**Účel**: Stránky, které přinášejí nejvíc organické návštěvnosti — odhalují obsahovou strategii.
**Vstup**: `root_domain`, `country`

#### competitors (Ubersuggest)
**Ekvivalent v DataForSEO**: `dataforseo_labs_google_competitors_domain`
**Účel**: Najít organické konkurenty podle překryvu klíčových slov — může odhalit soupeře, se kterými uživatel nepočítal.
**Vstup**: `root_domain`, `country`

---

### Doporučené pořadí kroků (Ubersuggest + WebFetch)

#### Rychlý přehled (na konkurenta)

```
1. WebFetch homepage konkurenta → vytěžit navigační odkazy a najít skutečné cesty stránek
2. Paralelně:
   a. WebFetch stránky s ceníkem (z navigace nebo zkusit /pricing)
   b. domain_overview → návštěvnost + počet klíčových slov + skóre domény
   c. backlinks_overview → autorita domény
3. Sestavit zkrácený profil
```

#### Hloubkový profil (na konkurenta)

```
1. WebFetch homepage → vytěžit navigační odkazy
2. Paralelně (scraping):
   a. WebFetch stránky s ceníkem
   b. WebFetch stránky funkcí/produktu
   c. WebFetch stránky o firmě
   d. WebFetch stránky se zákazníky/případovými studiemi
   e. WebFetch přehledu blogu (signály obsahové strategie)
3. Paralelně (SEO data):
   a. domain_overview
   b. backlinks_overview
   c. domain_keywords
   d. domain_top_pages
   e. linking_domains
   f. competitors
4. Sestavit plný profil
```

#### Více konkurentů (3+, alternativní sada)

```
1. Paralelně WebFetch všech homepage
2. Paralelně WebFetch stránek s ceníkem (cesty z navigace homepage)
3. Paralelně stáhnout domain_overview pro všechny
4. Paralelně stáhnout backlinks_overview pro všechny
5. Profily sestavovat postupně; souhrn nakonec
```

### Ošetření chyb (alternativní sada)

| Problém | Postup |
|---|---|
| WebFetch vrací prázdný výsledek nebo chybovou stránku | Zkus variantu `https://www.[domain]/`; pokud je web vykreslovaný JS, poznamenej to a označ v profilu |
| Stránka s ceníkem na běžných cestách chybí | Než to vzdáš, zkontroluj v HTML navigace homepage odkaz na ceník |
| Dynamický obsah se zobrazuje jako „0“ nebo prázdný | Počítadla vykreslovaná JavaScriptem (počet zaměstnanců, klientů, živé statistiky) vracejí přes WebFetch zástupné hodnoty — poznamenej mezeru a v profilu označ jako „vykresleno JS, hodnota nepotvrzena“. Pokud je hodnota zásadní, použij prohlížečový režim Firecrawlu. |
| Ubersuggest pro doménu nevrací data | Doména může být příliš nová nebo malá — do profilu poznamenej „nedostatek dat“ |
| Nástroj Ubersuggest není k dispozici | Zkontroluj připojení MCP; jako zálohu použij WebFetch SEO/tiskových stránek konkurenta jen pro kvalitativní signály |
