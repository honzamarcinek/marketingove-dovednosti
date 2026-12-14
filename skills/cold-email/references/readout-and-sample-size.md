# Čtení malých kampaní

Většina skutečného outboundu začíná s 20 až 100 leady na kampaň. Při této velikosti lidé buď vyhlásí vítěze po pár odesláních, nebo se nerozhodnou nikdy. Tato reference popisuje, co ti malá kampaň může a nemůže říct, kdy ji číst a jaká jsou výchozí pravidla pro ponechání, prodloužení nebo ukončení zdroje.

Obsah: [očekávané pozitivní odpovědi](#začni-očekávanými-pozitivními-odpověďmi) · [co test dokáže zjistit](#co-test-dokáže-zjistit) · [počkej na krok 2](#počkej-na-krok-2) · [zatřiď každou odpověď](#zatřiď-každou-odpověď) · [rozhodovací pravidla](#rozhodovací-pravidla) · [kohorty](#kohorty) · [neprůkazné](#neprůkazné-je-také-výsledek) · [rytmus](#rytmus-vyhodnocování) · [týdenní přehled](#týdenní-přehled)

Struktura kampaní, čtyři pozice variant a evidence jsou v [experiment-design.md](experiment-design.md). Čísla níže pocházejí ze tří takto vedených projektů.

## Začni očekávanými pozitivními odpověďmi

Než začneš kteroukoli kampaň číst, spočítej, kolik pozitivních odpovědí by měla přinést, když se neděje nic zvláštního:

**Očekávané pozitivní odpovědi = oslovení × tvoje míra pozitivních odpovědí**

V jediném projektu s dostatečným objemem na měření byla míra asi 0,4 pozitivní odpovědi na 100 oslovených. Při této míře:

| Oslovení | Očekávané pozitivní | Pravděpodobnost nuly u zdroje, který je prostě průměrný |
|-----------|--------------------|---------------------------------------------------------------|
| 20 (jedna pozice varianty) | 0,08 | 92 % |
| 80 (jedna kampaň) | 0,32 | 73 % |
| 300 | 1,2 | 30 % |
| 1 000 | 4 | 2 % |

Jakmile máš pár stovek oslovených, použij vlastní míru. Do té doby je 0,4 na 100 opatrný výchozí předpoklad, ne benchmark.

## Co test dokáže zjistit

Porovnání dvou variant potřebuje v kontrole dost pozitivních odpovědí, aby byl rozdíl vidět. Aby test skutečné zlepšení zachytil asi v 80 % případů, musí kontrolní větev očekávat zhruba:

| Zlepšení, které chceš zachytit | Očekávané pozitivní v kontrolní větvi | Oslovení na větev při 0,4 na 100 | Při 2 na 100 |
|-------------------------|---------------------------------------|----------------------------------|--------------|
| 3× | asi 7 | asi 1 750 | asi 350 |
| 2× | asi 20 | asi 5 000 | asi 1 000 |

(Jednostranný test na 5% hladině významnosti, dvě stejně velké větve. Menší zlepšení potřebují mnohem víc.)

Co to znamená v praxi:

- **Jedna kampaň s 80 leady varianty porovnat vůbec nemůže.** Na každou pozici připadne 20 leadů a výrazně méně než jedna očekávaná pozitivní odpověď. Pozice čti jen sečtené napříč kampaněmi (viz [experiment-design.md](experiment-design.md)).
- **Jedna kampaň může jen prověřit zdroj**, tedy odlišit „tady nic není“ od „tohle zjevně žije“. Právě to dělají rozhodovací pravidla níže.
- **Zlepšení pod asi 3× je při těchto objemech šum.** Když je rozdíl mezi dvěma variantami malý, přestaň ladit a otestuj větší změnu: jiný zdroj, nabídku nebo prosbu.
- **Vedle každého procenta uváděj počty.** „1 pozitivní z 80“ je poctivé. „Míra pozitivních 1,25 %“ zní jako měření.

## Počkej na krok 2

Odpovědi přinášejí follow-upy. V největším projektu přišlo 15 z 27 lidských odpovědí po kroku 1 a jedna pozitivní až na kroku 4. Jediná odpověď jiné kampaně přišla na kroku 2.

- **Kampaň nečti dřív, než krok 2 odejde** celé kohortě.
- **Závěrečné čtení počká na poslední krok** a pár dní na opožděné odpovědi.

## Zatřiď každou odpověď

Většina odpovědí není dobrá zpráva. V jednom čtvrtletí bylo asi 15 z 22 lidských odpovědí ne, odhlášení nebo špatná osoba. Každou odpověď zatřiď podle typů v [reply-handling.md](reply-handling.md) a pak počítej pozitivní odpovědi a hovory. Hrubá míra odpovědí roste i tehdy, když víc lidí říká ne.

Ještě jeden údaj, který stojí za zmínku: jednoznaková odpověď („1“) na číslovaný rozlučkový e-mail byla pozitivní. Jeden případ, ale menu nic nestojí.

## Rozhodovací pravidla

Výchozí hodnoty, od kterých začni a které dolaď, až budeš mít vlastní míry. Každé předpokládá kohortu asi 80 leadů, která dokončila aspoň krok 2:

| Rozhodnutí | Výchozí pravidlo |
|----------|--------------|
| **Ponechat a doplnit** zdroj | 2+ pozitivní odpovědi nebo 1 domluvený hovor na ~80 leadů |
| **Prodloužit** | 1 pozitivní: pusť ještě jednu stejně velkou kohortu ze stejného zdroje |
| **Ukončit** | 0 pozitivních poté, co kohorta dokončí krok 2 |
| **Povýšit pozici varianty** na novou výchozí | 3+ pozitivní a aspoň o 2 víc než každá jiná pozice, sečteno napříč kampaněmi |
| **Poznatek z jiné značky** | V druhé značce nejdřív běží jako test; výchozím se tam stane, až když dvakrát vyhraje |

**Věz, co pravidlo pro ukončení dělá.** Při 0,4 pozitivní na 100 skončí průměrný zdroj v kohortě 80 leadů s nulou asi v 73 % případů a zdroj třikrát lepší než průměr pořád asi v 38 %. „Ukončit“ tedy znamená „není zjevně lepší než průměr“, ne „prokazatelně mrtvý“. Je to záměrný kompromis: pravidlo hledá zdroje několikrát lepší, než je tvůj základ, a na zbytek utrácí málo. Pravidlo pro prodloužení je pojistka pro hraniční případ. Pokud je dobrých zdrojů málo a máš silný důvod nějakému věřit, místo ukončení ho prodluž a napiš to do evidence.

Pravidlo pro ponechání, 2 pozitivní na 80 leadů, je asi 2,5 na 100, tedy víc než šestinásobek základu 0,4. Zdroj, který ho splní, stojí za doplnění, i když jedna kohorta neřekne přesně, jak dobrý je.

## Kohorty

- **Asi 80 leadů na kampaň**, nahraných najednou, provedených všemi kroky a pak přečtených. To je 20 na pozici varianty.
- **Do kampaně, kterou čteš, leady po troškách nepřidávej.** Nové leady vynulují hodiny a rozmažou čtení. Doplňuj novou kohortou (doplňování viz [sending-ops.md](sending-ops.md)).
- **Velikost vlny přizpůsob schránkám, které máš**, ne leadům, které máš. Výpočet kapacity je v [sending-ops.md](sending-ops.md).

## Neprůkazné je také výsledek

Když kohorta skončí bez dostatku pozitivních odpovědí na rozhodnutí, napiš do evidence **neprůkazné** a jdi dál. Text neměň kvůli méně než asi 3 pozitivním odpovědím.

Věci, které v těchto projektech vypadaly jako signál, a nebyly:

- Obecné úvody postavené na signálu: 1 odpověď z 27 oslovených, a byla to žádost o odhlášení
- Dvě varianty nabídky otestované celkem na 13 leadech
- Sekvence personalizované pomocí AI: 0 odpovědí z 30 oslovených

Nic z toho nedokazuje, že je ten nápad špatný. Každý vzorek je příliš malý na jakýkoli závěr, a přesně od toho je stav neprůkazné.

## Rytmus vyhodnocování

- **První čtení:** 10 pracovních dnů po prvním odeslání. Obvykle stačí jen na odhalení provozních problémů a raných pozitivních odpovědí.
- **Závěrečné čtení:** asi 4 týdny po prvním odeslání, až je hotový poslední krok a uplyne pár dní na opožděné odpovědi.
- **Termín:** žádná kampaň neběží déle než 6 týdnů bez rozhodnutí ponechat, prodloužit, ukončit nebo neprůkazné.

## Týdenní přehled

Každý týden drž stejný tvar v tomto pořadí:

```
1. Domluvené hovory a pozitivní odpovědi za týden, podle jména nebo účtu
   (počet každého a kampaň a pozice, které je přinesly)

2. Provozní upozornění
   Kampaně, které neodesílají, leady zaseknuté v čekání, pozastavené nebo
   odpojené schránky, míra bounce, skóre zahřívání, na kolik dní zbývají leady
   (denní kontrola v sending-ops.md)

3. Podle zdroje: kampaň | oslovení | dosažený krok | odpovědi | pozitivní | hovory | stav
4. Podle pozice varianty, sečteno: pozice | oslovení | pozitivní | hovory

5. Rozhodnutí: ponechat, prodloužit, ukončit, neprůkazné a co se doplní příště
```

Hovory a pozitivní odpovědi jsou první, protože to je výsledek. Provoz je druhý, protože v praxi zaseknutá kampaň nebo odpojená schránka stojí víc, než kolik získá jakákoli úprava textu.
