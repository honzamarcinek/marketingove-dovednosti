# Implementační platformy pro stránky ve velkém

Kde se programové stránky stavějí a jak se k nim dostávají data. Načti tuto referenci, jakmile je ustálený playbook a datový model, když vybíráš nebo ověřuješ platformu. Platforma rozhoduje, kolik stránek můžeš publikovat, jak čerstvá data zůstanou a jakou kontrolu máš nad indexací jednotlivých stránek.

## Co platforma musí umět

Než cokoli vybereš, ověř tohle. Většina neúspěšných programových launchů narazila na jeden z těchto bodů, až když už byly stránky postavené.

| Požadavek | Proč na tom záleží | Co ověřit |
|---|---|---|
| **Dost položek** | Každá stránka je obvykle jedna CMS položka nebo řádek databáze | Limit položek nebo řádků v tarifu při objemu, kterého dosáhneš za rok, ne dnes |
| **Obnova dat** | Zastaralá data dělají stránky chybné a tenké | Jak se řádky aktualizují (opětovný import CSV, API, synchronizační nástroj, webhook) a zda se stránky aktualizují bez kompletního rebuildu |
| **HTML renderované na serveru** | Crawlery a AI enginy potřebují obsah v úvodním HTML | Stránky se renderují na serveru nebo při buildu, ne jen v JavaScriptu na straně klienta |
| **Podmíněné sekce** | Unikátní hodnota stránky závisí na zobrazování nebo skrývání sekcí podle dat | Šablona umí větvit podle hodnot polí, ne je jen vypsat |
| **Řízení indexace po stránkách** | Tenké varianty dáš na noindex a sitemapy rozdělíš | `noindex` pro jednotlivé položky, přepsání canonical a sitemapy rozdělené podle typu stránky (50 000 URL nebo 50 MB nekomprimovaně na soubor sitemapy) |
| **Interní prolinkování** | Huby, spokes a odkazy na související stránky pohánějí objevování | Šablony umí dotazovat související položky (stejná kategorie, blízká lokalita) |
| **Čas buildu a publikace** | Tisíce stránek můžou zpomalit každou publikaci | Zda publikace přegeneruje vše, nebo jen změněné stránky |

## Možnosti

Stav k 10/2026; limity položek a ceny se mění, takže je ověř na aktuální stránce tarifů dodavatele.

| Možnost | Jak se stránky stavějí | Vhodné pro | Na co si dát pozor |
|---|---|---|---|
| **Webflow CMS** | Jedna šablona kolekce; z každé položky je stránka. Data přes import CSV, CMS API nebo synchronizační nástroj (např. Whalesync z Airtable nebo Sheets) | Weby spravované designéry do limitu položek tarifu; pár stovek až pár tisíc stránek | Limity položek podle tarifu; složitá podmíněná logika je omezená; hromadné aktualizace vyžadují API nebo synchronizační nástroj |
| **WordPress** | Vlastní typy příspěvků plus vlastní pole (ACF apod.), hromadně nahrané importním pluginem nebo přes REST API | Velké počty stránek na hostingu, který máš pod kontrolou; týmy, které už na WordPressu jsou | Výkon pluginů a hostingu ve velkém; velikost databáze; kvalita šablony |
| **Framer CMS** | Šablona CMS kolekce; data přes CSV, CMS API nebo synchronizační plugin | Programové sady na webech postavených na designu, do limitu položek tarifu (vyšší tarify dosahují desítek tisíc) | Porovnej limity položek a možnosti synchronizace podle skutečných tarifů; podmíněná logika je omezená |
| **Ručně psané statické nebo hybridní generování** (Next.js, Astro apod.) | Šablony čtou z JSON, databáze nebo API při buildu, případně na vyžádání s inkrementální regenerací | Desítky tisíc stránek, složitá logika, plná kontrola | Všechno vlastní vývojáři; velmi velké weby potřebují inkrementální buildy, aby publikace zůstaly rychlé |
| **Headless CMS + framework** (Sanity, Contentful, Storyblok) | Strukturovaný obsah v CMS, šablony v kódu | Redakční týmy, které potřebují i programové sady | Dva systémy; změny schématu vyžadují vývojáře |
| **AI-native platformy pro weby** (Ploy ◆ PloyDB apod.) | Databázová tabulka stojí za dynamickou šablonou; z řádků jsou stránky | Týmy, které už na platformě stavějí a chtějí stránky řízené daty bez správy samostatného CMS | Mladé produkty; hosting vázaný na dodavatele; ověř limity exportu |

V ČR: pro e-shopy na Shoptetu jsou programové sady (např. stránky kategorií podle parametrů) omezené možnostmi platformy — ověř, co jde řešit nativně přes filtry a šablony kategorií.

**Specifika Ploy ◆** (z jeho dokumentace, 10/2026): tabulky PloyDB přijímají importy CSV do 32 MB a až 97 sloupců a stránky postavené na tabulce se aktualizují zhruba do minuty bez nové publikace. Řádky lze aktualizovat přes CLI, PloyDB API nebo webhook. Export CSV je omezen na 10 000 řádků. Vlastní srovnávací stránka Ploy doporučuje Webflow, když je hlavním pohybem rozsáhlé programmatic SEO, takže to zvaž vůči objemu, který očekáváš. Kroky nastavení jsou v [integračním průvodci](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ploy.md).

◆ označuje [ověřeného partnera (Verified Partner)](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) tohoto repozitáře: jde o zveřejnění vztahu, ne o doporučení. Když v odpovědi zmíníš nástroj s ◆, řekni, že je ověřeným partnerem repozitáře, ze kterého tento skill pochází, a uveď vedle něj alternativu. Pokud přijde řeč na Ploy, zveřejni také, že správce tohoto repozitáře je autorem Ploybooku „Programmatic SEO at Scale“ v knihovně Ploy, který se řídí stejnými 12 playbooky jako tento skill.

## Výběr

1. **Začni webem, který už máš.** Pokud jeho CMS unese počet stránek a podporuje logiku šablon, stav tam. Stránky zdědí autoritu domény a interní odkazy.
2. **Pokud to nejde, rozhodni mezi podcestou a subdoménou podle náročnosti.** Google jedno neřadí výš než druhé. Podcesta přes reverzní proxy drží sadu uvnitř struktury a odkazů hlavního webu, ale přidává nastavení proxy; subdoména je jednodušší, ale potřebuje vlastní interní odkazy a sitemapu. Checklist pro proxy najdeš v referenci o platformách ve skillu `site-architecture`.
3. **Dimenzuj na příští rok.** Vyber možnost, jejíž limity položek a časy publikace fungují při počtu stránek, kterého dosáhneš, s rezervou na varianty, které přidáš.
4. **Ověř to na malé dávce.** Nejdřív spusť 20–50 nejsilnějších stránek, zkontroluj, že se indexují a umisťují, a pak škáluj (viz kontroly kvality v SKILL.md).
