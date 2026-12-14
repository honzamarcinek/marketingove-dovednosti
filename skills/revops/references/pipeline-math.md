# Výpočty pipeline a funnelu

Načti, když se uživatel ptá, kolik pipeline nebo leadů potřebuje, zda má dostatečné pokrytí, proč se konverzní poměry v různých přehledech liší nebo jakou hodnotu má pipeline z marketingu. Pokrývá zpětné plánování od cílových tržeb, poctivé měření konverze mezi fázemi, rychlost, pokrytí a data, která stáhnout z CRM. Který kontaktní bod si zaslouží zásluhu, řeší skill **attribution**. Návratnost CAC najdeš v referenci o návratnosti ve skillu **ads**.

Částky v příkladech jsou v USD; postup je v korunách stejný.

## Plánuj zpětně od cíle

Začni u tržeb a děl postupně každým konverzním poměrem, od konce funnelu k začátku. Použij poměry z vlastních dozrálých kohort (viz další sekce), ne benchmarky.

```
Potřebné výhry     = cílové tržby ÷ průměrná velikost obchodu
Příležitosti       = výhry ÷ míra výher příležitostí
SQL                = příležitosti ÷ míra SQL → příležitost
MQL                = SQL ÷ míra MQL → SQL
Leady              = MQL ÷ míra lead → MQL
Hodnota pipeline   = příležitosti × průměrná velikost obchodu
```

### Vypočítaný příklad

Cíl nových obchodů na příští čtvrtletí: **1 200 000 USD**. Poslední čtyři čtvrtletí: průměrný vyhraný obchod **30 000 USD**, míra výher příležitostí **25 %**, SQL → příležitost **60 %**, MQL → SQL **35 %**, lead → MQL **10 %**.

| Krok | Výpočet | Výsledek |
|------|-------------|--------|
| Výhry | 1 200 000 ÷ 30 000 | 40 |
| Příležitosti | 40 ÷ 0,25 | 160 |
| SQL | 160 ÷ 0,60 | 266,7 → **267** |
| MQL | 266,7 ÷ 0,35 | 761,9 → **762** |
| Leady | 761,9 ÷ 0,10 | 7 619,05 → **7 620** |
| Hodnota pipeline | 160 × 30 000 | **4 800 000 USD** (4,0× cíl) |

- **Celým řetězcem počítej s nezaokrouhlenými hodnotami a nahoru zaokrouhli až na konci.** Zaokrouhlování v každém kroku dá 267 → 763 → 7 630 leadů; odchylka s každou fází roste.
- **Posuň to o délku cyklu.** Když se mediánová příležitost uzavírá 90 dní, musí těch 160 příležitostí *vzniknout* zhruba jeden cyklus před čtvrtletím, ve kterém se uzavřou. Plán, který je vytváří až v daném čtvrtletí, cíl mine.
- **Než rozdáš cíle, rozděl je podle zdroje.** Když marketing historicky přináší 60 % příležitostí, jeho podíl je 96 příležitostí (2,88 mil. USD v pipeline), ne všech 160. Použij stejnou definici zdroje jako v reportingu (viz „Získaná vs. ovlivněná pipeline“ níže).
- **Rozděl výpočet na segmenty, když se velikost obchodu nebo míra výher liší víc než nepatrně.** Jeden smíšený řetězec pro SMB a enterprise skryje, že jeden segment může na stejnou částku potřebovat 3× víc leadů. Spočítej řetězec pro každý segment a výsledky sečti.

## Měř konverzi podle kohort, ne podle období

**Poměr za období** dělí SQL z tohoto čtvrtletí MQL z tohoto čtvrtletí. SQL ale často pocházejí z MQL minulého čtvrtletí, takže poměr míchá dvě populace a kolísá s objemem.

**Míra kohorty** sleduje jednu skupinu: kolik z MQL vytvořených v Q1 se dostalo do SQL v pevném okně (třeba 60 dní)?

| Metoda | Čísla | Míra |
|--------|---------|------|
| Poměr za období | 150 SQL v Q2 ÷ 400 MQL v Q2 | 37,5 % |
| Míra kohorty | 133 z 380 MQL z Q1 dosáhlo SQL do 60 dní | 35,0 % |

K plánování používej míry kohort. Poctivé je udrží tato pravidla:

- **Používej jen dozrálé kohorty.** Kohorta, jejíž okno se neuzavřelo, se pořád konvertuje. Ukaž ji jako čekající, ne jako nízkou míru.
- **Počítej „někdy dosáhl“, ne současnou fázi.** Obchod, který je teď prohraný, přesto prošel SQL i příležitostí. Počítání podle současné fáze podhodnotí každou předchozí konverzi.
- **Nastav jedno pravidlo pro přeskočené fáze.** Příležitost vytvořená rovnou z žádosti o demo přeskočila MQL. Jednou rozhodni, zda se počítá do jmenovatele MQL, zapiš to a použij na každou kohortu.
- **Nastav pevné okno pro každou fázi.** Použij okno kolem 80.–90. percentilu pozorované doby mezi oběma fázemi, aby se započítali i pomalí, aniž bys čekal donekonečna.
- **K mírám uváděj počty.** 3 z 8 není spolehlivých 37,5 %. Pod zhruba 30 vstupů na kohortu spoj čtvrtletí nebo segmenty, než podle míry začneš plánovat.

## Rychlost pipeline

```
Rychlost (za den) = (otevřené příležitosti × míra výher × průměrná velikost obchodu) ÷ průměrná délka cyklu ve dnech
```

120 otevřených příležitostí × 0,25 × 30 000 USD ÷ 90 dní = **10 000 USD za den**.

Rychlost je **diagnostika, za kterou páku zatáhnout**, ne prognóza:

- Každý člen v čitateli mění rychlost úměrně: o 10 % lepší míra výher je +10 %.
- Délka cyklu je ve jmenovateli: zkrácení z 90 na 81 dní (−10 %) zvýší rychlost o **11,1 %**, o něco víc než 10% zlepšení v čitateli.
- Míchá okamžitý stav (otevřené příležitosti) s historickými mírami. 10 000 USD × 90 = 900 000 USD neznamená, že se příští čtvrtletí uzavře 900 000 USD; na to použij kontrolu pokrytí níže.
- Počítej ji pro každý segment. Smíšené číslo s pár velkými enterprise obchody týmu pro SMB moc neřekne.

## Pokrytí: nejdřív važ podle fází, pak porovnávej

„Pokrytí 3–4×“ je zkratka. Pokrytí, které potřebuješ, je **1 ÷ míra výher té pipeline, kterou počítáš**: při míře výher 25 % potřebuješ 4×, při 40 % 2,5×.

Čtvrtletí zkontroluj ve třech krocích:

1. **Počítej jen pipeline, která se může uzavřít v tomto čtvrtletí**: datum uzavření v období, neuzavřená a za tvou první kvalifikovanou fází.
2. **Každou fázi važ její historickou mírou výher v rámci čtvrtletí**: jaký podíl obchodů, které byly v této fázi s datem uzavření v daném čtvrtletí, se vyhrál *v tomtéž čtvrtletí*? Posunuté obchody se počítají jako nevyhrané.
3. **Porovnej očekávanou hodnotu se zbývajícím cílem.**

### Vypočítaný příklad

Cíl čtvrtletí 1 200 000 USD; už vyhráno 300 000 USD; zbývá **900 000 USD**.

| Fáze | Otevřená částka | Míra výher ve čtvrtletí | Očekáváno |
|-------|-------------|---------------------|----------|
| Discovery | 1 000 000 USD | 15 % | 150 000 USD |
| Nabídka | 800 000 USD | 40 % | 320 000 USD |
| Vyjednávání | 500 000 USD | 70 % | 350 000 USD |
| **Celkem** | **2 300 000 USD** | | **820 000 USD** |

Hrubé pokrytí je 2 300 000 ÷ 900 000 = **2,56×**, což vypadá slabě, ale blízko. Očekávaná hodnota je **820 000 USD**, tedy **mezera 80 000 USD**. Uzavřít ji novou pipeline ve fázi Discovery při 15 % by vyžadovalo asi 533 000 USD vytvořených *i* uzavřených v tomto čtvrtletí, což je při 90denním cyklu nepravděpodobné. Rozhodnutí tedy zní: urychlit obchody v pozdních fázích, nebo upravit prognózu, ne chtít po marketingu víc leadů na vstupu do funnelu v tomto čtvrtletí.

## Získaná vs. ovlivněná pipeline

Než začneš vykazovat přínos marketingu, dohodněte se na těchto definicích:

| Pojem | Definice | Dá v součtu celou pipeline? |
|------|------------|---------------------------|
| **Získaná (sourced)** | Jeden zdroj na příležitost, nastavený z uzamčeného pole při jejím vzniku (např. původní zdroj účtu nebo hlavního kontaktu před vznikem příležitosti) | Ano, každá příležitost se počítá jednou |
| **Ovlivněná (influenced)** | Příležitost měla aspoň jeden marketingový kontaktní bod v definovaném okně před vznikem nebo uzavřením | Ne, stejný obchod se počítá každému kanálu, který se ho dotkl |

- **Pole se zdrojem uzamkni.** Když obchodníci mohou zdroj po vytvoření přepsat, získaná pipeline se posouvá k tomu, kdo ji upravil naposledy.
- **Ovlivněnou pipeline nikdy nesčítej napříč kanály** ani ji neporovnávej s celkovou. Ze své podstaty přesáhne 100 %.
- **„Neznámý“ vykazuj jako samostatný řádek.** Rozpočítání obchodů s neznámým zdrojem mezi kanály skryje problém s měřením.
- **Získaná neznamená inkrementální.** Obchod, který získal marketing, mohl přijít i tak. Zda kanál pipeline opravdu způsobil, zjistíš holdoutem nebo testem inkrementality (viz skill **attribution**).

## Co stáhnout z CRM

| Potřeba | HubSpot | Salesforce |
|------|---------|------------|
| Kohorta příležitostí | Deals: Create date, Close date, Amount, Deal stage, Pipeline | `Opportunity`: `CreatedDate`, `CloseDate`, `Amount`, `StageName`, `IsClosed`, `IsWon` |
| Data vstupu do fází | `hs_v2_date_entered_{stage_id}` u deals a kontaktů | `OpportunityHistory` (změny Stage, Amount, Probability, Close Date) |
| Vazba lead → příležitost | Data vstupu kontaktu do fází životního cyklu a přidružené deals | `Lead`: `IsConverted`, `ConvertedDate`, `ConvertedOpportunityId` |
| Zdroj | Original source u kontaktu/firmy, zkopírovaný vlastním workflow při vzniku do uzamčené vlastnosti dealu | `Opportunity.LeadSource` nebo uzamčené vlastní pole se zdrojem |

- Vlastnosti HubSpotu v2 pro vstup do fáze u přeskočené fáze datum nedoplní, takže prázdné datum může znamenat „přeskočeno“, ne „nikdy nedosaženo“. Své pravidlo pro přeskočené fáze použij výslovně.
- Zjisti, od kterého data je každý zdroj historie spolehlivý (například kdy se zapnulo sledování historie polí), a kohorty před tímto datem nepočítej.
- Testovací a interní účty vyluč stejně jako v sekci o metrikách pipeline v hlavním skillu.
- Stáhni i prohrané a diskvalifikované záznamy. Analýza jen vyhraných obchodů nafoukne každou míru.

Dokumentace polí: [Salesforce Opportunity](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-opportunity.html), [OpportunityHistory](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-opportunityhistory.html), [Lead](https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-lead.html); [oznámení HubSpotu o vlastnostech fází v2](https://community.hubspot.com/t/upcoming-sunset-of-legacy-stage-calculated-properties-for-contacts-and-deals/114378).

## Časté způsoby selhání

- **Plánování podle benchmarků.** Oborová rozmezí slouží k hrubé kontrole; plány stojí na tvých dozrálých kohortách.
- **Poměry za období v plánu.** Kolísají s objemem a míchají dvě kohorty.
- **Jeden smíšený funnel** pro segmenty s velmi odlišnou velikostí obchodů nebo délkou cyklu.
- **Ignorování zpoždění.** Pipeline vytvořená v tomto čtvrtletí se při 90denním cyklu uzavírá většinou až v příštím.
- **Paušální pravidla pokrytí.** 3× je málo při míře výher 20 % a moc při 50 %.
- **Počítání posunutých obchodů jako budoucích výher.** Historie posunů patří do míry výher v rámci čtvrtletí.
- **Ovlivněná pipeline vydávaná za získanou** nebo sečtená napříč kanály.

## Výstup

Když máš spočítat pipeline, dodej: použité vstupy a kohorty, ze kterých pocházejí (i s počty), zpětný řetězec pro každý segment, posun v čase, tabulku pokrytí váženého podle fází pro současné čtvrtletí a jedno rozhodnutí, ke kterému to vede. Označ každou míru založenou na nedozrálé nebo malé kohortě.
