# Velikost trhu

Adaptováno z příspěvku od @imMamdouhaboammar (PR #418).

Tento podklad použij, když brána kvality trhu otevře otázku „je tenhle trh dost velký, aby se kolem něj dalo plánovat?“, nebo když se uživatel přímo zeptá, jak velký trh je. Cílem je obhajitelné rozpětí, které podpoří rozhodnutí (vstoupit, zúžit, ověřit, nebo se vyhnout). Přesně vypadající číslo bez viditelného výpočtu napáchá víc škody než poctivé rozpětí.

## Obsah

- [Nejdřív definuj trh](#nejdřív-definuj-trh)
- [TAM, SAM, SOM srozumitelně](#tam-sam-som-srozumitelně)
- [Čtyři metody měření](#čtyři-metody-měření)
- [Důkazy a míra jistoty](#důkazy-a-míra-jistoty)
- [Karta atraktivity trhu](#karta-atraktivity-trhu)
- [Kam to v plánu vstupuje](#kam-to-v-plánu-vstupuje)
- [Časté chyby](#časté-chyby)

## Nejdřív definuj trh

Měření vágní kategorie („zdravotnictví“, „SaaS“) dá nesmyslné číslo. Než cokoli odhadneš, napiš jednovětou definici trhu, která pokrývá geografii, kupujícího, případ užití a cenový model.

> AI nástroje na poznámky pro obchodní týmy v anglicky mluvících B2B SaaS firmách s 20–500 zaměstnanci, prodávané za licenci (seat).

Uveď i to, co je mimo rozsah (sousední segmenty, jiné geografie, enterprise).

## TAM, SAM, SOM srozumitelně

| Vrstva | Srozumitelný význam | Zužuje se podle |
|---|---|---|
| **TAM** (total addressable market, celkový adresovatelný trh) | Roční výdaje, kdyby nakoupil každý možný kupující v této kategorii | Jen definice kategorie |
| **SAM** (serviceable addressable market, obsloužitelný trh) | Výsek, který dokážeš obsloužit produktem tak, jak dnes existuje | Geografie, segment, případ užití, jazyk, cenové pásmo, integrace |
| **SOM** (serviceable obtainable market, dosažitelný trh) | Co realisticky získáš v příštích 1–3 letech | Kanály, rozpočet, obchodní kapacita, konverzní poměry, konkurence |

Pro marketingový plán je podstatné číslo SOM. TAM je důležitý hlavně pro příběhy při fundraisingu a velký TAM nic nedokazuje o poptávce. TAM měř jen tehdy, když ho někdo potřebuje.

V ČR: u produktů cílených jen na český trh (~10,9 mil. obyvatel) bývá SAM malý i při vysoké penetraci. Zvaž, zda definice trhu nemá od začátku zahrnout SK, případně další trhy, a jestli to produkt (jazyk, platby, podpora) unese.

## Čtyři metody měření

Miniaturní příklady níže používají jeden smyšlený produkt (AI nástroj na poznámky pro obchodní týmy) s ilustrativními čísly, aby ukázaly výpočet. Nejsou to skutečná tržní data.


Žádná metoda sama o sobě není spolehlivá. Použij alespoň dvě a porovnej je.

### 1. Bottom-up

`dosažitelní kupující × očekávané roční výdaje × realistická míra získání`

Nejlepší pro lokální služby, B2B niky, agentury a marketplace, kde lze kupující spočítat.

**Miniaturní příklad** (nástroj na poznámky pro obchod, SAM):
- ~18 000 B2B SaaS firem v rozsahu (filtr firem na LinkedInu, export z Crunchbase)
- Průměrně 8 obchodních licencí na firmu, 25 $/licence/měsíc = 2 400 $/rok na účet
- SAM ≈ 18 000 × 2 400 $ = **~43 mil. $/rok**
- SOM při získání 1–2 % do konce 1. roku = **0,4–0,9 mil. $ ARR**

Slabá místa: počet licencí a míra získání jsou předpoklady. Tak je i označ.

### 2. Podle vyhledávání

Odhadni poptávku z clusterů klíčových slov s vysokým záměrem a pak uplatni předpoklady o proklicích a konverzi.

**Miniaturní příklad:**
- Cluster s vysokým záměrem („AI poznámky z porad pro obchod“, „alternativa ke Gongu“, „nástroj na shrnutí obchodních hovorů“): ~9 000 hledání/měsíc napříč 40 výrazy
- Dosažitelný podíl prokliků při umístění na první stránce: 10–20 % → 900–1 800 návštěv/měsíc
- Návštěva → trial 4 %, trial → placený 20 % → 7–14 nových účtů/měsíc
- Při 2 400 $/rok na účet: **~0,2–0,4 mil. $ nového ARR/rok** jen z vyhledávání

Objem hledání je zástupný ukazatel záměru. Měří lidi, kteří aktivně hledají, takže podhodnocuje latentní poptávku a kategorie, které kupující nehledají jménem. Úroveň CPC a hustota reklam konkurence ukazují, kolik jsou ostatní ochotni za tento záměr zaplatit.

V ČR: objemy hledání bývají řádově nižší než v angličtině a část poptávky jde přes Seznam.cz — data ze Skliku doplň k datům z Googlu, jinak poptávku podhodnotíš.

### 3. Podle konkurence

Odvoď velikost a zralost trhu z toho, co konkurenti viditelně vydělávají.

**Miniaturní příklad:**
- 6 přímých konkurentů; 2 uvádějí ARR veřejně nebo v tisku (~15 mil. $ a ~8 mil. $), zbylé 4 odhadnuté z počtu zaměstnanců (~40–80 lidí, ~150 tis. $ tržeb na zaměstnance → ~6–12 mil. $ každý)
- Součet viditelných tržeb: **~47–71 mil. $**
- Křížová kontrola: počty recenzí na G2 a Capterře, stránky s ceníkem, tempo náboru, reklamní aktivita

Pokud jsou souhrnné tržby konkurentů vyšší než tvůj odhad SAM, je SAM nejspíš příliš úzký (nebo konkurenti obsluhují segmenty, které jsi vyloučil). V tomto příkladu 47–71 mil. $ převyšuje bottom-up SAM 43 mil. $, což naznačuje, že konkurenti prodávají i enterprise nebo neobchodním týmům. Pokud jsou souhrnné tržby malé, kategorie může být v rané fázi, nebo je poptávka slabší, než vypadá.

V ČR: tržby konkurentů často najdeš v účetních závěrkách ve Sbírce listin obchodního rejstříku — bývá to přesnější zdroj než odhad z počtu zaměstnanců.

### 4. Podle kanálů

Změř trh, na který dosáhneš přes konkrétní kanály se současným rozpočtem. Pro plán v rané fázi je to často nejužitečnější číslo, protože v sobě má zapečené limity exekuce.

**Miniaturní příklad** (fáze seed, rozpočet na placené kanály 10 tis. $/měsíc):
- LinkedIn: cílové publikum ~60 000 obchodních lídrů v segmentu; 10 tis. $/měsíc při ~80 $ CPL → ~125 leadů/měsíc → 10 % na placené → ~12 účtů/měsíc
- Outbound: 1 SDR, 1 000 účtů/měsíc, 1,5% míra schůzek, 25% uzavření → ~4 účty/měsíc
- Celkem: ~16 účtů/měsíc ≈ **~0,45 mil. $ nového ARR/rok**, omezeno rozpočtem a počtem lidí

### Trianguluj a křížově kontroluj

Postav výsledky jednotlivých metod vedle sebe pro stejnou vrstvu (obvykle SOM nebo SAM):

| Metoda | Odhad SOM (1. rok) | Klíčový předpoklad | Jistota |
|---|---|---|---|
| Bottom-up | 0,4–0,9 mil. $ | 1–2% získání | Střední |
| Podle vyhledávání | 0,2–0,4 mil. $ (jen kanál vyhledávání) | 10–20% podíl prokliků | Střední |
| Podle kanálů | ~0,45 mil. $ | CPL 80 $ vydrží i ve větším měřítku | Nízká |

Jak srovnání číst:
- **Porovnávej srovnatelné.** Číslo z vyhledávání pokrývá jeden kanál, takže je to spodní hranice SOM, ne konkurenční odhad. Tady se bottom-up a podle kanálů shodují kolem 0,4–0,5 mil. $ a samotné vyhledávání se dostane zhruba do poloviny, což je konzistentní.
- **Odhady se překrývají** → překryv je tvoje pracovní rozpětí.
- **Odhady se liší víc než ~3×** → některý předpoklad je rozbitý. Najdi ho, než předložíš jakékoli číslo.
- **Bottom-up výrazně převyšuje odhad podle kanálů** → poptávka existuje, ale plán na ni zatím nedosáhne. To ukazuje na omezení rozpočtu nebo kanálu, které patří do sekce 10 (odemykání podle fáze financování).
- **Odhad podle kanálů výrazně převyšuje bottom-up** → počet dosažitelných kupujících je nejspíš příliš nízký, nebo jsou předpoklady o kanálech optimistické.

Top-down analytické reporty mohou sloužit jako kontrola rozumnosti TAM. Nepoužívej je jako hlavní metodu pro lokální nebo nikový trh, protože globální čísla za kategorii se málokdy dají přenést.

## Důkazy a míra jistoty

Označ každý odhad a každý důležitý vstup.

| Označení | Použij, když |
|---|---|
| **Vysoká** | Shodují se dva nebo víc nezávislých typů důkazů, nebo to podporují vlastní data (CRM, data o konverzích, výrazy z placeného vyhledávání) |
| **Střední** | Věrohodné, ale neúplné důkazy, např. konkurenti jsou aktivní, ale jejich tržby jsou odhadnuté |
| **Nízká** | Věrohodná dedukce se slabou oporou, např. globální trend s neznámou lokální adopcí |
| **Neznámá** | Chybějící nebo protichůdná data. Převeď to na úkol k ověření |

Seřaď důkazy podle toho, jak blízko jsou skutečnému chování kupujících:
1. Vlastní obchodní data (obchodní poznámky, CRM, konverzní poměry, důvody churnu)
2. Pozorované chování trhu (reklamy konkurence, stránky s ceníkem, objem recenzí, pracovní inzeráty)
3. Zástupné ukazatele vyhledávání a poptávky (objem klíčových slov, CPC, našeptávač)
4. Reporty třetích stran (analytici, státní statistiky — v ČR např. ČSÚ, data platforem)
5. Názory expertů (rozhovory se zakladateli, příspěvky praktiků)
6. Slabé zástupné ukazatele (necitovaná tvrzení o velikosti trhu, články o trendech, AI shrnutí)

### Pravidlo prezentace

Nikdy nepředkládej jedno přesné číslo velikosti trhu bez zdrojů. Vždy ukaž:
- **Rozpětí**, ne bodový odhad
- **Předpoklady**, na kterých stojí, uvedené odděleně od pozorovaných faktů
- Použité **metody** a jestli se shodují
- **Označení jistoty**
- **Jeden předpoklad**, který by odpověď změnil nejvíc, a jak ho otestovat

Špatně: „Trh má 4,27 mld. $.“
Dobře: „SAM je zhruba 35–50 mil. $/rok (střední jistota), na základě bottom-up výpočtu licencí a tržeb konkurence. Největší neznámou je průměrný počet licencí na účet; zpřesní ho 10 hovorů se zákazníky.“

## Karta atraktivity trhu

Samotná velikost z trhu nedělá trh, do kterého stojí za to vstoupit. Ohodnoť každý faktor 1–5 a sečti (maximum 50).

| Faktor | 1 | 3 | 5 |
|---|---|---|---|
| Jasnost poptávky | Bolest je nejasná | Bolest existuje, záměr je smíšený | Jasné opakované nákupní nebo vyhledávací chování |
| Dostupnost rozpočtu | Chybí jasný plátce | Plátce existuje, hodnota nejistá | Jasný vlastník rozpočtu a precedens výdajů |
| Slabost konkurence | Silní hráči všude | Nějaké mezery | Zjevné mezery, na kterých kupujícím záleží |
| Dosažitelnost | Těžko zacílit | Dosažitelné s úsilím | Snadno dosažitelné přes známé kanály |
| Proveditelnost kanálů | Kanály drahé nebo nejasné | Některé kanály lze otestovat | Jasná cesta k ověření s nízkým rizikem |
| Naléhavost | Hezké mít | Periodická potřeba | Spouštěná událostí, bolestivá, časově citlivá |
| Dostupnost důkazů | Výsledky se těžko dokazují | Nějaké důkazy lze vybudovat | Silné důkazy se snadno ukazují |
| Riziko exekuce | Velké regulatorní nebo provozní riziko | Zvládnutelná omezení | Nízké riziko |
| Rychlost signálu | Měsíce k poznání | 2–6 týdnů | 7–14 dní |
| Strategický soulad | Slabý soulad s týmem a aktivy | Částečný soulad | Silný soulad |

| Součet | Čtení | Důsledek pro plán |
|---|---|---|
| 40–50 | Vstoupit teď | Plánuj kolem celého rozpětí SOM |
| 30–39 | Vstoupit úzce | Vyber jeden segment nebo klín; SOM měř jen pro něj |
| 20–29 | Nejdřív ověřit | Prvních 90 dní udělej ověřovacím sprintem s kritérii pro ukončení |
| Pod 20 | Zatím se vyhnout | Označ v otevřených rozhodnutích sekce 13, pokud tým nemá jedinečnou výhodu |

Kartu používej spolu s bránou velikost × frekvence problému. Velký SOM ve slabém kvadrantu (malý, nečastý problém) stále omezuje CAC a mix kanálů.

## Kam to v plánu vstupuje

- **Sekce 2 (Strategický rámec)**: definice trhu, kvadrant, skóre atraktivity
- **Sekce 8 (Tržby)** a **sekce 10 (Výhled na 12 měsíců)**: rozpětí SOM jako strop cílů tržeb
- **Sekce 13 (Otevřená rozhodnutí)**: vstupy s nízkou nebo neznámou jistotou, každý s úkolem k ověření

## Časté chyby

- Brát TAM jako důkaz poptávky
- Používat globální report pro rozhodnutí o lokálním trhu
- Číst objem hledání jako velikost trhu
- Předložit výstup jedné metody bez křížové kontroly
- Ignorovat substituty a status quo (tabulky, agentury, nedělání ničeho), které soutěží o stejný rozpočet
