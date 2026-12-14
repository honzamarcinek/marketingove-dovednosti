# Platformy a migrace

Kde web postavit, jak k existujícímu webu připojit nové stránky a jak změnit platformu bez ztráty návštěvnosti z vyhledávání. Načti tento soubor, když se uživatel ptá, jaký builder nebo CMS použít, chce přidat sekci nebo landing pages k existujícímu webu, nebo plánuje migraci.

Architektura (stránky, hierarchie, URL, interní odkazy) je na prvním místě a na platformě nezávisí. Vyber platformu, která unese naplánovanou architekturu, ne naopak.

## Obsah
- Kde web postavit
- Možnosti
- Přidání stránek k existujícímu webu
- Migrace bez ztráty návštěvnosti

---

## Kde web postavit

Než zmíníš jakoukoli platformu, polož tyto otázky. Odpovědi obvykle zúží výběr na dvě až tři možnosti.

1. **Kdo bude web po spuštění upravovat?** Designér, marketér, který nesahá do kódu, vývojář, nebo AI agent? Nejlepší platforma pro web, který vlastní designér, je málokdy nejlepší pro web, který vlastní vývojář.
2. **Co má web dělat?** Marketingový web, blog nebo knihovna zdrojů, stránky ve velkém z dat, obchod, produktové obrazovky po přihlášení? Marketingové buildery zvládnou první tři; obchody a aplikace obvykle patří jinam a připojují se odkazem nebo proxy.
3. **Kolik stránek a z jakých dat?** Pár desítek ručně stavěných stránek zvládne skoro cokoli. Stovky nebo tisíce stránek ze šablon potřebují CMS nebo databázi s odpovídajícími limity položek (viz platformní reference skillu `programmatic-seo`).
4. **Co je potřeba napojit?** CRM, formuláře, analytiku, rezervace, reklamní pixely, přihlášení do produktu. Než se zamiluješ do editoru, ověř integrace, na kterých záleží.
5. **Jak velký vendor lock-in je přijatelný?** Jde exportovat kód a obsah a hostovat je jinde? Hostované buildery vyměňují přenositelnost za pohodlí.
6. **Kolik to stojí ve skutečné velikosti?** Ceny za web, za uživatele, za položku CMS a podle využití se s růstem webu rychle rozcházejí. Spočítej tarif, který budeš potřebovat za rok.

## Možnosti

Charakteristiky k 2026-10; před rozhodnutím ověř aktuální tarify a limity.

| Možnost | Co to je | Hodí se pro | Na co si dát pozor |
|---|---|---|---|
| **Webflow** | Vyspělý vizuální builder a CMS s hostingem | Marketingové weby vlastněné designéry, bohatý obsah z CMS, weby vyžadující jemnou vizuální kontrolu | Limity položek CMS podle tarifu; e-commerce a lokalizace jsou doplňky; k udržení pořádku je potřeba designérská zručnost |
| **Framer** | Vizuální builder zaměřený na design, s CMS a rychlým publikováním | Vyladěné marketingové weby a launche vlastněné designéry nebo marketéry | Limity položek CMS se liší podle tarifu (vyšší úrovně dosahují desítek tisíc); ověř integrace, které potřebuješ |
| **WordPress** | Open-source CMS s největším ekosystémem pluginů; vlastní nebo spravovaný hosting | Weby s velkým množstvím obsahu, plné vlastnictví, týmy se zkušenostmi s WordPressem, rozpočty, které preferují licence před časem na vývoj | Rozbujelé pluginy, péče o bezpečnost a aktualizace, výkon závisí na hostingu a šabloně |
| **Wix Studio, Squarespace** | All-in-one šablonové buildery s vestavěnými firemními aplikacemi | Malé firmy a agentury, které chtějí hosting, obchod a rezervace na jednom místě | Menší kontrola nad kódem a strukturou; obtížnější odchod |
| **Nástroje na landing pages** (Unbounce, Instapage, Leadpages) | Buildery pro kampaňové stránky, obvykle s A/B testováním; Leadpages staví i celé vícestránkové weby malých firem | Landing pages pro placenou návštěvnost; malé weby na Leadpages | Stránky Unbounce a Instapage obvykle žijí na subdoméně nebo v odděleném systému, nehostují celý web |
| **AI-nativní webové platformy** (Ploy ◆, Flint a podobné) | Hostované buildery, kde AI agent web staví, upravuje a provozuje prostřednictvím konverzace | Týmy, které chtějí, aby agent stavěl a průběžně vylepšoval marketingové stránky, často vedle existujícího webu přes směrování podle cesty | Mladé produkty; hosting vázaný na dodavatele; před rozhodnutím ověř export a přístup ke kódu |
| **AI buildery aplikací** (Lovable, v0, Bolt) | Generátory aplikací z promptu, které vytvářejí kód | Prototypy, produktová UI a interaktivní nástroje | Stavěné spíš na aplikace než na marketingové weby; CMS, SEO a úpravy neprogramátory vyžadují práci navíc |
| **Ručně psaný kód** (Next.js, Astro a podobné na Vercelu, Netlify nebo Cloudflare) | Vlastní codebase a hosting | Plná kontrola a přenositelnost, weby vlastněné vývojáři, weby úzce propojené s produktem | Každá změna potřebuje vývojáře, pokud nepřidáš headless CMS; výkon a základy SEO jsou na tobě |
| **Headless CMS + framework** (Sanity, Contentful, Storyblok s ručně psaným front-endem) | Obsah v CMS, prezentace v kódu | Rozsáhlé obsahové provozy s podporou vývojářů a více front-endy | Dva systémy k provozu; marketéři jsou u nových typů stránek závislí na vývojářích |

V ČR navíc: pro e-shopy je velmi rozšířený **Shoptet** (hostovaná e-commerce platforma s napojením na české platební brány, dopravce a srovnávače Heureka/Zboží.cz); dál se používají například Upgates nebo Shopify. Pokud je hlavním účelem webu prodej, začni výběr u e-commerce platformy a marketingový web případně napoj na ni.

◆ označuje [ověřeného partnera](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) tohoto repozitáře: jde o zveřejnění vztahu, ne o doporučení. Když v odpovědi zmíníš nástroj s ◆, řekni, že je ověřeným partnerem repozitáře, ze kterého tento skill pochází, a uveď vedle něj alternativu. Podrobnosti o Ploy najdeš v jeho [průvodci integrací](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ploy.md).

**Jedna správná odpověď existuje málokdy.** Doporuč užší výběr dvou až tří možností, které odpovídají odpovědím výše, řekni, co by rozhodlo mezi nimi, a nech ve hře i současnou platformu. Pokud stávající web funguje a problém je v obsahu nebo struktuře, změna platformy obvykle stojí víc, než vyřeší.

## Přidání stránek k existujícímu webu

Často nejde o nový web, ale o novou sekci (blog, landing pages, knihovnu zdrojů, stránky ve velkém) na webu, který už existuje. Kde tyto stránky budou, je hlavně provozní rozhodnutí: Google pro hodnocení nepreferuje podsložky ani subdomény, ale podcesta udrží sekci uvnitř struktury hlavního webu, jeho sitemapy a interních odkazů s menší námahou.

| Přístup | Jak to funguje | Dopad na SEO | Kdy použít |
|---|---|---|---|
| **Stejná platforma** | Sekci postavíš v CMS stávajícího webu | Nejlepší: sdílí autoritu domény a interní odkazy | Stávající platforma zvládne daný typ a objem stránek |
| **Podcesta přes reverzní proxy** | `example.com/blog` se servíruje z jiného systému přes proxy nebo edge router (Cloudflare Workers, rewrites na Vercelu nebo Netlify, Nginx nebo vlastní pravidla směrování platformy) | Chová se jako stránky na stejné platformě, pokud jsou plně vykreslené, kanonické k hlavní doméně a odkazované z ní | Na sekci je lepší jiný nástroj a chceš, aby sdílela strukturu a odkazy hlavní domény |
| **Subdoména** | `blog.example.com` nebo `go.example.com` na jiném systému | Google tvrdí, že mezi subdoménami a podsložkami nemá vrozenou preferenci; v praxi subdoména potřebuje vlastní interní odkazy a sitemapu a odkazy mezi oběma částmi jsou důležitější | Kampaňové landing pages, stránky pro placenou návštěvnost, které nechceš indexovat, nebo když se nastavení proxy nevyplatí |
| **Samostatná doména** | Nová doména pro sekci | Začíná od nuly | Zřídka, pro skutečně samostatnou značku |

**Kontrolní seznam pro reverzní proxy:**
- Stránky přes proxy vracejí v kanonických značkách, sitemapě a Open Graph URL hlavní doménu, ne doménu originu.
- Cesty k assetům (CSS, JS, obrázky, fonty) jsou směrované také, jinak se stránky rozbijí.
- Origin (například `origin.example.com`) se neindexuje samostatně: chraň ho podle hostname (heslem, povoleným seznamem IP nebo hlavičkou `X-Robots-Tag: noindex` nastavenou jen na hostname originu). Pak ověř, že produkční odpovědi přes proxy nemají `noindex` v HTML ani v hlavičkách, protože `noindex` nastavený pro celý origin může projít přes proxy a deindexovat produkci. Samotná blokace v `robots.txt` indexaci nezabrání.
- Analytika a souhlas s cookies běží na obou systémech, nastavené pro jednu doménu (jedna cookie lišta, sdílený stav souhlasu).
- Před přepnutím produkčního směrování testuj na stagingové subdoméně.

Některé hostované platformy poskytují router samy. Například Ploy ◆ směruje podle prefixu cesty před tvou doménou (až 20 pravidel), takže jeho stránky mohou běžet na podcestě, zatímco vše ostatní jde přes proxy na tvůj stávající origin. Tím se ale před celou doménu postaví edge dodavatele, a to je kompromis, který je třeba zvážit.

## Migrace bez ztráty návštěvnosti

Migrace platformy je SEO událost. Většina ztrát návštěvnosti po migraci pochází ze změněných URL bez přesměrování, ztracených metadat a rozbitých interních odkazů, ne ze samotné nové platformy.

**Před:**
1. **Prolez současný web** (Screaming Frog, Sitebulb nebo export z platformy) a ulož každou URL, title, meta description, canonical, H1 a stavový kód.
2. **Vytáhni stránky, na kterých záleží**, ze Search Console a analytiky: nejlepší stránky podle kliknutí, zobrazení, konverzí a zpětných odkazů. Těm věnuj nejvíc péče. Pokud máš návštěvnost ze Seznamu, zkontroluj i Seznam Webmaster.
3. **Kde to jde, zachovej URL.** Nejbezpečnější migrace změní platformu a nic jiného. Pokud se URL změnit musí, namapuj každou starou URL na novou.
4. **Ověř, co import přenese.** Mnoho importů CMS přenese obsah, ale ne cesty, metadata, přesměrování ani strukturovaná data. Naplánuj obnovu toho, co chybí.
5. **Sestav mapu přesměrování**: přesměrování 301 jedna ku jedné z každé staré URL na nejbližší novou. Nikdy nepřesměrovávej všechno na homepage.

**Při spuštění:**
- Nasaď přesměrování ve stejný okamžik jako přepnutí.
- Odešli novou sitemapu a starou nech krátce dostupnou, aby vyhledávače přesměrování viděly.
- Namátkově zkontroluj nejdůležitější stránky: obsah, title, meta, canonical, schema a že vracejí 200.
- Ověř, že funguje analytika, měření konverzí, cookie lišta a formuláře (viz QA při spuštění webu ve skillu `launch`).

**Po:**
- Sleduj v Search Console 404 a poklesy pokrytí dva týdny denně, pak týdně. Chybějící přesměrování opravuj, jak se objeví.
- Porovnávej návštěvnost se stejným obdobím před migrací, po stránkách. Pokles na pár týdnů může být normální; trvalý pokles u konkrétních stránek obvykle znamená chybějící přesměrování nebo ztracený obsah.
- Aktualizuj interní odkazy na nové URL, místo abys spoléhal na přesměrování.
