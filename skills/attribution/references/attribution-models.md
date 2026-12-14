# Atribuční modely — matematika na příkladu

Šest pravidel pro rozdělení zásluh na jedné cestě a k tomu data-driven atribuce vysvětlená bez černé skříňky. Použij, když uživatel chce pochopit, *proč* se dva modely neshodují, nebo potřebuje jeden obhajitelně vybrat.

**Dostupnost:** Google Ads a GA4 už nenabízejí first-click, lineární, time-decay ani position-based jako reportovací modely (zrušeno v roce 2023). Tento soubor používej pro *koncepty* a pro vyhodnocování cest nad vlastními daty (CRM, datový sklad, first-party cesta). V rozhraních Googlu dnes: jen data-driven a last-click.

## Modelová cesta

Cesta jednoho B2B kupujícího k ročnímu obchodu za 12 000 USD, pět kontaktů během 38 dní:

| # | Den | Kontakt | Role v příběhu |
|---|---|---|---|
| T1 | 0 | Reklama na LinkedInu (placené sociální sítě) | Poprvé o vás zjistil — vzniklo povědomí |
| T2 | 5 | Článek na blogu (organické vyhledávání) | Vrátil se dozvědět víc — vznikl zájem |
| T3 | 12 | Retargetingová reklama (placené sociální sítě) | Postrčení zpět uprostřed rozhodování |
| T4 | 30 | Brandové vyhledávání (placené vyhledávání, brand) | Připraven jednat — hledal vaše jméno |
| T5 | 38 | Direct → žádost o demo (direct) | Konvertoval |

Celá pointa: **který kontakt dostane zásluhu, závisí výhradně na modelu, a každý model vypráví jiný příběh o tom, odkud se vzalo vašich 12 000 USD.**

## Šest modelů založených na pravidlech v praxi

Zásluha za obchod v hodnotě 12 000 USD podle jednotlivých pravidel (last non-direct je varianta last-touch, která přeskakuje Direct):

| Kontakt | Kanál | First-touch | Last-touch | Last non-direct | Lineární | Time-decay | Position (U) |
|---|---|---|---|---|---|---|---|
| T1 | Placené sociální sítě | **12 000 USD** | 0 USD | 0 USD | 2 400 USD | 175 USD | **4 800 USD** |
| T2 | Organika | 0 USD | 0 USD | 0 USD | 2 400 USD | 290 USD | 800 USD |
| T3 | Placené sociální sítě | 0 USD | 0 USD | 0 USD | 2 400 USD | 575 USD | 800 USD |
| T4 | Placené vyhledávání (brand) | 0 USD | 0 USD | **12 000 USD** | 2 400 USD | 3 415 USD | 800 USD |
| T5 | Direct | 0 USD | **12 000 USD** | 0 USD | 2 400 USD | **7 545 USD** | **4 800 USD** |

*(Time-decay používá poločas 7 dní — váha = 0,5^(dny před konverzí / 7), normalizovaná: podíly zhruba 1,5 % / 2,4 % / 4,8 % / 28,5 % / 62,9 % (částky zaokrouhlené tak, aby dávaly součet 12 000 USD). U 38denní cesty se zásluha silně soustředí na poslední dva kontakty — a právě proto se time-decay u dlouhých cyklů chová skoro jako last-touch. Position-based je 40/40/20, přičemž 20 % se dělí rovnoměrně mezi T2–T4.)*

**Jak číst nesoulad:**
- **First-touch** dá všechno **reklamě na LinkedInu** — skvělé pro argumentaci hodnotou placených sociálních sítí při tvorbě poptávky, ale slepé k tomu, co obchod uzavřelo.
- **Last-touch** dá všechno **Direct** — což ve skutečnosti znamená „nevíme“, kanál typu šuplík na všechno (viz SKILL.md §6). Takhle přichází horní část funnelu o rozpočet.
- **Last non-direct** dá všechno **brandovému vyhledávání** — jenže k brandovému vyhledávání došlo jen *proto*, že poptávku vytvořila reklama na LinkedInu a blog. Připsat zásluhu závěrečnému brandovému kliknutí znamená připsat vlastnímu brandu poptávku, kterou vytvořil jiný kanál.
- **Lineární** rozdělí vše rovnoměrně — poctivě přizná, že záleželo na všech pěti, ale k rozhodnutí, co škrtnout, je k ničemu (všechno vypadá stejně důležitě).
- **Time-decay** upřednostní nedávné — u krátkých cyklů rozumné, tady ale podcení reklamu na LinkedInu, která všechno odstartovala.
- **Position-based** ocení **krajní body** (objevení + uzavření) — pro B2B obvykle nejobhajitelnější jednotlivý model, protože „co tento obchod vytvořilo“ a „co ho uzavřelo“ jsou dvě rozhodnutí, která skutečně děláš.

**Závěr pro uživatele:** reportuj **first-touch a last-touch vedle sebe**. Rozdíl mezi LinkedInem a Direct *je* ten poznatek — říká ti, že placené sociální sítě vytvářejí poptávku, která se později objeví jako direct/brand. Žádné jedno číslo to nezachytí; rozptyl ano.

## Data-driven / algoritmická atribuce (Shapley) srozumitelně

Data-driven atribuce (DDA od Googlu, většina MTA nástrojů) nepoužívá pevné pravidlo. Klade kontrafaktuální otázku: **jak moc každý kontakt skutečně mění pravděpodobnost konverze?** Formálním motorem je **Shapleyho hodnota** z kooperativní teorie her.

Lidsky řečeno:

- Každý kontakt ber jako „hráče“ v týmu, který vytvořil konverzi.
- Podívej se na *všechny* své cesty — konvertující i nekonvertující.
- U daného kontaktu porovnej konverzní poměry cest, které ho měly, s jinak podobnými cestami, které ho neměly, přes všechny možné kombinace ostatních kontaktů.
- Zásluha kontaktu = jeho **průměrný mezní přínos** k pravděpodobnosti konverze přes všechny tyto kombinace.

Pokud tedy cesty s retargetingovým kontaktem konvertují znatelně častěji než identické cesty bez něj, retargeting si skutečnou zásluhu vydělá. Pokud přidání kanálu nic nemění, dostane zhruba nulu — i když se objevuje na každé cestě.

**Kdy se to vyplatí:**
- Máš **objem** — kontrafaktuály potřebují dost konverzí, aby byly stabilní. Google Ads historicky podmiňoval DDA zhruba 3 000 interakcemi s reklamou a 300 konverzemi za 30 dní; pevné hranice zmizely a DDA je výchozí, ale Google pro kvalitu stále doporučuje zhruba **200 konverzí a 2 000 interakcí s reklamou** za 30 dní. Pod touto hranicí DDA často vypadá hodně jako last-click. V Googlu/GA4 při malém objemu: použij last-click (nebo přijmi zašuměnou DDA). Nad vlastními daty: preferuj position-based nebo first + last vedle sebe.
- Tvoje cesty jsou **převážně digitální a měřené** — Shapley umí vážit jen kontakty, které do něj někdo nahrál. Offline akce, dark social a kontakty ztracené kvůli cookies jsou pro něj neviditelné, takže B2B model postavený na doporučeních dostane DDA, která se sebejistě mýlí. Spáruj ji se self-reported atribucí (SKILL.md §4).
- V ČR: na menším trhu tuto hranici objemu mnoho účtů nesplní — počítej spíš s last-click nebo s vlastními modely nad CRM.

**Její poctivá omezení:**
- **Černá skříňka** — finančnímu řediteli těžko vysvětlíš, proč LinkedIn dostal 23 %. „Model to tak říká“ je sám o sobě slabý argument pro rozpočet.
- **Korelace, ne kauzalita** — modeluje, co se s konverzí *vyskytuje současně*, ne co ji *způsobuje*. Proto existuje testování inkrementality (viz `measurement-paradigms.md`): k ověření toho, co DDA tvrdí.
- **Co dovnitř, to ven** — dědí každé slepé místo tvého měření. Pokud je polovina tvých cest „direct“, DDA sebejistě rozděluje zásluhy nad napůl slepými daty.

## Výběr — krátký rozhodovací průvodce

- **Krátký cyklus, málo kontaktů, malý objem** → last non-direct plus dotazník „Jak jste se o nás dozvěděli?“. Nepřemodelovávej.
- **Dlouhý B2B cyklus, jasné momenty vytvoření/uzavření** → position-based jako primární model *nad vlastními daty o cestách*, first-touch + last-touch zobrazené vedle. (Nejde o volbu v nabídce modelů v Google Ads.)
- **Velký objem, převážně digitální, potřeba každodenního rozdělování rozpočtu** → data-driven, pravidelně ověřovaná inkrementalitou.
- **Hodně offline + brandu, skutečný rozpočet** → nespoléhej na žádný model na úrovni uživatele; jdi do MMM + inkrementality (viz `measurement-paradigms.md`).

V každém případě: **vyber jeden model, buď konzistentní a spáruj ho s kontrolou mimo model.** Přepínání modelů, aby nějaký kanál vypadal dobře, je nejrychlejší způsob, jak ztratit důvěru v celý atribuční program.
