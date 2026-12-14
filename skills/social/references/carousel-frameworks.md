# Frameworky pro karusely

Pět narativních architektur slide po slidu pro karusely – karusely na Instagramu a dokumentové posty na LinkedInu. Každý framework je jiný *důvod pokračovat ve swipování*; správná volba pro daný obsah je důležitější než vyladění jednotlivých slidů.

Karusel není článek z blogu nasekaný do čtverců. Je to obsah na proswipování a každý slide má dva úkoly: doručit jednu myšlenku a udělat další swipe neodolatelným. Tyto frameworky zachycují struktury, které se opakovaně objevují u úspěšných karuselů; ber je jako výchozí struktury k přizpůsobení, ne jako rigidní vzorce – a počítej s tím, že je ověříš na vlastní analytice.

## Obsah

- [Výběr frameworku](#výběr-frameworku)
- [Framework A: Value-Stack (4–14 slidů)](#framework-a-value-stack-414-slidů)
- [Framework B: Problem-Proof (6–10 slidů)](#framework-b-problem-proof-610-slidů)
- [Framework C: Hack List (6–10 slidů)](#framework-c-hack-list-610-slidů)
- [Framework D: Rant Callout (4–8 slidů)](#framework-d-rant-callout-48-slidů)
- [Framework E: Demo Walkthrough (5–11 slidů)](#framework-e-demo-walkthrough-511-slidů)
- [Poznámky k platformám](#poznámky-k-platformám)
- [Kontrolní seznam pro produkci](#kontrolní-seznam-pro-produkci)
- [Měření, co fungovalo](#měření-co-fungovalo)

## Výběr frameworku

| Tvůj obsah je… | Použij | Proč |
|---|---|---|
| Seznam zdrojů, nástrojů nebo tipů | **A: Value-Stack** | Slibem je úplnost; háčkem je počet |
| Osobní výsledek, za kterým stojí systém | **B: Problem-Proof** | Důkaz otevírá i uzavírá smyčku; jádrem je systém |
| Několik pojmenovaných technik na jedno téma | **C: Hack List** | Každý hack si další swipe zaslouží znovu a samostatně |
| Silný názor na běžnou praxi | **D: Rant Callout** | Obsahem je přesvědčení; struktura udržuje férovost |
| Produkt nebo workflow, které můžeš ukázat | **E: Demo Walkthrough** | Vidět kroky přesvědčí víc než je popisovat |

Dvě pravidla napříč frameworky, než přejdeme ke konkrétům:

- **Slide 1 je náhled.** Ve feedu soutěží sám, dřív než kdokoli ví, že následuje karusel. Navrhni a napiš ho jako samostatný zastavovač scrollování.
- **Jedna vizuální šablona na karusel.** Stejné rozvržení, velikosti písma a paleta na všech vnitřních slidech. Rozmanitost mezi slidy působí jako nepořádek; konzistence nechá měnit *obsah*, zatímco rámec zůstává.

---

## Framework A: Value-Stack (4–14 slidů)

Karusel „všechno, co potřebujete“. Funguje, protože obálka slibuje úplnost – přesný počet a přesný výstup – a každý swipe ten slib splácí.

| Slide | Úkol | Vzorec |
|---|---|---|
| 1 – Obálka | Uveď přesný počet + přesný výstup. Konkrétnost hned ukáže rozsah. | „[N] [typ zdroje] pro [roli/výsledek]“ |
| 2 až N−1 – Doručení hodnoty | Jedna položka nebo kategorie na slide, u každé 3–6 konkrétních podpoložek. Stejná vizuální šablona, žádné vatové slidy. | „[Kategorie/položka]: [podpoložky]“ |
| N – Závěr | Proměň proswipování v akci. | „[Akce] pro [odměnu]“ – napište klíčové slovo do komentáře, sledujte, odkaz v biu |

**Proč záleží na přesném počtu:** „27 nástrojů zdarma“ funguje líp než „nejlepší nástroje zdarma“, protože číslo je ověřitelný slib – čtenář si může zkontrolovat, že jsi ho splnil. Zaokrouhlování nahoru pomocí vaty ničí důvěru, kterou počet vytvořil.

*Příklad pro SaaS:* „12 promptů do ChatGPT pro onboardingové e-maily v SaaS“ → jeden prompt na slide s případem použití → „Napište do komentáře PROMPTY a pošlu vám celý dokument.“

**Typické selhání:** vatové slidy kvůli většímu číslu. Zkrať na skutečný počet; sevřených 8 porazí nafouknutých 14.

---

## Framework B: Problem-Proof (6–10 slidů)

Karusel „Udělal jsem X, tady je systém“. Háčkem je *výsledek podaný jako fakt*, ne rada – a poslední slide ukáže doklad, čímž uzavře smyčku, kterou otevřel slide 1.

| Slide | Úkol | Vzorec |
|---|---|---|
| 1 – Háček | Konkrétní osobní tvrzení s číslem. Výsledek, ne tip. | „[Udělal jsem/jsme X]. [Konkrétní výsledek s číslem].“ |
| 2 – Přerámování problému | Pojmenuj, co je *skutečně* špatně, aby se v tom čtenář poznal. | „Skutečný problém: [pojmenovaný problém]“ |
| 3–4 – Mechanismus | Ukaž skutečný systém: pojmenované nástroje, pojmenované kroky. Konkrétní poráží vágní. | „Systém: [pojmenované nástroje/kroky]“ |
| 5 až N−1 – Detail | Doslovný text promptu, šablona nebo postup krok za krokem. Tohle je část, kterou si lidé uloží. | „[Doslovný prompt nebo detail postupu]“ |
| N – Důkaz | Skutečný výstup. Screenshot, ne popis. | „[Screenshot výstupu]: doklad“ |

**Otevřená smyčka je motor:** slide 1 něco tvrdí, poslední slide to dokazuje a všechno mezi tím vysvětluje jak. Čtenáři swipují, aby viděli, jestli je doklad skutečný.

*Příklad pro SaaS:* „Jedním onboardingovým e-mailem jsme snížili churn o 22 %.“ → skutečný problém (aktivace, ne cena) → struktura sekvence → doslovný text e-mailu → graf retence.

**Typické selhání:** vágní slidy s mechanismem („optimalizujte svůj workflow“) – pokud prostřední slidy nepojmenují nástroje a kroky, důkazní slide působí jako náhoda, ne systém.

---

## Framework C: Hack List (6–10 slidů)

Karusel „očíslované techniky“. Kontrariánská obálka vyvolá statusovou úzkost – většina lidí to dělá špatně – a každý očíslovaný hack si další swipe zaslouží znovu a samostatně.

| Slide | Úkol | Vzorec |
|---|---|---|
| 1 – Kontrariánský háček | Statistika nebo tvrzení naznačující, že většina lidí v tom selhává. | „[Statistika naznačující, že většina lidí selhává v X]“ |
| 2 – Problém | Proč běžný přístup selhává, ideálně s analogií. | „Problém: [proč selhává]“ |
| 3 až N−1 – Očíslované hacky | Jedna pojmenovaná technika na slide. Kontrast špatně vs. dobře zajistí, že každý hack okamžitě zabere. | „Hack č. [n]: [pojmenovaná technika]“ |
| N – Syntéza + závěr | Jednořádková teze, která hacky propojí, pak CTA na uložení/sdílení/sledování. | „[Teze propojující hacky]“ + [CTA] |

**Pojmenuj každou techniku.** „Pravidlo 3 sekund“ se dá sdílet i zapamatovat; „pište stručně“ ani jedno. Pojmenované techniky se šíří – lidé je opakují a uvádějí zdroj.

*Příklad pro SaaS:* „90 % e-mailů během trialu nikdo neotevře.“ → proč (čtou se jako účtenky, ne jako zprávy) → Hack č. 1: Odesílatel = zakladatel, Hack č. 2: Předmět s jednou otázkou, … → „E-maily během trialu jsou rozhovory, ne potvrzení. Uložte si to pro další sekvenci.“

**Typické selhání:** hacky, které jen opakují jeden druhý. Každý slide musí obstát sám – pokud dva hacky splývají v jednu myšlenku, spoj je a karusel zkrať.

---

## Framework D: Rant Callout (4–8 slidů)

Karusel „někdo to říct musel“. Stojí na osobnosti a je záměrně polarizující – struktura existuje proto, aby žár zůstal *férový* a působil jako přesvědčení, ne jako zahořklost.

| Slide | Úkol | Vzorec |
|---|---|---|
| 1 – Provokativní tvrzení | Nepopulární názor nebo přímé obvinění běžné praxe. | „Nepopulární názor: [běžná praxe]“ |
| 2 až N−2 – Stupňování argumentu | Smyslový, konkrétní detail. Ukaž prohřešek; neukazuj na něj abstraktně. Každý slide zvyšuje sázky. | „[Stupňující se, konkrétní výtka]“ |
| N−1 – Férový obrat | „Nechápejte mě špatně…“: vyjasni, na co *neútočíš*. Proti lenosti, ne proti nástroji; proti praxi, ne proti člověku. | „[X] používám každý den. Můj problém je [Y].“ |
| N – Závěr | Pevný, osobitý podpis. Podepsané ranty působí jako vlastní názor; anonymní jako rýpnutí. | „[Pevný závěr]: podepsán(a) [jméno/persona]“ |

**Férový obrat je to, co dělá rant funkčním.** Bez něj křičíš; s ním vedeš přesnou hranici a přesné hranice se citují. Zároveň předejdeš nejnepřátelštějšímu komentáři.

*Příklad pro SaaS:* „Vaše AI generované posty na LinkedInu vás stojí zákazníky.“ → konkréty (stejná kadence s dlouhými pomlčkami, stejný slovník „game-changer“, nula prožitých detailů) → „Nechápejte mě špatně. AI používám denně. Můj problém je publikovat první verzi.“ → „Pište, jak mluvíte. [Jméno]“

**Typická selhání:** vynechání obratu (působí to nepříčetně a přitahuje hromadné útoky) nebo rant proti něčemu, co tvůj vlastní produkt/obsah viditelně dělá (komentující to najdou).

---

## Framework E: Demo Walkthrough (5–11 slidů)

Karusel „podívejte se, jak to funguje“ pro produktový obsah nebo workflow. Nejdřív ukaž hotový výsledek, pak kroky – výsledek si zaslouží pozornost pro proces.

| Slide | Úkol | Vzorec |
|---|---|---|
| 1 – Produkt + výsledek | Značka/produkt plus hotový výsledek. Začni tím, co lidé dostanou. | „[Produkt] + [výsledek], hotový výsledek“ |
| 2 – Problém, který řeší | Konkrétní frustrace, kterou to nahrazuje. | „[Konkrétní bolest, kterou to nahrazuje]“ |
| 3 – Přehled procesu | Očíslovaný seznam kroků ukázaný *před* detailem. Když čtenáři vidí celou cestu, méně jich odpadne v půlce – zavážou se, když vědí, jak dlouhá cesta je. | „[N] kroků k [výsledku] za [čas]“ |
| 4 až N−1 – Krok za krokem | Na každý krok jeden skutečný screenshot UI s krátkým popiskem. Skutečné screenshoty; mockupy působí jako vaporware. | „Krok [n]: [screenshot] + [popisek]“ |
| N – Výsledek + positioning | Výstup v plné velikosti plus jedna věta o filozofii značky. | „[Finální výstup] + [věta o positioningu]“ |

**Přehled před detailem je klíčový tah** (ze stejného důvodu, proč recepty uvádějí suroviny před postupem): čtenář, který na slidu 3 viděl „4 kroky, 10 minut“, dojde do konce; čtenář hozený rovnou do kroku 1 bez mapy odejde u kroku 2.

*Příklad pro SaaS:* „Z CSV na živý dashboard ve 4 krocích“ → bolest (týdenní ruční reporting) → přehled 4 kroků → jeden screenshot na krok → hotový dashboard + „Pro marketéry, ne pro analytiky.“

**Typické selhání:** screenshoty s příliš velkým kusem UI. Ořízni je na akci, přibliž relevantní ovládací prvek, označ jednou šipkou – každý screenshot by měl dávat smysl i ve velikosti náhledu.

---

## Poznámky k platformám

**Instagram:** slidy 1080×1350 (4:5); až 20 slidů, ale rozsahy frameworků výše odpovídají tomu, kde se drží míra dokoukání. Vyhledatelný text nese popisek – zopakuj háček a přidej kontext, jen neopakuj slide 1. První slide zároveň slouží jako náhled v mřížce profilu.

**LinkedIn (dokumentové posty):** nahraj jako PDF. Čtverec nebo 4:5. LinkedIn zobrazuje odznak „N stránek“ – obálka Value-Stacku s přesným počtem tu funguje obzvlášť dobře. B2B snese hustší text na slidu než Instagram, pravidlo jedné myšlenky na slide ale platí dál. Text postu nad dokumentem je druhý háček – napiš ho jako samostatný post, ne jako odbyté „viz příloha“.

**TikTok – foto režim:** Fungují stejné frameworky; tempo je rychlejší – zkrať každý framework k jeho minimálnímu počtu slidů.

## Kontrolní seznam pro produkci

- [ ] Slide 1 funguje jako samostatný post ve feedu (test: zastavil by scrollování, i kdyby za ním nebyl karusel?)
- [ ] Jedna myšlenka na slide – pokud slide potřebuje dvě věty úvodu, rozděl ho
- [ ] Stejná vizuální šablona na všech vnitřních slidech
- [ ] Počet slíbený na obálce je přesně splněn (žádná vata, žádné zaokrouhlování)
- [ ] Tvrzení a čísla jsou skutečná a tvoje – žádné vymyšlené statistiky ani vypůjčené screenshoty
- [ ] Text je čitelný ve velikosti náhledu (minimum ~28 pt při šířce 1080 px)
- [ ] Poslední slide má jedno CTA, ne tři
- [ ] Popisek/text postu je napsaný jako samostatný háček, ne opakování slidu 1

## Měření, co fungovalo

Karusely hodnoť podle **uložení a dokoukání**, ne podle lajků – uložení signalizují referenční hodnotu (algoritmická výhra karuselů) a tam, kde existuje analytika po slidech (profesionální statistiky Instagramu, analytika dokumentů na LinkedInu nebo nástroje třetích stran), ti pozice odpadu řekne, který slide přerušil řetěz swipů. Když karusel nefunguje, oprava je obvykle ve slidu 1 (nezastavil scrollování) nebo ve volbě frameworku (seznamový obsah natlačený do struktury rantu), ne v prostředních slidech. Sleduj výkon podle frameworku a vsaď na dva, které sedí tvému publiku – postup analýzy najdeš v [reverse-engineering.md](reverse-engineering.md).
