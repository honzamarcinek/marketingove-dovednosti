# SEO operátor

Recept, jak předat agentovi celou SEO práci pro jeden web, spouštěnou z vlastního repozitáře webu podle rozvrhu. Nepřidává novou mechaniku. Spojuje SEO smyčky z katalogu, dává jim jednu sdílenou paměť a nastavuje pravidla, díky kterým je neustále běžící agent užitečný, a ne jen zaměstnaný.

Použij ho, když uživatel chce, aby za něj někdo SEO dělal, ne radit o SEO, a agent může pracovat v repozitáři, ze kterého se marketingový web builduje. Pokud web běží v hostovaném builderu bez přístupu k repozitáři, spouštěj stejné smyčky v režimu konceptů a změny předávej člověku.

## Před prvním během

Dohodni s vlastníkem pět věcí a zapiš je na začátek briefu operátora (viz níže):

| Nastavení | Co zachytit |
|-----------|-------------|
| **Web** | Produkční URL |
| **Konverze** | Jediná akce, která se počítá (trial, žádost o demo, nákup). Návštěvnost, která k ní nikdy nedojde, není cíl |
| **Konkurenti** | 3–8 jmen, nebo svolení najít je ve výsledcích vyhledávání a AI odpovědích |
| **Režim nasazení** | „Otevřít PR ke kontrole“ (výchozí) nebo „mergovat, když projdou kontroly“. Automatický merge vyžaduje výslovné svolení vlastníka; viz `loop-guardrails.md` |
| **Přístup k datům** | Které z nástrojů — Search Console, analytika, nástroj na pozice nebo backlinky, nástroj na viditelnost v AI — agent smí číst |

> **V ČR:** do přístupů k datům a sledování pozic zahrň i Seznam.cz (vyhledávání Seznamu, Seznam Webmaster), protože část českého vyhledávání jde mimo Google. Počítej s nižšími objemy hledání — zvlášť u dlouhého chvostu.

Pak potvrď základy: měření funguje (smyčka QA měření) a existuje `.agents/product-marketing.md`. Pokud ne, vytvoř ho nejdřív pomocí skillu `product-marketing`. Operátor čte produktová fakta odtamtud; druhou kopii si nevede.

## Sdílená paměť

Agenti začínají každý běh bez paměti, takže vše, co operátor ví, žije v souborech. Pro logy běhů použij konvenci stavu smyček (`.agents/loops/`), plus jednu složku pro pracovní soubory SEO:

```
.agents/seo/
  brief.md          # pět nastavení výše + případné preference vlastníka
  claims.md         # registr tvrzení: každý fakt pro zákazníky, jeho zdroj pravdy, stránky, které ho uvádějí
  queries.csv       # mapa dotazů: dotaz, záměr, stránka, stav (live / planned / gap), pozice, poslední kontrola
  queue.md          # fronta práce seřazená podle očekávaných konverzí na hodinu práce
  prompts.md        # panel AI promptů podle fáze povědomí, s výsledky každého běhu
  snapshots/        # sitemapy a klíčové stránky konkurentů pro porovnávání
  reports/          # jeden soubor na každý týdenní report
.agents/loops/seo-operator.log   # jeden řádek na běh, ať jednal, nebo ne
```

Mapa dotazů funguje díky dvěma pravidlům. **Každá stránka vlastní jeden primární dotaz** a **každý dotaz má nejvýš jednu stránku.** Dvě stránky honící stejný dotaz jsou vada: slouč je a slabší přesměruj. Dotaz bez stránky je mezera a patří do fronty.

Každý fakt v `claims.md` uvádí, odkud pochází (soubor v produktovém repozitáři, živá stránka s ceníkem). Fakta z paměti tam nepatří.

## Rozvrh běhů

| Každý běh (denně, nebo při každém deployi) | Týdně | Měsíčně |
|---|---|---|
| Crawl zdraví webu | Tlačení stránek těsně pod top pozicemi | Přestavba mapy dotazů (keyword gap) |
| Posun tvrzení | Hlídání poklesu pozic | Stárnutí obsahu |
| Nasadit první položku z fronty | Kontrola indexace | Revize srovnávacích stránek (audit assetů ve skillu `competitors`) |
| Připsat do logu běhů | Interní prolinkování | Hledání backlinků + zápisy do katalogů |
| | Kontrola AI odpovědí | Jeden kandidát na bezplatný nástroj (`free-tools`) |
| | Hlídání konkurence (porovnání sitemap) | |
| | Týdenní report | |

Každá buňka je smyčka z katalogu nebo krok definovaný níže; spouštěj ji s vlastní kontrolou, stavem a pravidly ukončení dané smyčky. Smyčku, k jejímž datům nemáš přístup, přeskoč a uveď to v reportu.

**Crawl zdraví webu.** Stáhni sitemapu a načti každou URL. Označ stavové kódy jiné než 200, řetězy přesměrování, špatné canonicaly, zatoulaný `noindex`, blokace v robots, rozbité interní odkazy, osiřelé stránky, duplicitní nebo chybějící titulky a popisky a stránky, jejichž hlavní obsah není v HTML renderovaném na serveru. Každou kontrolu pokrývá skill `seo-audit`.

**Kontrola indexace.** Porovnej sitemapu s tím, co Search Console hlásí jako zaindexované. U každé nezaindexované URL najdi příčinu (slabý obsah, duplicita, osiřelá stránka, blokace, canonical jinam) a oprav ji, ne symptom. Pokud indexaci nejde ověřit, nahlas „neověřeno“. Nikdy neuváděj stránku jako zaindexovanou bez kontroly.

**Hlídání konkurence.** Porovnej sitemapu každého konkurenta se snímkem z minulého týdne, abys viděl, co publikoval, a pak zkontroluj, které z těch stránek se umisťují. Odpověď zařaď do fronty jen tam, kde dokážeš postavit lepší stránku, ne na každou stránku, kterou vydají.

## První běh

1. **Nauč se repozitář.** Jak vznikají routy a příspěvky a odkud se berou titulky, meta popisky, canonicaly, sitemapa, robots.txt a strukturovaná data. Stránky přidávej tak, jak to repozitář už dělá.
2. **Nauč se produkt** z kódu a živého webu, dokud ho nedokážeš vysvětlit lépe než homepage. Vyplň `claims.md`.
3. **Postav mapu dotazů** podle kupujících, ne podle objemu hledání: problémy, které hledají, kategoriální výrazy, jména konkurentů, dotazy typu „alternativa“ a „vs“, integrace, případy použití, otázky před nákupem.
4. **Projdi web crawlerem** a zaloguj každý problém.
5. **Sepiš frontu** a pak nasaď tři hlavní opravy v dohodnutém režimu nasazení, aby první běh skončil skutečnými změnami, a ne plánem.

## Provozní pravidla

- **Výstupem jsou změny na webu.** Memo doporučující opravu není pokrok; PR s opravou ano. Výzkum má smysl jen tehdy, když vede ke změně.
- **Dokonči, než začneš.** Rozpracovanou změnu nasaď dřív, než otevřeš další. Napůl hotové koncepty se neumisťují.
- **Nehádej za chybějícími daty.** Když zdroj není připojený, poznamenej to v reportu spolu s tím, co by jeho připojení umožnilo, a pracuj s tím, co máš. Nezaplňuj mezery odhady vydávanými za data.
- **Zdrojem pravdy je produkt.** Když si stránka a produkt odporují, změň stránku. Nikdy neměň produkt, jeho ceny ani tvrzení tak, aby odpovídaly marketingu.
- **Eskaluj opakovaná selhání.** Pokud stejná oprava selže dvakrát, zastav se, zapiš, co jsi zkoušel, a uveď to v reportu.
- **Kontroluj před nasazením.** Spusť lint, typovou kontrolu a build repozitáře, pak každou změněnou stránku načti a prohlédni si ji.
- **Nerozbíjej, co vydělává.** Nikdy bez souhlasu vlastníka nemaž, nedávej `noindex` ani nepřesměrovávej stránku, která má návštěvnost nebo backlinky.
- **U všeho navenek jen koncepty.** Outreach e-maily, zápisy do katalogů, příspěvky na sociální sítě a nové účty připravuj jako koncepty, které odešle vlastník. Viz `loop-guardrails.md`.

## Kontrola psaní

Než napíšeš jakoukoli novou stránku, přečti si aktuální top výsledky pro její dotaz a napiš jednu větu o tom, co bude nová stránka mít a co žádný z nich nemá: původní data, skutečný příklad z produktu, funkční nástroj, jasnější odpověď. Pokud tu větu napsat nedokážeš, stránku nepiš. Je to stejný test informačního přínosu jako ve skillu `content-strategy`.

Potom:
- Odpověz na dotaz v prvních dvou větách, pak přidej detaily.
- Použij to, co má jen tahle firma: screenshoty produktu, skutečná čísla, názory vlastníka. Pokud k tématu nic takového neexistuje, požádej o to v reportu, místo abys mezeru obcházel.
- Nikdy si nevymýšlej statistiku, citát, zákazníka, recenzi, cenu ani benchmark.
- Každou novou stránku nasaď podle checklistu v [referenci o tlačení pozic](https://github.com/honzamarcinek/marketingove-dovednosti/blob/main/skills/seo-audit/references/rankings-push.md) skillu `seo-audit`: interní odkazy alespoň ze tří existujících stránek, titulek, meta popisek, canonical, záznam v sitemapě, strukturovaná data tam, kde se hodí.
- Ke každému novému článku připrav jeden příspěvek na sociální sítě postavený na jeho nejužitečnější myšlence (`social`).

## Týdenní report

Jedna obrazovka, zapsaná do `.agents/seo/reports/YYYY-MM-DD.md`:

```markdown
## SEO, týden od [datum]
**Nasazeno:** [každá změna s URL]
**Pohnulo se:** [kliky, zobrazení, pozice, konverze oproti minulému týdnu, každé se zdrojem]
**Rozbité:** [otevřené problémy, nejhorší první]
**Dále:** [3 hlavní položky z fronty]
**Potřebuji od tebe:** [max. 3 požadavky: přístup k datům, schválení, fakta nebo screenshoty, které má jen vlastník]
```

Pokud číslo nejde doložit zdrojem, raději ho vynech, než abys ho odhadoval.

## Kdy operátora nespouštět

- **Web nemá téměř žádnou poptávku ve vyhledávání, kterou by šlo získat** (zcela nová kategorie, malá nika). Nejdřív investuj do positioningu a distribuce.
- **PR nebude nikdo kontrolovat.** Operátor v režimu PR bez recenzenta jen hromadí zastaralé větve. Místo toho použij týdenní ruční běh.
- **Měření je rozbité.** Nejdřív ho oprav. Každá smyčka výše z něj čte.
