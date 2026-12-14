# Mezinárodní SEO: checklist auditu, důkazy a zdroje

Kontroly auditu mezinárodního SEO a lokalizace (viz [Checklist auditu](#checklist-auditu)) a podrobné důkazy, o které se opírají, uspořádané podle témat s URL zdrojů a klíčovými citacemi.

## Obsah
- [Hreflang](#hreflang)
- [Kanonizace a i18n](#kanonizace-a-i18n)
- [Mezinárodní sitemapy](#mezinárodní-sitemapy)
- [Struktura URL](#struktura-url)
- [Kvalita obsahu napříč jazykovými verzemi](#kvalita-obsahu-napříč-jazykovými-verzemi)
- [Checklist auditu](#checklist-auditu)

---

## Hreflang

### Způsoby umístění

Google podporuje tři rovnocenné způsoby: HTML `<link>` v `<head>`, HTTP hlavičky `Link` a prvky `<xhtml:link>` v XML sitemapě. Google potvrdil, že žádný způsob nemá přednost před jiným.

Google kombinuje signály z HTML i ze sitemap. Pokud stejný pár jazyk-region ukazuje v různých způsobech na různé URL, Google tento pár zahodí, místo aby hádal.

- [Google Search Central: Localized Versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [SEJ: Google Combines Hreflang Signals](https://www.searchenginejournal.com/google-combines-hreflang-signals-from-html-sitemaps/389219/)

### Požadavek vzájemnosti

Dokumentace Googlu: „Pokud stránka X odkazuje na stránku Y, stránka Y musí odkazovat zpět na stránku X. Jinak mohou být tyto anotace ignorovány nebo nesprávně interpretovány.“

Každá stránka musí v sadě hreflang uvádět i sama sebe (self-referencing). Chybějící odkaz na sebe je nejčastější chyba nalezená v auditech Semrush. Studie 374 756 domén zjistila, že 67 % implementací hreflang mělo problémy.

- [Google Search Central: Localized Versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Semrush: 9 Common Hreflang Errors](https://www.semrush.com/blog/hreflang-errors/)
- [SE Land: 31% of International Websites Contain Hreflang Errors](https://searchengineland.com/study-31-of-international-websites-contain-hreflang-errors-395161)

### x-default

Jde o doporučenou záložní variantu pro uživatele, jejichž jazyk/region neodpovídá žádné variantě, ne o povinnou podmínku platných jazykových anotací. Pokud je záložní varianta užitečná, uveď její absenci jako doporučení k návrhu, místo abys celou implementaci hreflang prohlásil za neplatnou.

Zavedeno v dubnu 2013. Určuje záložní stránku pro uživatele, jejichž jazyk/region neodpovídá žádné deklarované variantě. Může ukazovat na stejnou URL jako jedna z jazykových alternativ. Pokud ji používáš, uváděj ji konzistentně v úplné sadě anotací na každé variantě stránky.

- [Google Blog: x-default hreflang](https://developers.google.com/search/blog/2013/04/x-default-hreflang-for-international-pages)
- [Google Blog: How x-default can help you (2023)](https://developers.google.com/search/blog/2023/05/x-default)

### Kódy jazyků a regionů

Jazyk: ISO 639-1 (2 písmena). Region: ISO 3166-1 Alpha 2 (2 písmena). Formát: `language[-script][-region]`.

Samotný kód regionu uvést nelze. Časté chyby: `en-UK` (správně `en-GB`), `es-419` (není ISO 3166-1). Pro češtinu je správně `cs` nebo `cs-CZ`, ne `cz`. Studie zjistila, že 8,9 % webů používajících hreflang obsahuje neplatné jazykové kódy.

- [Google Search Central: Localized Versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [SE Land: 31% Study](https://searchengineland.com/study-31-of-international-websites-contain-hreflang-errors-395161)

### Hreflang ve velkém měřítku (20+ jazykových verzí)

Při 20 jazykových verzích přidá hreflang v HTML `<head>` zhruba 1,5 KB na stránku bez jakéhokoli přínosu pro uživatele. Hreflang v sitemapě nemá žádný dopad na výkon při běhu. Podřízené prvky `<xhtml:link>` se NEPOČÍTAJÍ do limitu 50 000 URL na sitemapu (počítají se jen prvky `<loc>`).

John Mueller doporučuje zaměřit hreflang na stránky, které dostávají návštěvnost ve špatném jazyce, ne na každou stránku: „U ostatních stránek webu bych to nedělal, protože je to tak složité a těžko spravovatelné.“

- [SERoundtable: Child Elements Don't Count](https://www.seroundtable.com/google-child-elements-dont-count-towards-sitemap-url-limit-34377.html)
- [SERoundtable: Where To Focus Hreflang](https://www.seroundtable.com/using-hreflang-34127.html)
- [Yoast: hreflang Ultimate Guide](https://yoast.com/hreflang-ultimate-guide/)

### Google vs Bing

Bing považuje hreflang za „slabý signál“. Spoléhá na meta tag `content-language`, HTML atribut `lang`, národní domény (ccTLD) a umístění serveru. Yandex podporuje hreflang stejně jako Google.

Pro oba vyhledávače: implementuj hreflang (Google/Yandex) + `<html lang="...">` + `<meta http-equiv="content-language">` (Bing).

U české verze webu ověř indexaci a jazyk i v Seznam.cz, druhém relevantním vyhledávači v ČR: přidej web do Seznam Webmaster, nastav správně `<html lang="cs">` a zkontroluj, že Seznam indexuje českou variantu, ne jinou jazykovou verzi.

- [Digital Ready Marketing: Bing Doesn't Use Hreflang](https://digitalreadymarketing.com/bing-doesnt-use-hreflang-annotation-what-does-it-use/)
- [Yoast: hreflang Ultimate Guide](https://yoast.com/hreflang-ultimate-guide/)

---

## Kanonizace a i18n

### Vybírej kanonické URL podle obsahu a jazyka

Pro samostatné jazykové verze stránek, včetně skutečně přeloženého obsahu, používej kanonický odkaz sám na sebe. Neslučuj překlady v různých jazycích jen proto, že popisují stejný produkt.

U podobných nebo duplicitních regionálních stránek ve **stejném jazyce** Google doporučuje zvolit preferovanou kanonickou URL a používat konzistentní anotace `hreflang`. Například rovnocenný německý obsah na `example.de/` a `example.com/de/` může sdílet preferovanou kanonickou URL; není nutné, aby každá regionální URL byla kanonická sama na sebe. (Typický český případ: stejný obsah pro `cs-CZ` a `cs-SK`.)

- [Google: Handling duplicate multilingual/multi-regional pages](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites#handling-duplicate-pages-with-multilingualmulti-regional-sites)
- [Google: Consolidate Duplicate URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)

### Slaď signály canonical a hreflang

Drž cíle kanonických odkazů a clustery `hreflang` v souladu se zvolenou strategií obsahu a jazyků. `hreflang` označuje lokalizované alternativy; nenutí Google indexovat každou URL samostatně. Kanonické odkazy jsou signály pro výběrový proces Googlu, ne záruka indexace.

Preferovaná kanonická URL musí být URL uvnitř clusteru `hreflang`. Google ignoruje `hreflang` na URL, která je kanonizovaná na jinou.

- [Google: Consolidate Duplicate URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)

### Téměř duplicitní regionální varianty

Mueller (Office Hours 2023): „Pokud je obsah úplně stejný a nedokážeme rozeznat žádný rozdíl, pak kvůli jednoduchosti a uživatelskému zážitku můžeme zobrazit jen jednu verzi, i když je hreflang přítomný.“

Google může identický nebo téměř duplicitní regionální obsah sloučit i přes `hreflang`. Kde je to vhodné, použij výše popsanou strategii preferované kanonické URL pro stejný jazyk; neslibuj, že kanonické odkazy na sebe nebo kosmetické rozdíly udrží každou regionální URL v indexu.

- [International Web Mastery: Same-Language Duplicate Pages](https://internationalwebmastery.com/blog/how-google-handles-canonicalization-of-same-language-duplicate-near-duplicate-pages/)
- [Google: Managing Multi-Regional Sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

### Stránkování napříč jazykovými verzemi

Google: „Nepoužívejte první stránku stránkované sekvence jako kanonickou stránku. Místo toho dejte každé stránce vlastní kanonickou URL.“ Každá stránka stránkování v každé jazykové verzi má kanonický odkaz sama na sebe. `rel="next/prev"` je od března 2019 zastaralé.

- [Google: Pagination Best Practices](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading)

---

## Mezinárodní sitemapy

### Struktura

Každý záznam `<url>` obsahuje alternativy `<xhtml:link>` pro každou jazykovou verzi. Vyžaduje jmenný prostor `xmlns:xhtml="http://www.w3.org/1999/xhtml"`.

Sitemapy děl podle typu obsahu, ne podle jazykové verze. Dělení podle jazyka vytváří problémy s údržbou, protože každá jazyková sitemapa musí odkazovat na všechny ostatní (požadavek vzájemnosti).

- [Google Search Central: Localized Versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Lumar: How Google Handles Hreflang](https://www.lumar.io/office-hours/hreflang/)

### Limity velikosti

50 000 URL / 50 MB nekomprimovaných na sitemapu. Do limitu 50 000 se počítají jen prvky `<loc>`. S 20 alternativami hreflang na záznam se ale úzkým hrdlem stává limit velikosti souboru 50 MB. Při plném hreflang počítej s 2 000–5 000 URL na sitemapu.

- [Google: Build and Submit a Sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- [SERoundtable: Sitemap 50,000 Limit](https://www.seroundtable.com/google-sitemap-50-000-limit-based-on-location-urls-not-alternative-urls-33843.html)

### Odeslání

Index sitemap odešli v Search Console A uveď ho v robots.txt. Jednotlivé podřízené sitemapy lze odeslat samostatně kvůli reportingu po sitemapách. Pro Seznam.cz sitemapu přidej v Seznam Webmaster.

- [Google: Build and Submit a Sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)

### Úskalí v Next.js

`alternates.languages` v Next.js automaticky NEZAHRNUJE `<xhtml:link>` odkazující na URL v `<loc>`. Vlastní jazyk URL z `<loc>` musíš do objektu `languages` uvést explicitně.

- [Next.js Docs: sitemap.xml](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap)

---

## Struktura URL

### Srovnání strategií

Google zachází s podadresáři a subdoménami rovnocenně. Mueller: „Z našeho pohledu... subdomény a podadresáře jsou v podstatě rovnocenné.“

Parametry URL (`?lang=en`) jsou podle dokumentace Googlu výslovně „nedoporučené“.

- [Google: Managing Multi-Regional Sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

### Výchozí jazyk

Mueller doporučuje: nastav `/` jako x-default a každý jazyk dej do vlastního prefixu. Bez označení `/` jako x-default „to pro Google může vypadat, že `/` je samostatná stránka oddělená od ostatních“.

- [Google Blog: x-default](https://developers.google.com/search/blog/2023/05/x-default)
- [Google Blog: Creating the Right Homepage](https://developers.google.com/search/blog/2014/05/creating-right-homepage-for-your)

### Vyjednávání obsahu / přesměrování podle IP

Google důrazně nedoporučuje stránky přizpůsobující se jazyku/regionu. Googlebot crawluje z amerických IP adres a neposílá hlavičky Accept-Language. Jsou nutné samostatné URL + hreflang.

- [Google: Locale-Adaptive Pages](https://developers.google.com/search/docs/specialty/international/locale-adaptive-pages)

### Konzistence koncového lomítka

Mueller: koncové lomítko je „podstatnou částí URL a jeho přítomnost nebo absence URL mění“. Zvol jeden formát pro všechny jazykové cesty, interní odkazy, kanonické odkazy, hreflang a sitemapy.

Mueller (2025): „Konzistence je největší faktor technického SEO.“

- [SERoundtable: Consistency Is The Biggest Technical SEO Factor](https://www.seroundtable.com/google-consistency-seo-40427.html)

### Geotargeting v Search Console

Přehled Mezinárodní cílení je zrušený. Google nyní spoléhá výhradně na hreflang, analýzu jazyka obsahu a vzorce odkazů. Pro reporting po jazykových verzích můžeš přidat služby pro jednotlivé podadresáře.

- [Google Support: International Targeting Deprecated](https://support.google.com/webmasters/answer/12474899?hl=en)

### Jazykové režimy frameworků

Používej `localePrefix: 'always'` (next-intl) nebo ekvivalent. Nikdy neskrývej jazyk v URL, protože Google potřebuje pro každý jazyk unikátní URL. Režim `'never'` alternativní odkazy úplně vypne.

- [next-intl: Routing Configuration](https://next-intl.dev/docs/routing/configuration)
- [Next.js Discussion #18419](https://github.com/vercel/next.js/discussions/18419)

---

## Kvalita obsahu napříč jazykovými verzemi

### Automaticky přeložený obsah (postoj v roce 2025)

Google v polovině roku 2025 odstranil dlouholeté doporučení proti automaticky přeloženému obsahu. Současný postoj: „Naše zásady striktně nedefinují obsah přeložený pomocí AI jako spam.“ Zásady proti zneužívání škálovaného obsahu zmiňují překlad jako možný prostředek, ale nezakazují ho.

Reddit s vědomím Googlu škáloval AI překlady do více než 35 jazyků. Klíčovým rozdílem je záměr a kvalita, ne metoda.

- [Google Spam Policies](https://developers.google.com/search/docs/essentials/spam-policies)
- [Glenn Gabe: Auto-Translating Content](https://www.gsqi.com/marketing-blog/auto-translating-content-google-scaled-content-abuse/)
- [SE Land: Reddit AI Translations](https://searchengineland.com/google-comments-on-reddits-use-of-ai-to-translate-its-pages-456908)

### Tenké jazykové verze stránek

Google: „Lokalizované verze stránky se považují za duplicity pouze tehdy, když hlavní obsah stránky zůstane nepřeložený.“ Stránky, kde je přeložená jen šablona, se seskupí jako duplicity.

NEPOUŽÍVEJ noindex pro nechtěné jazykové verze (plýtvá crawl budgetem). Nekanonizuj samostatné překlady na jiný jazyk jen proto, abys skryl tenký obsah. Nejlepší přístup: nevytvářej jazykové verze, které nedokážeš udělat skutečně užitečné.

- [Google: Localized Versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Google: Crawl Budget Management](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)

### Dopad systému Helpful Content

Od března 2024 sloučen do hlavního řazení. Signál pro celý web: „jakýkoli obsah, nejen neužitečný, na webech, u nichž bylo zjištěno, že mají celkově relativně velké množství neužitečného obsahu, má menší šanci uspět ve vyhledávání.“

Nekvalitní přeložené stránky mohou stáhnout dolů celý web. To je nejsilnější argument proti vytváření jazykových verzí, které nejsou skutečně užitečné.

- [Google Blog: Helpful Content Update](https://developers.google.com/search/blog/2022/08/helpful-content-update)
- [Amsive: What Changed in 2024](https://www.amsive.com/insights/seo/googles-helpful-content-update-ranking-system-what-happened-and-what-changed-in-2024/)

### Částečný překlad

Google: „Překlad pouze šablonového textu stránek při ponechání většiny obsahu v jediném jazyce... může vytvořit špatný uživatelský zážitek.“ Google určuje jazyk stránky podle viditelného obsahu (ne podle atributu lang).

Pokud vytváříš jazykovou verzi, přelož VEŠKERÝ obsah stránky. Nepřeložená metadata (title, description) ve špatném jazyce snižují CTR.

- [Google: Managing Multi-Regional Sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

### Crawl budget

Je to problém jen u 1 mil.+ stránek nebo 10 000+ stránek měněných denně. Alternativní URL (cíle hreflang) ale crawl budget spotřebovávají. Nefunkční odkazy hreflang plýtvají budgetem A znehodnocují signály.

- [Google: Crawl Budget Management](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)
- [Google Blog: Crawl Budget](https://developers.google.com/search/blog/2017/01/what-crawl-budget-means-for-googlebot)

### Signály specifické pro jazykovou verzi

Google určuje publikum podle: „místních adres a telefonních čísel na stránkách, použití místního jazyka a měny, odkazů z jiných místních webů nebo signálů z vašeho Business Profile.“

- [Google: Managing Multi-Regional Sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

---

## Checklist auditu

Kontroly, které při auditu provedeš. Důkazy a zdroje ke každé z nich jsou v sekcích výše.

### Hreflang

Tři rovnocenné způsoby umístění: HTML `<link>` v `<head>`, HTTP hlavičky `Link`, `<xhtml:link>` v XML sitemapě. Pokud používáš více způsobů, musí se shodovat – konfliktní signály způsobí, že Google daný pár zahodí. U 10+ jazykových verzí dej přednost sitemapě (žádná váha stránky, žádné náklady na požadavek).

**Zkontroluj:**
- Odkaz sám na sebe na každé stránce (stránka musí uvádět sama sebe v sadě hreflang)
- Vzájemné odkazy (pokud A ukazuje na B, B musí ukazovat zpět na A – jinak se ignorují oba)
- Platné kódy: jazyk ISO 639-1 + volitelně region ISO 3166-1 Alpha 2 (např. `cs`, `cs-CZ`, `en-GB` – nikdy `en-UK` ani `cz`)
- Zvaž `x-default` pro uživatele s neodpovídajícím jazykem/regionem, mířící na vhodnou záložní stránku; je doporučený, ne povinný pro platnost ostatních anotací.
- Všechny cílové URL vracejí 200, jsou indexovatelné a odpovídají své kanonické URL
- Žádné duplicitní kódy jazyk-region mířící na různé URL

**Časté chyby:** chybějící odkazy na sebe. Chybějící zpětný tag / jednosměrné odkazy. Neplatné kódy jako `en-UK` (použij `en-GB`). Nekanonické, 404 nebo blokované cíle. Konfliktní anotace v HTML a sitemapě. Uveď dotčené URL a vztahy; neusuzuj, že jedna rozbitá anotace znehodnotí všechny ostatní vzájemné páry. Google dokáže platné obousměrné vztahy dál zpracovat. Viz [doporučení Googlu k lokalizovaným stránkám](https://developers.google.com/search/docs/specialty/international/localized-versions#guidelines-for-all-methods).

**Ve velkém měřítku:** podřízené prvky `<xhtml:link>` se nepočítají do limitu 50 000 URL na sitemapu, ale úzkým hrdlem se stává limit velikosti souboru 50 MB (při plném hreflang počítej s 2 000–5 000 URL na soubor). Zaměř hreflang na stránky, které dostávají návštěvnost ve špatném jazyce – na každé stránce není nutný. Pro Bing: doplň `<html lang>` a `<meta http-equiv="content-language">` (Bing bere hreflang jako slabý signál).

### Kanonizace u vícejazyčných webů

- Každá jazyková verze stránky musí být kanonická sama na sebe (např. `/ar/page` má canonical na `/ar/page`)
- Nikdy nedávej canonical napříč jazyky (z francouzštiny na angličtinu) – nekanonickou jazykovou verzi to úplně potlačí
- Kanonická URL musí být v sadě hreflang – pokud není, celý hreflang se ignoruje
- Při konfliktu má canonical přednost před hreflang
- Protokol/doména musí být konzistentní v canonical, hreflang i sitemapě (`https` + stejná varianta domény)
- Stránkované jazykové verze: kanonický odkaz sám na sebe pro každou stránku (nikdy canonical ze stránky 2+ na stránku 1)

**Časté chyby:** všechny jazykové verze mají canonical na angličtinu (zabíjí indexaci), kanonická URL není v sadě hreflang (tiše ignorováno), nesoulad protokolu mezi canonical a hreflang, CMS nastavuje canonical hlubokých stránek na domovskou stránku.

### Mezinárodní sitemapy

**Zkontroluj:**
- Jmenný prostor `xmlns:xhtml` na `<urlset>`, každý `<url>` obsahuje `<xhtml:link>` pro všechny jazykové verze včetně sebe
- Pokud je potřeba záložní varianta, uveď vhodnou alternativu `x-default`; všechny URL absolutní (celý protokol + doména)
- Index sitemap v Search Console a v robots.txt; děl podle typu obsahu, ne podle jazykové verze

**Úskalí v Next.js:** `alternates.languages` automaticky NEZAHRNUJE `<xhtml:link>` odkazující na URL v `<loc>` – aktuální jazyk musíš přidat explicitně.

### Struktura URL jazykových verzí

**Doporučeno:** podadresáře (`/en/`, `/ar/`). **Přijatelné:** subdomény nebo národní domény (ccTLD). **Nedoporučeno:** parametry URL (`?lang=en`).

**Zkontroluj:**
- Konzistentní strategii jazykových prefixů; prefix u všech jazykových verzí (skrytí jazyka v URL brání Googlu rozlišit verze)
- Kořenová URL je ošetřená jako `x-default` s přesměrováním, nebo servíruje obsah výchozího jazyka
- Žádné vyjednávání obsahu podle IP/Accept-Language (Googlebot: americké IP, bez hlavičky Accept-Language)
- Konzistence koncového lomítka a velikosti písmen v jazykových cestách, canonical, hreflang a sitemapách
- Přesměrování 301 z nekanonického formátu na kanonický

**Poznámka:** přehled Mezinárodní cílení v Search Console je zrušený. Geotargeting stojí na hreflang, signálech obsahu a vzorcích odkazů.

### Kvalita obsahu napříč jazykovými verzemi

**Kvalita překladu:**
- Obsah přeložený AI není sám o sobě spam (postoj Googlu z roku 2025), ale škálované nekvalitní překlady mohou spustit zásady proti zneužívání škálovaného obsahu
- Google určuje jazyk podle viditelného obsahu – přelož VEŠKERÝ obsah stránky (title, description, nadpisy, text), ne jen šablonu
- Překlad jen šablony/navigace při ponechání hlavního obsahu v původním jazyce vytváří duplicity

**Tenké jazykové verze:**
- Systém Helpful Content působí na celý web – mnoho tenkých jazykových verzí může potlačit pozice i silných stránek
- Tenké jazykové verze neoznačuj noindex (plýtvá crawl budgetem) a nedávej canonical napříč jazyky (koliduje s hreflang)
- Nejlepší přístup: nevytvářej jazykové verze, které nedokážeš udělat skutečně užitečné

**Zkontroluj:**
- Všechny jazykové verze mají plně přeložený hlavní obsah (ne jen prvky rozhraní)
- Žádný téměř identický obsah napříč jazyky („Duplicitní, Google zvolil jinou kanonickou stránku“ v GSC)
- Hreflang jen pro jazykové verze se skutečným obsahem a poptávkou ve vyhledávání
- Lokalizované signály: měna, formát telefonu, adresy, kde je to relevantní
- Nefunkční odkazy hreflang (404, přesměrování) plýtvají crawl budgetem A znehodnocují clustery hreflang
