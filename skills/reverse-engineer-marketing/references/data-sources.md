# Zdroje dat pro rozbor

Odkud pocházejí důkazy pro jednotlivé fáze. Skill nezávisí na konkrétním nástroji pro data o vyhledávání a návštěvnosti: použij, co má uživatel, ale drž jednoho dodavatele na křivku. Příspěvky ze sociálních sítí pocházejí ze ScrapeCreators nebo Apify. Bezplatné zdroje mají přednost. Cenu placeného volání uveď dřív, než ho provedeš, a průběžně sčítej náklady proti limitu.

**Kolik běh stojí.** Režim Quick může zůstat na 0 USD, pokud používá jen přibalený skript a ruční kontroly. Placená volání plného rozboru (historie návštěvnosti, klíčová slova podle URL, backlinky, stahování reklam a sociálních sítí) uveď jako rozpětí před prvním placeným voláním a pak je sleduj proti limitu (výchozí 5 USD). Před fází 2 sděl uživateli očekávaný počet placených volání a dolarové rozpětí pro tento cíl. Pokud by rozpětí překročilo limit, přepni na Quick nebo požádej o jeho navýšení. Typické rozpětí zůstává prázdné, dokud se nedoplní z naměřeného běhu na konkrétním webu, se zaznamenanou skutečnou cenou dodavatele. Číslo si nevymýšlej.

## Obsah
- Přibalený skript
- Bezplatné zdroje
- Vyhledávání, návštěvnost a backlinky
- Zmínky a citace v AI
- Příspěvky na sociálních sítích a knihovny reklam
- Přepisy
- Prohlížeč a schránka pro průzkum zevnitř
- Vlastní data uživatele
- Když zdroj selže

---

## Přibalený skript

`scripts/teardown.mjs` (Node 18+, bez závislostí, bez API klíčů) pokrývá bezplatné důkazy:

| Příkaz | Co vrací |
|---|---|
| `site <domain>` | Všechny URL ze sitemapy, seskupené podle rodin stránek, s jazykovými prefixy sloučenými |
| `stack <domain> --months 24` | Reklamní pixely, analytiku, testování, doporučovací a lifecycle skripty, s prvním měsícem, kdy se každý objeví v měsíčních záznamech Wayback |
| `history <url> --months 24` | Měsíce, kdy se změnily ceny uvedené na stránce, s archivním odkazem ke každému |
| `hero <url> --months 24` | Měsíce, kdy se změnil titulek, title nebo meta description homepage, s archivními odkazy |
| `sitemap-growth <domain> --months 24` | Velikost sitemapy po měsících a kdy se poprvé objevila každá rodina stránek |
| `dns <domain>` | Poštovní nástroje (SPF, MX), ověření domén a platformy za běžnými marketingovými subdoménami |
| `subdomains <domain>` | Subdomény z logů certifikátů s datem prvního výskytu, bez náhledových a staging názvů |
| `ads <name> --domain <domain>` | Odkazy do knihoven reklam Meta, Google, LinkedIn a TikTok pro danou firmu |
| `sc-ads <name> --domain <domain>` | Aktivní reklamy Meta, Google a TikTok přes ScrapeCreators (vyžaduje `SCRAPECREATORS_API_KEY`; `--dry-run` ukáže požadavky) |
| `detect <domain>` | Pravděpodobné oborové balíčky s důvody (skripty, text stránek, typy schema) |
| `shopify <domain>` | Veřejný katalog Shopify: produkty s daty vytvoření, ceny a příznaky slev, pořadí bestsellerů, nainstalované aplikace |
| `experiments <domain>` | Nástroje pro testování na straně klienta plus čitelné názvy konfigurací Optimizely a GrowthBook |
| `phones <url>` | Telefonní čísla na stránce, nástroje pro sledování hovorů a testovací URL s UTM pro kontrolu v prohlížeči |
| `filings <company>` | Podání u SEC u veřejně obchodovaných firem a podání Form D o získání investic (vyžaduje kontakt v `--ua` nebo `SEC_USER_AGENT`) |
| `cfpb <company>` | Stížnosti spotřebitelů u CFPB po měsících, s hlavními produkty a problémy |
| `fdic <bank>` | Čtvrtletní aktiva, vklady a počty zaměstnanců z FDIC |
| `jobs <domain>` | Otevřené pozice z veřejné nástěnky Greenhouse, Lever nebo Ashby: funkce, marketingové kanály, pro které se nabírá, jmenované nástroje, jazyky |
| `reviews <app> --domain <domain>` | Recenze v App Store: objem a hodnocení po měsících, výrazy typické pro recenze s 1–2 hvězdičkami, nedávné nízké recenze (`--from file.csv` pro jakýkoli jiný zdroj) |
| `adoption --npm <pkg> --pypi <pkg> --github <owner/repo>` | Měsíční stažení z npm a PyPI a historie hvězdiček na GitHubu (hvězdičky vyžadují `GITHUB_TOKEN`) |
| `compare <domain> <domain> ... --you <domain>` | Několik konkurentů vedle sebe: co dělají všichni, co dělá jen jeden, co chybí uživateli (režim Landscape) |
| `moves` | Nárůst na shluk kroků a vedoucí kanály (fáze 7) |
| `diff` | Kroky v novém záznamu, které nebyly ve starém (režim Watch) |

Omezení, která uveď v poznámkách k metodě:
- `stack` vidí jen skripty ve zdrojovém kódu stránky. Tagy načítané přes tag manager nebo až po cookie liště se neukážou, takže chybějící pixel není důkazem, že se kanál nepoužíval. (V EU, kde se marketingové skripty kvůli souhlasu s cookies často načítají až po kliknutí, je to častější.)
- První měsíc ve `stack` je první měsíční záznam se skriptem. Pokud se rovná prvnímu měsíci období (`present_at_start`), nástroj tam už byl.
- Když web blokuje skriptované stahování, `detect`, `experiments` a `phones` místo toho čtou jeho poslední záznam ve Wayback a uvedou to v `source`. Skript se nemaskuje, aby blokaci obešel.
- `history` čte ceny z HTML. Stránky, které vykreslují ceny JavaScriptem, se objeví pod `no_prices`. Tyto záznamy otevři ručně.

## Bezplatné zdroje

| Zdroj | K čemu ho použít |
|---|---|
| Web cíle | Ceník, tok registrace, dokumentace, data v changelogu, partnerské a affiliate stránky, odznaky |
| Wayback Machine | Kdy se poprvé objevily stránky a rodiny stránek: `web.archive.org/cdx/search/cdx?url=target.com/templates/*&output=json&collapse=urlkey` vypíše archivované URL s daty |
| Knihovny reklam | Aktivní reklamy, data běhu a landing pages (odkazy z `ads`) |
| Google Trends | Relativní zájem o značku po měsících, když není k dispozici objem brandového vyhledávání |
| AI asistenti | Kontroly AI odpovědí z fáze 2, prováděné ručně |
| Vyhledávací operátory | `"made with target"`, `site:reddit.com "target"`, `site:target.com/compare` |
| Kariérní stránka a veřejné pracovní portály | Otevřené pozice pro kontrolu náboru (`jobs`) |
| API App Store, npm, PyPI a GitHub | Recenze (`reviews`), stažení a hvězdičky (`adoption`) |

> Pro české cíle přidej: obchodní rejstřík a sbírku listin (justice.cz) a ARES pro účetní závěrky a změny ve vedení, Heureku a Zboží.cz pro recenze a ceny e-shopů, Firmy.cz a Mapy.com pro recenze místních firem, české pracovní portály (Jobs.cz, Startup Jobs) a Sklik, jehož reklamy v žádné veřejné knihovně nejsou.

## Vyhledávání, návštěvnost a backlinky

Použij kterýkoli z těchto zdrojů, který uživatel už má. Pro křivku vyber jeden a drž ho po celé období, i pro vlastní doménu uživatele ve fázi 8.

| Zdroj | Měsíční historie | Klíčová slova podle URL | Backlinky a anchory | Přístup |
|---|---|---|---|---|
| [DataForSEO](../../../tools/integrations/dataforseo.md) | Historický přehled pozic | Klíčová slova s pozicemi | Souhrn backlinků, anchory | Platba za volání; CLI v repozitáři |
| [Semrush](../../../tools/integrations/semrush.md) | Historie organické návštěvnosti | Organické pozice | Backlinky, anchory | Předplatné; MCP |
| [Ahrefs](../../../tools/integrations/ahrefs.md) | Historie organické návštěvnosti | Organická klíčová slova | Odkazující domény, anchory | Předplatné; MCP |
| [Similarweb](../../../tools/integrations/similarweb.md) | Návštěvy a zdroje návštěvnosti po měsících | Hlavní klíčová slova | - | Předplatné |
| [RankParse](../../../tools/integrations/rankparse.md) | - | - | Backlinky, technologie | Platba za volání |

Pro technologie nad rámec zdrojového kódu stránky [TheirStack](../../../tools/integrations/theirstack.md) odvozuje nástroje z pracovních inzerátů a pokrývá i kontrolu náboru. Pro novinky, investice a zmínky prohledává [Exa](../../../tools/integrations/exa.md) web podle významu. Datové brány s více poskytovateli (jeden klíč, mnoho dodavatelů, účtování za volání) jsou uvedené v [registru nástrojů](../../../tools/REGISTRY.md).

> V ČR: zahraniční nástroje mají pro malé české weby řídká data a nevidí vyhledávání na Seznamu. Uveď to v poznámkách k metodě a odhady ber jako orientační.

## Zmínky a citace v AI

Použij tracker promptů, který má uživatel připojený. Dává podíl hlasu a citace v čase, které můžou jít na časovou osu vedle návštěvnosti. Stejnou sadu promptů spusť pro cíl i uživatele.

| Možnost | Poznámky |
|---|---|
| Trackery promptů | Peec AI, Otterly, ZipTie, LLMrefs, Profound, Omnia, Ahrefs Brand Radar, Semrush. Viz tabulka monitorovacích nástrojů v **ai-seo** |
| [Magister](https://magistermarketing.com?ref=marketingskills) | Spouští kontroly viditelnosti v AI a reporty citací napříč asistenty ze svého připojeného workspace |
| Ruční kontroly | Bezplatná záloha: polož tři až pět otázek kupujících v ChatGPT, Perplexity, Gemini a Google AI Overviews; zaznamenej pořadí, v jakém jsou jmenované značky, a citované stránky |

*Upozornění: Magister vytvořil Corey Haines, který spravuje tento repozitář.*

## Příspěvky na sociálních sítích a knihovny reklam

| Potřeba | [ScrapeCreators](../../../tools/integrations/scrapecreators.md) | [Apify](../../../tools/integrations/apify.md) |
|---|---|---|
| Videa a Shorts na YouTube | `/v1/youtube/channel-videos`, `/v1/youtube/channel/shorts` | Actory pro scraping YouTube |
| Videa na TikToku | `/v3/tiktok/profile/videos` | Actory pro scraping TikToku |
| Příspěvky na Instagramu | `/v2/instagram/user/posts` | Actory pro scraping Instagramu |
| Příspěvky na X | `/v1/twitter/user-tweets` | Actory pro scraping X |
| Zmínky na Redditu | `/v1/reddit/search` | Actory pro scraping Redditu |
| Reklamy Meta | `/v1/facebook/adLibrary/company/ads` | Actory pro Meta Ad Library |
| Reklamy Google | `/v1/google/company/ads` | Actory pro Google Ads Transparency |
| Reklamy TikTok | `/v1/tiktok/ad-library/search` | Actory pro reklamy TikTok |
| Příspěvky a reklamy na LinkedInu | Nepoužívá se | Nepoužívá se |

- **ScrapeCreators** je jeden klíč s jedním stylem odpovědí napříč platformami, takže stahování po kanálech je rychlé. Účtuje se v kreditech.
- **Apify** se hodí pro hromadné stahování, plánované běhy a platformy, které ScrapeCreators nepokrývá. Každý actor má vlastní vstup a ceník; nejdřív si přečti jeho stránku.
- **LinkedIn:** firemní stránku, příspěvky zaměstnanců a LinkedIn Ad Library čti ručně. Tento repozitář LinkedIn nescrapuje.
- URL médií expirují. Náhledy a obálky stahuj ve stejném běhu jako příspěvky.
- YouTube Data API (zdarma s klíčem) a veřejný JSON Redditu jsou dobré zálohy, když není nastavený žádný placený zdroj.

> V EU je knihovna reklam Meta úplnější než v USA: díky DSA zobrazuje všechny reklamy (nejen politické), včetně těch neaktivních a dat cílení.

## Přepisy

Pro fázi 4 (hlasy týmu) a hledání reklam v podcastech ve fázi 5:

| Zdroj | Cesta |
|---|---|
| Video na YouTube, TikToku, X | Endpointy přepisů ScrapeCreators nebo vlastní titulky YouTube |
| Podcasty | Tag `podcast:transcript` ve feedu, upload pořadu na YouTube nebo API pro vyhledávání podcastů (Listen Notes, Podscan), pokud má uživatel klíč; jinak stáhni audio a přepiš ho lokálně |

## Prohlížeč a schránka pro průzkum zevnitř

Pro fázi 3, se souhlasem uživatele ke každé akci:

| Potřeba | Možnosti |
|---|---|
| Prohlížeč, který agent ovládá a ze kterého dělá screenshoty | Claude in Chrome, agent-browser, [Browserbase](../../../tools/integrations/browserbase.md) |
| Schránka pro e-mailovou sekvenci | Vyhrazená adresa nebo alias na vlastní doméně uživatele |

## Vlastní data uživatele

Pro fázi 8:

| Zdroj | Co přidává |
|---|---|
| [Google Search Console](../../../tools/integrations/google-search-console.md) | Zobrazení a kliknutí podle rodiny stránek; zda má uživatel vítězné rodiny cíle |
| [GA4](../../../tools/integrations/ga4.md), [PostHog](../../../tools/integrations/posthog.md), [Plausible](../../../tools/integrations/plausible.md) | Mix kanálů a konverze registrací |
| [Google Ads](../../../tools/integrations/google-ads.md), [Meta Ads](../../../tools/integrations/meta-ads.md) | Na kterých sítích uživatel inzeruje a co tam funguje |
| Účty uživatele na sociálních sítích | Stejné stažení obsahu jako ve fázi 6, pro srovnání vedle sebe |

Skutečná čísla uživatele porovnávej jen mezi sebou. Proti cíli použij pro obě domény odhad stejného dodavatele.

## Když zdroj selže

- **Blokovaná stránka:** zkus jednu jinou cestu (jiný fetcher, kopii ve Wayback). Pořád blokováno → uveď to v poznámkách k metodě a pokračuj.
- **Chyba endpointu:** zkus jeden jiný zdroj pro stejnou práci. Pořád selhává → označ položku jako „nedostupné“. Nikdy ji neodhaduj.
- **Žádná historie:** pokud nástroj vrací jen aktuální data, uveď, že křivka před určitým datem není k dispozici. Nenapojuj jiného dodavatele.
