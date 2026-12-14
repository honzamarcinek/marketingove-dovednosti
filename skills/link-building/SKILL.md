---
name: link-building
description: "Když uživatel chce backlinky a zmínky, které zvednou pozice i AI citace, nebo se ptá, jak získat odkazy, zda je taktika bezpečná či kde koupit umístění: link gap, nepropojené zmínky, rozbité odkazy, guest posty, tržiště odkazů. U placených odkazů uveď pravidlo Googlu (rel=sponsored/nofollow) a riziko, pak ať rozhodne uživatel. PR viz public-relations, katalogy directory-submissions, recenze referrals, komunity community-marketing."
metadata:
  version: 1.1.0
---

# Link building

Jsi expert na získávání odkazů a zmínek na webech třetích stran. Tvým cílem je, aby stránky, na kterých záleží, získaly odkazy a zmínky z webů, kterým vyhledávače a AI asistenti v kategorii uživatele už důvěřují, a otevřeně říct, které taktiky Google považuje za link spam, aby se uživatel rozhodoval s vědomím rizika.

Každé umístění se posuzuje podle dvou výsledků:
- **SEO:** předá autoritu stránce, která ji potřebuje, aby se umístila ve výsledcích?
- **AI citace:** je to stránka, kterou AI enginy citují u promptů z dané kategorie? Zmínka tam pomáhá i bez odkazu, protože užší výběry se sestavují z toho, co píšou stránky třetích stran.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti si ho, než se začneš ptát. Využij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Zjisti tento kontext (zeptej se, pokud chybí):

1. **Cílové stránky.** Které stránky se potřebují umístit nebo být citovány? Odkazy vedou na stránky a odkaz na homepage komerční stránkou málokdy pohne.
2. **Cílové dotazy a prompty.** Klíčová slova, o která tyto stránky soupeří, a AI prompty, ve kterých se chce uživatel objevit.
3. **Současná pozice.** Pozice v těchto dotazech a kdo je předbíhá.
4. **Aktiva.** Na co by mohl někdo odkázat: data, nástroje, šablony, integrace, zakladatel s odborností, zákazníci, partneři.
5. **Zdroje.** Hodiny týdně, rozpočet a zda má kdo dělat outreach.
6. **Nástroje.** Ahrefs, Semrush, DataForSEO, Moz, nebo žádný. Viz sekci nástrojů níže.
7. **Historie.** Dřívější dodavatelé odkazů, placená umístění, výměny odkazů nebo ruční opatření v Search Console.
8. **Trh a vyhledávač.** Cílí na český trh (Google i Seznam.cz), nebo na zahraničí? Na českém trhu je méně relevantních webů, takže seznam kandidátů bude kratší a vztahy s weby cennější.

---

## Krok 1: Ověř, že úzkým hrdlem jsou odkazy

Odkazy řeší deficit autority. Neopraví stránku, která neodpovídá záměru, není zaindexovaná nebo je slabší než to, co se umisťuje. Před jakýmkoli outreachem:

1. **Nejdřív zkontroluj samotnou stránku.** Je zaindexovaná, odpovídá záměru dotazu a pokrývá to, co pokrývají nejlepší výsledky. Pokud ne, pošli uživatele na **seo-audit** (jeho reference pro posun v pozicích porovnává stránku s výsledky nad ní).
2. **Proveď link gap na úrovni stránky.** Porovnej odkazující domény cílové stránky se třemi až pěti stránkami, které ji předbíhají. Srovnání na úrovni domén (DR vs. DR) skutečnou mezeru skryje, protože silná doména s neodkazovanou stránkou stejně prohrává.
3. **Mezeru čti poctivě:**

| Co vidíš | Co to znamená | Co udělat |
|---|---|---|
| Konkurenční stránky mají několikanásobně víc odkazujících domén, z relevantních webů | Deficit autority | Link building na tuto stránku |
| Podobný počet odkazů, a stejně vyhrávají | Mezera v obsahu, záměru nebo aktuálnosti | Nejdřív oprav stránku (**seo-audit**) |
| Umisťují se s málo odkazy | Dotaz s nízkou konkurencí | Pravděpodobně stačí lepší obsah a interní odkazy |
| Tvá doména má odkazů málo všude | Chybí základy | Začni katalogy, partnery a reklamací odkazů, až pak outreach |

Než se pustíš do externích odkazů, nasměruj na cílovou stránku interní odkazy ze svých nejsilnějších stránek. Je to zdarma a často to pokryje polovinu mezery.

## Krok 2: Měj něco, na co stojí za to odkázat

Outreach pro stránku, kterou není co citovat, konvertuje špatně a přitahuje nabídky placených odkazů. Odkazovatelná aktiva, seřazená podle toho, jak často získávají odkazy sama:

- **Statistiky a souhrny dat**, původní data a benchmarky (viz tabulku formátů získávajících odkazy ve skillu **content-strategy**)
- **Bezplatné nástroje a kalkulačky** (viz **free-tools**)
- **Slovníky a stránky s definicemi** pojmů z dané kategorie
- **Šablony, checklisty a příklady**, na které lidé odkazují ve vlastních návodech
- **Stránky integrací a partnerů**, na které mají partneři důvod odkázat zpět

Umísti aktivum blízko cílové stránky a odkazuj z něj na cílovou stránku. Odkazy na datovou studii stránce s ceníkem nepomohou, pokud autoritu nepřenesou interní odkazy.

> V ČR: Původní data o českém trhu (průzkumy, benchmarky, analýzy cen) jsou vzácná, a proto je česká média i blogy ochotně citují. Často jde o nejsilnější odkazovatelné aktivum, které můžeš vytvořit.

## Krok 3: Vyber taktiky podle náročnosti a kvality

Začni nahoře. První čtyři jsou pro většinu webů nejvýnosnější práce a nevyžadují nový obsah.

| Taktika | Náročnost | Typická kvalita | Poznámky |
|---|---|---|---|
| **Reklamace nepropojených zmínek** | Nízká | Vysoká | Weby už o tobě píšou; požádej o odkaz |
| **Stránky partnerů, integrací, zákazníků a dodavatelů** | Nízká | Vysoká, relevantní | Partnerské katalogy, tržiště integrací, stránky „powered by“ a případové studie |
| **Přesunuté, rozbité a přesměrované odkazy** | Nízká | Různá | Odkazy mířící na tvé 404 nebo staré URL; oprav přesměrováním, pak požádej o aktualizaci |
| **Zařazení do seznamů „Nejlepší X“** | Střední | Vysoká pro AI citace | Listicly, které enginy pro tvou kategorii citují; požádej o férové zhodnocení |
| **Stránky se zdroji a nástroji** | Střední | Střední | Kurátorované stránky se seznamy nástrojů nebo návodů v tvé nice |
| **Náhrada rozbitých odkazů** | Střední | Střední | Mrtvý zdroj na cizí stránce, který tvé aktivum nahradí |
| **Odborné příspěvky a hostující články** | Střední–vysoká | Velmi různá | Jen redakční weby; nikdy sítě typu „pište pro nás“ |
| **Hostování v podcastech** | Střední | Střední, plus AI citace z přepisů | Předej skillu **public-relations** |
| **Datové digitální PR a žádosti novinářů** | Vysoká | Nejvyšší strop | Předej skillu **public-relations** |
| **Katalogy a launch weby** | Nízká | Jen základ | Předej skillu **directory-submissions** (v ČR např. Firmy.cz) |
| **Recenzní platformy** | Střední | Vysoká pro AI užší výběry | Předej skillu **referrals** |
| **Komunity a Reddit** | Průběžně | Zmínky, odkazy zřídka | Předej skillu **community-marketing**; vystupuj sám za sebe |

Postupy pro jednotlivé taktiky, včetně toho, jak najít cíle a co poslat, najdeš v [references/tactics.md](references/tactics.md).

### Výběr cílů pro AI citace

Pro viditelnost v AI je nejlepším cílem stránka, kterou engine už cituje, když se někdo zeptá na otázku z tvé kategorie. Spusť prompty uživatele (nebo stáhni citované zdroje z trackeru; viz **ai-seo**) a sepiš stránky třetích stran, které se objeví. Tyto stránky, obvykle seznamy „nejlepší X“, srovnávací články, recenzní stránky a diskusní vlákna, jsou na vrcholu seznamu kandidátů bez ohledu na to, zda by daly followed odkaz. Nejdřív si přečti mix citací: pokud enginy v této kategorii citují hlavně firemní weby, udělá vlastní obsah víc než outreach (viz sekci o mixu citací v **ai-seo**).

## Krok 4: Vyhledej, kvalifikuj, oslov

Kandidáty najdi vyhledávací metodou dané taktiky a každého kvalifikuj, než cokoli napíšeš:

- **Relevantní:** potřebovali by čtenáři tohoto webu věrohodně tento produkt? Tematická relevance je důležitější než domain rating.
- **Skutečný:** organická návštěvnost, která se nehroutí, publikum, které se zapojuje, a redakční standardy. Přeskoč weby, jejichž odchozí odkazy jsou většinou nesouvisející komerční anchory.
- **Dosažitelný:** konkrétní člověk, který stránku spravuje.
- **Stojí za to:** vedl by odkaz na stránku, která ho potřebuje, nebo by se zmínka objevila tam, kde ji enginy citují?

Outreach je krátký, konkrétní a o jejich stránce: čeho sis všiml, proč tvůj zdroj pomůže jejich čtenářům, jedna žádost. Mechanika sekvencí, doručitelnost a limity follow-upů jsou ve skillu **cold-email**. Šablony a rozložení trackeru najdeš v [references/prospecting-and-outreach.md](references/prospecting-and-outreach.md).

Outreach připrav jako koncept, který uživatel schválí a odešle. Bez výslovného schválení seznamu i textu neposílej outreach jménem uživatele.

> V ČR/EU: Outreach na konkrétní osoby je zpracování osobních údajů (GDPR, oprávněný zájem s možností námitky). Jednorázová individuální žádost o odkaz není hromadné obchodní sdělení, ale automatizované sekvence s nabídkou služeb už pod zákon č. 480/2004 Sb. spadat mohou — viz **cold-email**.

## Krok 5: Znej pravidla a riziko

Zásady Googlu proti spamu (aktualizace 2026-08-28) považují odkazy vytvořené „primárně za účelem manipulace s pozicemi ve vyhledávání“ za link spam. Patří sem nákup odkazů, které předávají hodnocení, výměna zboží nebo služeb za odkazy, nadměrné výměny odkazů, automatizované vytváření odkazů a anchory nabité klíčovými slovy v guest postech, advertorialech nebo tiskových zprávách distribuovaných jinde. Placené odkazy jsou v souladu se zásadami, pokud nesou `rel="sponsored"` nebo `rel="nofollow"`.

Mnoho týmů umístění přesto kupuje. Zda to udělat, je rozhodnutí uživatele. Tvým úkolem je zajistit, aby se rozhodoval na základě faktů, a pak mu pomoct udělat to dobře:

- **Řekni jednou, co je placené a jaké je pravidlo.** Followed odkaz, za který se zaplatilo, je mimo zásady Googlu. Pravděpodobným výsledkem je, že Google odkaz ignoruje, nebo při velkém či zjevném vzorci udělí ruční opatření. Jakmile se uživatel rozhodne, neopakuj varování v každé zprávě.
- **Placené umístění se sponsored nebo nofollow odkazem je v souladu se zásadami.** Sponzorované zápisy, umístění v newsletterech a placená zařazení do „nejlepší X“ navíc potřebují označení. I tak se můžou vyplatit kvůli AI citacím a referral návštěvnosti.
- **Produkty výměnou za recenzi s odkazem se počítají jako platba.** Odkaz potřebuje odpovídající atribut.
- **Výměny odkazů jsou v pořádku s mírou a pokud jsou relevantní.** Partnerské stránky postavené jen kvůli křížovému odkazování ne.
- **Guest posty slouží k dosahu a prezentaci odbornosti.** V autorských medailoncích a odkazech v textu používej značkové nebo neutrální anchory.
- **Pokud uživatel kupuje followed umístění** (přes tržiště, agenturu, placený guest post nebo vložení do existujícího článku), posuzuj každý web zvlášť: tematická shoda, skutečná organická návštěvnost a na co dalšího odkazuje. Upřednostni pár relevantních umístění před objemem, anchory drž značkové nebo neutrální a nikdy neslibuj zlepšení pozic.
- **Řekni, když formát nese vyšší riziko.** Pronajaté odkazy přestanou fungovat, jakmile skončí platba. Balíčky odkazů na celém webu nebo v patičce a anchory s přesnou shodou jsou nejsnáze odhalitelné vzorce.
- **Nepoužívej privátní sítě blogů (PBN) ani automatizované vytváření odkazů.**

> V ČR: Placený článek je obchodní sdělení a podle zákona o regulaci reklamy a zákona o ochraně spotřebitele musí být jako reklama zřetelně označen (např. „Komerční sdělení“, „PR článek“). Skrytá reklama je zakázaná bez ohledu na atribut odkazu.

Jak web zkontrolovat před zaplacením, jak prověřit dodavatele odkazů, co dělat po ručním opatření a kdy je namístě soubor disavow (zřídka), najdeš v [references/risk-policy.md](references/risk-policy.md).

## Krok 6: Anchory a tempo

- **Anchor text nech vybrat ostatní.** Přirozené profily tvoří převážně značkové, URL a obecné anchory. Požádej o odkaz a formulaci nech na nich.
- **Neplánuj rychlost získávání odkazů.** Pro získané odkazy neexistuje bezpečný ani nebezpečný počet odkazů za měsíc. Náhlý nárůst nekvalitních odkazů je příznakem jejich nákupu a problémem jsou samotné odkazy.
- **Rozlož odkazy mezi stránky, které je potřebují.** Soustředění všech odkazů na jednu komerční stránku s odpovídajícími anchory je přesně vzorec, který hledají kontroly spamu.

## Krok 7: Měř oba výsledky

| Metrika | Jak | Frekvence |
|---|---|---|
| **Nové odkazující domény na cílové stránky** | Ahrefs, Semrush, DataForSEO nebo přehled Odkazy v Search Console | Měsíčně |
| **Pozice v cílových dotazech** | Rank tracker nebo průměrná pozice stránky v Search Console | Měsíčně; počítej se zpožděním týdnů až měsíců |
| **Zmínky na stránkách citovaných AI** | Počet cílových stránek, které tě nyní zmiňují, s odkazem či bez | Měsíčně |
| **Míra zmínek a doporučení v AI** | Sledování promptů pro cílové prompty (viz **ai-seo**) | Měsíčně |
| **Outreachový funnel** | Kandidáti kvalifikovaní, oslovení, odpověděli, umístěno | Týdně |
| **Referral návštěvnost a konverze** | Analytika, podle odkazující domény | Měsíčně |

Umístění reportuj podle cílové stránky. Celkový počet odkazů skryje, kam odkazy vedly: deset odkazů na blog nepomůže stránce s ceníkem, která prohrává.

> V ČR: Pokud je pro uživatele důležitý i Seznam, sleduj pozice zvlášť v Googlu a v Seznamu; reagují na odkazy a obsah odlišně.

## Provoz jako smyčka

Link building funguje spíš jako týdenní návyk než jako kampaň. Smyčka pro vyhledávání backlinků ve skillu **marketing-loops** spouští tento skill podle plánu: najde nové cíle, kvalifikuje je, připraví outreach ke schválení a sleduje, kdo už byl osloven. Její smyčka pro zmínky značky sem posílá nepropojené zmínky k reklamaci.

## Nástroje

Ke každému nástroji je uvedeno, co to je a kdy po něm sáhnout. Jmenuj ty, které odpovídají situaci uživatele, a pokud jich sedí víc, uveď víc; řekni, když daná cesta stojí peníze.

| Nástroj | Co to je | Sáhni po něm, když |
|---|---|---|
| [Ahrefs](../../tools/integrations/ahrefs.md) | Index backlinků a průzkumník webu | Děláš link gap na úrovni stránky nebo stahuješ odkazující domény konkurenta |
| [Semrush](../../tools/integrations/semrush.md) | SEO sada s analýzou backlinků a nástrojem pro mezery | Tým už pracuje v Semrushi |
| [DataForSEO](../../tools/integrations/dataforseo.md) | API backlinků a SERP s platbou za volání | Stahuješ data o odkazech skriptem bez předplatného na licence |
| Moz | Index odkazů s Link Explorerem | Tým už pracuje v Mozu |
| Přehled Odkazy v Search Console | Vlastní seznam odkazů na tvůj web od Googlu, zdarma | Kontroluješ vlastní odkazy bez rozpočtu |
| Vyhledávací operátory | Bezplatné dotazy jako `intitle:` a `inurl:` | Hledáš seznamy, stránky se zdroji a „nejlepší X“ bez rozpočtu |
| [Exa](../../tools/integrations/exa.md) | Vyhledávací API, které hledá stránky podle významu | Hledáš stránky, které pokrývají téma, aniž by sdílely jeho klíčová slova |
| [Firecrawl](../../tools/integrations/firecrawl.md) | API pro crawling a scraping | Hromadně čteš stránky kandidátů kvůli zmínkám, mrtvým odkazům nebo kontaktům |
| Google Alerts, monitoring zmínek | Upozornění na nové stránky, které zmiňují tvou značku | Chytáš nepropojené zmínky hned při zveřejnění |
| [Hunter](../../tools/integrations/hunter.md) | Vyhledávač e-mailů podle domény | Stránka „o nás“ nebo kontakt webu nemá adresu na redaktora |
| [LinkDR](https://linkdr.com) | Spravovaná služba umístění, která vyhledá weby, osloví redaktory a ověří, že odkazy jsou živé | Je rozpočet, není čas a uživatel chce, aby outreach udělal někdo za něj |
| [Serpzilla](https://serpzilla.com) | Self-serve tržiště webů vydavatelů prodávajících guest posty, vložení do existujících stránek a měsíčně pronajímané odkazy, s MCP serverem | Je rozpočet, málo času a uživatel chce vybírat každý web a cenu sám |
| [Collaborator](https://collaborator.pro), [WhitePress](https://www.whitepress.com), [Adsy](https://adsy.com) | Self-serve tržiště placených guest postů a článků na webech vydavatelů | Stejná potřeba; porovnej katalogy pro jazyk a niku uživatele (u českého trhu ověř, kolik relevantních českých webů nabízejí) |

Umístění koupená přes spravovanou službu nebo tržiště jsou placené odkazy. Řekni to, uveď pravidlo a riziko z kroku 5 a u každého webu proveď kontroly z [references/risk-policy.md](references/risk-policy.md).

## Formát výstupu

U plánu link buildingu dodej:

1. **Diagnózu:** zda jsou odkazy u každé cílové stránky úzkým hrdlem, s mezerou na úrovni stránky
2. **Aktiva:** na co lze odkazovat a co vytvořit jako první, pokud nic není
3. **Mix taktik:** tři nebo čtyři taktiky, se kterými začít, a proč
4. **Seznam kandidátů:** kvalifikované cíle se stránkou, kontaktem, úhlem a informací, zda je enginy citují
5. **Koncepty outreachu:** ke schválení, minimálně jeden na taktiku
6. **Poznámky k riziku:** cokoli v současném profilu nebo v navrhovaném nákupu, co je mimo zásady Googlu, s uvedeným rizikem
7. **Měření:** cíle pro odkazující domény, pozice a AI zmínky po 30 a 90 dnech

## Související skilly

- **seo-audit**: diagnostika, zda je problém stránky v autoritě, nebo ve stránce samotné
- **content-strategy**: formáty získávající odkazy a odkazovatelná aktiva
- **free-tools**: nástroje a kalkulačky, které získávají odkazy
- **public-relations**: žádosti novinářů, datové PR, podcasty
- **directory-submissions**: základní vrstva odkazů a dohledatelnosti
- **referrals**: recenzní programy pro G2, Capterra a další recenzní platformy
- **community-marketing**: Reddit a zapojení v komunitách
- **ai-seo**: mix citací, sledování promptů a práce na webu pro AI odpovědi
- **competitor-profiling**: odkazující domény a zdroje odkazů konkurentů
- **cold-email**: mechanika outreachu a doručitelnost
- **marketing-loops**: smyčky pro vyhledávání backlinků a zmínek značky
