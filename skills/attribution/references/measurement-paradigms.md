# Přístupy k měření — MTA vs. MMM vs. inkrementalita

Atribuční *modely* (viz `attribution-models.md`) rozdělují zásluhy *uvnitř* tvých měřených dat. Neřeknou ti, co by se stalo i bez marketingu. K tomu slouží tyto tři přístupy — čím dál přísnější a čím dál dražší způsoby, jak se přiblížit kauzalitě. Tuto referenci použij, abys uživateli pomohl vybrat a vysvětlil, jak se test *čte* (ne jak počítat statistiku).

## Srovnání všech tří

| | **MTA** (multi-touch) | **MMM** (media mix modeling) | **Inkrementalita** (experimenty) |
|---|---|---|---|
| **Přístup** | Zdola nahoru: propojit kontakty na úrovni uživatele, aplikovat model | Shora dolů: regrese výsledků vůči výdajům/faktorům v čase | Kontrolovaný: odepřít skupině expozici a změřit rozdíl |
| **Odpovídá na** | „Které kontaktní body jsou na cestách vedoucích ke konverzi?“ | „Jaký je souhrnný přínos každého kanálu?“ | „Způsobil tento kanál nárůst, který bych jinak nedostal?“ |
| **Granularita** | Na uživatele, na kontakt | Na kanál, na týden | Na test (jeden kanál/taktika najednou) |
| **Potřebná data** | Čisté měření na úrovni uživatele napříč zařízeními | 2–3 roky týdenních dat + variabilita výdajů | Možnost expozici odepřít + dost objemu pro významnost |
| **Reaguje** | V reálném čase | Pomalu (týdny/kvartály) | Za každý testovací cyklus |
| **Zvládne offline/brand** | Ne | Ano | Ano (pokud umíš expozici rozdělit) |
| **Odolnost vůči ochraně soukromí** | Slabá (ztráta cookies/ID) | Silná (agregovaná data) | Silná (agregovaná data) |
| **Náklady/úsilí** | Nízké–střední | Vysoké | Střední–vysoké |

## MTA — multi-touch atribuce

**Co to je:** přístup na úrovni uživatele, který většina marketérů myslí slovem „atribuce“ — spojit kontakty jednoho člověka a aplikovat first/lineární/position/data-driven rozdělení zásluh.

**Kde vyniká:** každodenní, taktická rozhodnutí. „Objevuje se tahle kampaň na cestách, které konvertují?“ Rychlé, granulární a levné, pokud měření už existuje.

**Proč strukturálně slábne:** MTA závisí na sledování jednoho člověka napříč kontakty a zařízeními a tato data neustále erodují — omezení cookies ve stylu ITP v Safari/Firefoxu, iOS ATT, podmínění souhlasem v prohlížeči, blokátory reklam a běžné chování napříč zařízeními / v in-app prohlížečích (průzkum na mobilu, nákup na počítači). (Konec cookies třetích stran v Chromu byl oznámen a pak odvolán, takže „cookies mizí“ už není čistý příběh — ale všechno ostatní z tohoto seznamu už dnes měření na úrovni uživatele omezuje.) V ČR/EU navíc analytické a reklamní cookies vyžadují předchozí souhlas (zákon č. 127/2005 Sb., GDPR), takže část návštěvníků v MTA chybí úplně.

Cesty založené na kliknutích přidávají druhé zkreslení: **kanály založené na zobrazení (sociální sítě, video, display) se do cesty často vůbec nedostanou** — zobrazení bez kliknutí nezanechá kontakt, který by šlo propojit — takže MTA systematicky **přeceňuje zachycování poptávky** (vyhledávání, e-mail, direct) a **podceňuje tvorbu poptávky**. MTA tuto mezeru neohlásí: potichu podměřuje vše, co nedokáže sledovat (hází to do direct), a přeměřuje to, co *vidí*. Ber MTA jako **neúplnou a směrově zkreslenou** — ne jako čistou dolní mez (její čísla pro retargeting/brand jsou často *nadsazená*) — a nikdy jako jediný základ pro velké přerozdělení.

**Použij ji pro:** průběžnou optimalizaci a sledování trendů — nikdy jako jediný základ pro velké přerozdělení rozpočtu.

## MMM — media/marketing mix modeling

**Co to je:** statistický model shora dolů (historicky regrese; moderní open-source možnosti jako Robyn od Mety nebo Meridian od Googlu), který vysvětluje výsledek (tržby, registrace) jako funkci výdajů na jednotlivé kanály plus kontrolních proměnných (sezónnost, akce, cena, makroekonomika). Nikdy se nedívá na jednotlivce — jsou to jen agregované časové řady, a právě proto se ho změny v ochraně soukromí netýkají.

**Co ti dá jen on:**
- **Offline + brand + těžko měřitelné kanály** — TV, podcasty, OOH, PR, organiku — protože pracuje s agregovanými výdaji a výsledky, ne s kliknutími.
- **Klesající výnosy / křivky saturace** — kde se další koruna v kanálu přestává vyplácet.
- **Pohled na portfolio** — jak celý mix pohání výsledek, ne zásluhy za jednu cestu.

**Co stojí a kde je slabý:**
- Potřebuje **2–3 roky týdenních dat** a **skutečnou variabilitu výdajů** — pokud do Mety vždy dáváš stejně, model se efekt Mety nenaučí. Někdy musíš rozpočty záměrně měnit, abys ho nakrmil.
- **Korelační a pomalý** — vidí, co se historicky pohybovalo společně; reaguje v kvartálech, ne ve dnech. Neřekne ti, co dělat se zítřejší kampaní.
- **Citlivý na specifikaci** — špatné kontrolní proměnné, špatné koeficienty. Je to skutečné modelování, ne přepínač v dashboardu.

**Použij ho pro:** roční/kvartální rozdělení rozpočtu napříč podstatnými výdaji ve více kanálech (zejména včetně offline). Jeho koeficienty ověřuj testy inkrementality — MMM říká „Meta přispěla X“; holdout prokáže, zda je to kauzální.

## Inkrementalita — experimenty

**Co to je:** jediný přístup, který měří *kauzalitu* přímo. Rozděl publikum na **vystavenou** skupinu a **zadrženou/kontrolní** skupinu; rozdíl ve výsledcích je **inkrementální nárůst** — konverze, které jsi získal *díky* kanálu, ne ty, které by přišly tak jako tak.

**Běžné designy:**
- **Geo holdout / geo-lift** — kanál spusť v některých regionech a ve srovnatelných ho vynech; porovnej výsledky. Tahoun pro kanály, které nejde rozdělit na úrovni uživatele. *(GeoLift od Mety, geo experimenty Googlu.)* V ČR: menší trh znamená méně srovnatelných regionů (kraje, okresy) a menší objemy — počítej s delším trváním testu nebo s většími regionálními celky.
- **PSA testy** — kontrolní skupina místo tvé reklamy vidí *veřejně prospěšné sdělení*, takže obě skupiny jsou cíleny stejně a „vystaveny reklamě“; jediný rozdíl je, zda viděly *tvoji* reklamu. Odděluje efekt reklamy od zkreslení kvality publika (vystavená skupina nejsou jen „lidé, u kterých algoritmus odhadl vysokou šanci konverze“).
- **Ghost ads** — platforma proběhne aukci, ale kontrolní skupině **tvou reklamu nezobrazí** a zaznamená zobrazení, které *by* proběhlo; kontrolní uživatel může místo PSA zástupce vidět reklamu jiného inzerenta (nebo organický obsah). Porovnáváš konvertující mezi těmi, kdo by byli vystaveni, a těmi, kdo skutečně vystaveni byli. Čistší a levnější než PSA (žádné vyhozené výdaje za PSA) a moderní standard tam, kde to platforma podporuje. (Zaznamenávání příležitostí, které by se zobrazily, pomáhá určit relevantní srovnávací skupinu; je to oddělené od principu analýzy intent-to-treat.)
- **Analýza intent-to-treat** — porovnává výsledky podle skupin, do kterých byli účastníci náhodně přiřazeni, bez ohledu na to, zda reklamu skutečně viděli. Odhaduje efekt přiřazení a zachovává randomizované srovnání; není to synonymum pro vypnutí kanálu. Viz [vysvětlení efektů přiřazení od Cochrane](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-08).
- **Testy zapnout/vypnout (pulse)** — vypni kanál na stanovené období a zkoumej celkové výsledky. Prosté srovnání před/po může být zkreslené sezónností, změnami poptávky a dalšími kampaněmi. Kde je to možné, použij randomizované regiony nebo časové bloky a vhodnou analýzu; [výzkum geo experimentů od Googlu](https://research.google.com/pubs/archive/38355.pdf) popisuje kontrolovaný reklamní design. Než změnu interpretuješ jako kauzální, zohledni přetrvávající efekt (carryover) a přelévání (spillover).
- **Holdout publika** — vynech náhodné % z retargetingového nebo e-mailového programu; rozdíl je skutečný nárůst programu.

### Jak test *číst* (ne počítat statistiku)

Významnost nemusíš počítat ručně, ale výsledek musíš číst poctivě:

1. **Nárůst = míra u vystavených − míra u kontroly.** Pokud vystavené regiony konvertovaly na 4,2 % a kontrolní na 3,6 %, inkrementální nárůst je zhruba 0,6 p. b. — zbytek z těch 4,2 % by konvertoval tak jako tak. Proto je last-click ROAS skoro vždy *nadsazený*: počítá celých 4,2 %.
2. **Zkontroluj interval spolehlivosti.** „Nárůst 5 %, interval −2 % až +12 %“ zahrnuje nulu i ztráty: výhru tvrdit nemůžeš. Porovnej interval s nejmenším nárůstem, který mění tvé rozhodnutí; pokud ho interval překračuje na obě strany, test byl na rozhodnutí příliš malý.
3. **Hlídej kontaminaci.** Kontrolní uživatelé, které jsi stejně zasáhl (napříč zařízeními, přelévání mezi regiony), zmenšují naměřený rozdíl. Výsledek „žádný nárůst“ může znamenat děravý test, ne mrtvý kanál.
4. **Převeď to na rozhodnutí.** Inkrementální CPA = výdaje ÷ *inkrementální* konverze (ne celkové). Tohle číslo by mělo řídit rozpočet — a obvykle je horší než CPA hlášené platformou, o což právě jde.

**Použij ji pro:** otázky s nejvyššími sázkami a rozhodování sporů — „dělá retargeting vůbec něco?“, „nekupujeme placeným brandovým vyhledáváním jen kliknutí, která bychom dostali zadarmo?“, „který z našich dvou největších kanálů skutečně pohání růst?“ Najednou otestuješ jen pár věcí, tak testy utrácej za rozhodnutí, na kterých záleží nejvíc.

## Jak je skládat dohromady (vyspělý stack)

Jsou to vrstvy, ne konkurenti:

- **MTA** pro denní/týdenní taktickou optimalizaci a sledování trendů — levná, granulární, ukazuje směr.
- **MMM** pro kvartální/roční rozdělení portfolia napříč celým mixem včetně offline — odolný, celostní. Při rozdělování další koruny preferuj **mezní ROI / křivky saturace** před průměrným ROAS z platforem.
- **Inkrementalita** jako **kalibrace a rozhodčí** — pevný bod, který drží MTA a MMM v poctivosti, spouštěná na největších sázkách.

### Triangulované korekce (jak přiblížit MTA realitě)

Když inkrementalita, dotazníky i rozdíly mezi platformami shodně říkají, že stejný kanál je v klikové MTA nedoceněný, **nevymýšlej násobitel podle rozdílu platforem**. Zdokumentuj pravidlo:

1. **Korekce na úrovni kanálu (reportovací vrstva):** po proběhnutí MTA přesuň omezený podíl konverzí z Direct / brandového vyhledávání do nedoceněného kanálu za období, pro které máš důkazy (data holdoutu, doba běhu kampaně). Surovou tabulku MTA ponech beze změny; rozhodovací dashboardy čtou upravenou tabulku. Rychlé nasazení; jen na úrovni kanálu.
2. **Vložení na úrovni uživatele (pokročilé):** před spuštěním MTA přidej syntetické kontakty (např. „zobrazení na YouTube“) do podmnožiny Direct cest, kde to ospravedlňuje shoda s dotazníkem, příslušnost ke geo testu nebo logy expozice z platformy — a pak znovu vyhodnoť. Vyžaduje vývoj; odemyká granularitu na úrovni kreativy/publika.

Začni jedním kanálem, jednou korekcí, časovým omezením a konzervativním výsekem naměřeného nárůstu (ne 100 % zašuměného bodového odhadu). Rozšiřuj, až když stakeholdeři důvěřují prvnímu pravidlu.

**Přizpůsob to uživateli:** většina malých a středních firem potřebuje dobré UTM + last non-direct + dotazník „Jak jste se o nás dozvěděli?“ + občasný test zapnout/vypnout — ne MMM. MMM přiveď, když jsou offline/brandové výdaje podstatné a MTA je viditelně nevidí. Formální inkrementalitu přiveď, když je rozpočet jednoho kanálu tak velký, že omyl by byl drahý. Přísnost přizpůsob velikosti rozhodnutí.
