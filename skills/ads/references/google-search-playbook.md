# Google Search playbook (B2B)

Provozní pravidla pro Google Ads postavená na záměru: kam investovat nejdřív, jak strukturovat účet, kdy uvolnit typy shody a jak udržet chytré nabídky zaměřené na tržby místo nekvalitních formulářů. Mechaniku generování RSA viz [rsa-output-spec.md](rsa-output-spec.md).

**Sklik (Seznam.cz):** Na českém trhu stejná logika platí i pro Sklik — žebříček záměru, oddělené rozpočty pro brand/non-brand/konkurenci, vylučující slova a týdenní práce s vyhledávacími dotazy. Sklik má menší objemy dat, takže automatické strategie nabídek se učí pomaleji a ruční řízení vydrží déle. Klíčová slova a vylučující seznamy převeď z Google Ads, ale typy shody a dostupná nastavení si ověř v aktuální nápovědě Skliku; nepředpokládej shodu 1:1.

## Obsah

- Žebříček záměru
- Brandové nabídky (a test pozastavení)
- Nejdřív zachytit, pak vytvářet
- Struktura účtu
- Klíčová slova a typy shody
- Vylučující klíčová slova
- Týdenní rituál s vyhledávacími dotazy
- Nabídky podle objemu konverzí
- Offline konverze
- Skóre kvality a landing pages
- PMax pro B2B
- Benchmarky a týdenní scorecard

## Žebříček záměru

Útrata se otevírá příčku po příčce — každá úroveň se odemkne až poté, co ta pod ní prokáže, že konvertuje na *pipeline*:

1. **Brand** — „chtějí vás“ (název značky, značka + ceník/přihlášení). Nejlevnější kliky, nejvyšší konverze. Vždy zapnuto.
2. **Non-brand s vysokým záměrem** — připraveni koupit („software na cold e-maily“, „nejlepší CRM pro agentury“). Centrum zisku; tady je většina rozpočtu.
3. **Konkurence** — hodnotí alternativy („[konkurent] alternativa/vs“). Vyšší CPC, nižší konverzní poměr; spouštěj selektivně s vyhrazenými srovnávacími stránkami.
4. **Vědí o problému** — mají problém, ale nenakupují („jak škálovat outbound“). Delší návratnost; až když fungují úrovně 1–2.
5. **Demand-gen/povědomí** — široké cílení, Display, YouTube. Naposled, jen s volným rozpočtem.

**Nepřeskakuj příčky.** Široká útrata bez důkazu z vysokého záměru je přesně to, jak B2B účty spálí rozpočty, aniž by v CRM cokoli přibylo.

## Brandové nabídky (a test pozastavení)

Na brand nabízej ve výchozím stavu — pokud ne, udělá to konkurence a zaplatíš ztracenými obchody místo kliků. Výjimka: pokud jsi jediný inzerent a organika ovládá celou SERP, otestuj pozastavení brandu a sleduj **celkové brandové konverze (placené + organické)**, ne jen placené. Pokud celek drží, kanibalizoval jsi sám sebe; pokud klesne, zapni to zpět. Brandový rozpočet zastropuj — obvykle nepotřebuje moc a sdílené rozpočty nechají brand sníst všechno (viz níže).

## Nejdřív zachytit, pak vytvářet

Vyhledávání **sklízí existující poptávku**; vytvořit ji neumí. Pokud má tvoje kategorie téměř nulový objem hledání, řekni to a dej rozpočet výš proti proudu (LinkedIn/Meta/YouTube), místo abys tlačil klíčová slova, která nikdo nepíše. Poptávka vzniká na sociálních sítích; ve vyhledávání ji chytáš, když přistává. V ČR jsou objemy hledání u B2B niche výrazů často velmi nízké — počítej s tím už při plánování.

## Struktura účtu

Minimální životaschopné rozdělení — každé s **nezávislým rozpočtem**:

- **Brand** (vlastní rozpočet — nikdy sdílený)
- **Non-brand s vysokým záměrem** (jedna kampaň, tematické reklamní sestavy podle řešení)
- **Konkurence** (vlastní rozpočet a sdělení — ekonomika CPC/konverzního poměru je jiná)
- **Remarketing** (odděleně od Search)

Proč nezávislé rozpočty: ve sdíleném rozpočtu nejlevnější a nejlépe konvertující kampaň (vždy brand) vyhladoví ty, ze kterých data opravdu potřebuješ. Účet vypadá na papíře ziskově a všude, kde na tom záleží, je slepý.

- **Tematické reklamní sestavy, ne SKAG:** 5–15 úzce příbuzných klíčových slov se stejným záměrem, na které odpovídá jeden slib. Pokud dvě klíčová slova potřebují různé landing pages nebo hodnotové nabídky, sestavu rozděl. 2–3 RSA na reklamní sestavu.
- **Pravidlo konsolidace:** kampaň, která nedosáhne ~15–30 konverzí měsíčně, neuživí chytré nabídky — sluč ji. V nízkoobjemovém B2B poráží méně lépe živených kampaní propracované struktury. Na českém trhu to platí dvojnásob.
- **Výchozí nastavení, která přepni u každé nové kampaně ve Vyhledávání:** VYPNI vyhledávací partnery a Obsahovou síť, dokud se neosvědčí; cílení na lokalitu nastav na **„Přítomnost“** (lidé fyzicky v cílové oblasti — výchozí „přítomnost nebo zájem“ zobrazuje i lidem, kteří se o oblast jen zajímají); pamatuj, že cílení na jazyk se řídí jazykem rozhraní Googlu uživatele, ne jazykem dotazu.
- **Nekonkuruj sám sobě:** stejné klíčové slovo se stejným typem shody ve více reklamních sestavách tříští data a přihazuje proti vlastnímu účtu. Pomocí vylučujících slov směruj každý dotaz právě do jednoho domova.

## Klíčová slova a typy shody

Klíčová slova čerpej z toho, jak **kupující popisují problém** (jazyk z obchodních hovorů, vlastní report vyhledávacích dotazů, copy reklam konkurence) — ne z toho, jak produkt popisuješ ty. Klíčové slovo s 50 hledáními měsíčně a jasným záměrem poráží slovo s 5 000 a smíšeným záměrem. Každé klíčové slovo označ úrovní záměru. V češtině počítej se skloňováním a variantami bez diakritiky — lidé často píšou „ucetni software“ místo „účetní software“.

**Postup typů shody — v tomto pořadí:**

1. Výrazy s vysokým záměrem začni na **frázové + přesné shodě** (přesná shoda stále zahrnuje blízké varianty; frázová je tahoun B2B), s ručním CPC nebo Maximalizací konverzí, dokud je objem nízký.
2. Každý týden těž report vyhledávacích dotazů (rituál níže).
3. **Volnou shodu zaváděj až poté**, co: kampaň má 30+ konverzí měsíčně, A běží chytré nabídky, A máš těsný seznam vylučujících slov. Volná shoda bez všech tří je dar Googlu.

**AI Max for Search** podléhá stejné bráně. Páruje vyhledávání nad rámec tvého seznamu klíčových slov, umí přepsat text reklamy podle dotazu a může poslat kliky na jinou stránku tvého webu (rozšíření finální URL). Je stavěný na delší, konkrétnější otázky, které dnes kupující píšou, ale v B2B může kupujícího poslat i na stránku kariéry nebo blogový článek. Pokud ho testuješ: vyluč URL, které nemají dostávat návštěvnost z reklam, v týdenním rituálu kontroluj vyhledávací dotazy a landing pages, které vybral, a porovnávej s kampaní bez něj.

## Vylučující klíčová slova

Startovní seznamy, které použij už při stavbě:

- **Univerzální balast:** free, cheap, jobs, salary, hiring, career, intern, student, course, tutorial, training, certification, pdf, template, reddit, wiki, login (kromě brandových kampaní); v češtině obdobně: zdarma, levně, práce, plat, nabídka práce, brigáda, kariéra, stáž, student, kurz, návod, školení, certifikace, pdf, šablona, wiki, přihlášení
- **Výzkumný záměr:** „what is“, „how to“, „examples“, „meaning“, „definition“ / „co je“, „jak na“, „příklady“, „význam“, „definice“
- **Kolize kategorií:** výrazy, které tvoje kategorie sdílí s nesouvisející (prodáváš sales engagement? vyluč „employee engagement“)
- **Vlastní značka jako vylučující slovo v non-brand kampaních** — pošle brandovou návštěvnost do brandové kampaně, kam patří

**Záludnost mechaniky typů shody:** vylučující volná shoda vyžaduje přítomnost VŠECH svých slov (v libovolném pořadí) — vylučující volná shoda „free trial“ **neblokuje** samotné „free“. Vylučující frázová shoda blokuje fráze ve stejném pořadí; vylučující přesná shoda blokuje jen přesně ten dotaz. Většina nechtěného nadměrného i nedostatečného blokování pramení právě z tohohle.

**Nepřeháněj vylučování:** každé vylučující slovo zužuje dosah a při B2B objemech se to rychle sčítá. Vylučuj jasně špatné, ne jen nejisté — dvojznačný výraz si zaslouží víc dat, než ho odstřihneš.

## Týdenní rituál s vyhledávacími dotazy

Jednou týdně pro každou kampaň, tři průchody:

1. **Plýtvání:** dotazy s útratou (3+ kliky) a nulou konverzí → vyluč ty nerelevantní.
2. **Vítězové:** konvertující vyhledávací dotazy, které zatím nejsou klíčovými slovy → přidej je jako přesnou/frázovou shodu do správné sestavy.
3. **Drift:** volné/frázové shody, které tahají příbuzné, ale špatné významy → zpřísni typ shody nebo drift vyluč.

## Nabídky podle objemu konverzí

| Konverze měsíčně (kampaň) | Strategie |
|---|---|
| 0–15 | Ruční CPC nebo Maximalizace konverzí (bez cíle) |
| 15–30 | Maximalizace konverzí |
| 30+ stabilně | Cílová CPA — nastav na úroveň skutečnosti za posledních 30 dní nebo mírně nad ni |
| Zpět proudí skutečné hodnoty tržeb | Cílová ROAS |

Orientační pravidla: chytré nabídky potřebují k učení ~30 konverzí za 30 dní na kampaň. tCPA nastav blízko skutečnosti — agresivně nízký cíl přiškrtí doručování (Google prostě přestane přihazovat). Cíle posouvej **po krocích ±10–15 % a čekej 1–2 týdny**; každá změna restartuje učení, takže v okně učení panicky neupravuj. Mechanika rozpočtu: kampaně mohou za den utratit až **2× denní rozpočet** (Google vyrovnává měsíčně — jednodenní přečerpání je normální); kampaň omezená rozpočtem, která konvertuje, po navýšení rozpočtu často CPA *sníží*, protože omezené chytré nabídky podávají horší výkon.

## Offline konverze

Tah s největším dopadem v B2B účtu Google: **importuj výsledky z CRM** (SQL, příležitost, uzavřeno-vyhráno) zpět do Googlu přes GCLID + import offline konverzí nebo nativní integraci CRM, se skutečnými hodnotami obchodů. Do té doby chytré nabídky optimalizují na formuláře a nakupují balast (viz past optimalizace na kvalitu v [b2b-paid-playbook.md](b2b-paid-playbook.md)). B2B kliky se uzavírají za 60–180 dní — počty konverzí v platformě samy o sobě pravdu nikdy neřeknou. Měsíčně slaďuj s CRM; CRM vyhrává.

## Skóre kvality a landing pages

QS (1–10, na klíčové slovo) = očekávaná CTR + relevance reklamy + dojem ze vstupní stránky. Nízké QS znamená platit víc za stejnou pozici — **nejdřív oprav slabou složku, až pak zvyšuj nabídku.** Pravidla landing page, která QS hýbou: soulad sdělení (titulek stránky opakuje slib reklamy a dotaz — žádná obecná homepage); jedna úloha a jedno CTA na stránku; rychlost; důkaz nad ohybem. **Délka formuláře je brána záměru:** krátké formuláře kupují objem za nižší kvalitu, delší kvalifikační formuláře méně a lepších — přizpůsob to tomu, co posíláš zpět jako konverzní událost.

## PMax pro B2B

Pořadí hodnoty: **brandové Search > non-brand Search s vysokým záměrem > remarketing > PMax > široký demand-gen.** PMax si rozpočet zaslouží až poté, co jsou levnější a jasnější výhry vytěžené. Nikdy ho nespouštěj jako první kampaň, se slabým měřením nebo s malým rozpočtem.

Mantinely, když ho spustíš: **vyloučení značky** na úrovni účtu (jinak kanibalizuje brandové Search a připíše si zásluhy); signály publika z first-party dat; vylučující slova od prvního dne; offline konverze importované *dřív*, než ho začneš škálovat; kvalitu leadů z PMax kontroluj v CRM podle kampaně — pokud konvertují na pipeline poloviční mírou než leady ze Search, PMax vypadá levně a ve skutečnosti je drahý. Pokud nedodáš video, Google si automaticky vygeneruje špatné.

Překryv se Search kontroluj automaticky. Ve studii z února 2025 na 503 spravovaných účtech zjistil Optmyzr (dodavatel PPC nástroje), že 91 % má přesný překryv klíčových slov mezi Search a PMax, týkající se 56 % z 5 768 kampaní ve Vyhledávání. To měří, jak častý překryv je; neříká nic o tom, kolik útraty stojí. Pro odhad ve vlastním účtu porovnej přehledy vyhledávacích dotazů PMax se svými klíčovými slovy v Search a hledej brandové výrazy a výrazy s vysokým záměrem, které by Search vyhrál levněji.

## Benchmarky a týdenní scorecard

Rozpětí pro B2B SaaS ve Vyhledávání (záměrně široká — ukotvi se na prvních 30 dnech vlastního účtu): brand CTR 8–20 %, konverzní poměr 15–40 %; non-brand s vysokým záměrem CTR 2–6 %, konverzní poměr 3–10 %, CPC $8–40+, CPL $80–400+; výrazy konkurence mají vyšší CPC a nižší konverzní poměr než non-brand. Jde o americké benchmarky; na českém trhu (Google i Sklik) bývají CPC jiné — vycházej z vlastních dat.

Týdenní scorecard — přesně osm čísel: útrata · leady · CPL · míra přechodu lead → SQL (z CRM) · SQL · cena za SQL · podíl zobrazení ve Vyhledávání · největší promrhané vyhledávací dotazy. Diagnostika: **ztracený podíl zobrazení (rozpočet)** vs. **ztracený podíl zobrazení (hodnocení)** ti řekne, jestli tě omezují peníze, nebo hodnocení reklamy — jiné problémy, jiná řešení. Pokud je osm čísel zdravých a mají správný trend, účet je zdravý.

---

*Původ rámce: převzato (znovu formulováno a přestrukturováno) z playbooků praktiků, zejména z ads-skills Ivana Falca. Benchmarky jsou výchozí body hlášené praktiky — překalibruj je na vlastním účtu.*
