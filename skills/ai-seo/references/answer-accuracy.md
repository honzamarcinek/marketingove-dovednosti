# Přesnost odpovědí: audit toho, co o vás AI říká

Viditelnost počítá, zda se objevujete. Přesnost kontroluje, co odpověď říká, když už tam jste. Značka se může objevit v každé odpovědi, a přesto být popsána loňskými cenami, chybějící integrací nebo omezením, které před měsíci opravila.

Velká část odpovědi je komentář, o který si uživatel neřekl. Analýza 50 000 odpovědí od Profound (Profound, červen 2026) zjistila, že asi 47 % obsahu odpovědí tvořil nevyžádaný redakční materiál: srovnání, žebříčky, výhrady a doporučení. Právě v této redakční vrstvě mají chybná tvrzení o vás tendenci žít.

Profound prodává sledování viditelnosti v AI, takže jeho čísla ber jako výzkum dodavatele. Další nástroje, které pro tento typ auditu zachycují text odpovědí, jsou Ahrefs Brand Radar, AI toolkit od Semrush, Peec AI, Otterly a ZipTie.

## Kdy ho spustit

- Asistent uvádí špatnou cenu, limit tarifu, funkci nebo tvrzení o kompatibilitě
- Obchod slyší potenciální zákazníky opakovat něco nepravdivého, co „řekl ChatGPT“
- Po repositioningu, změně cen, rebrandu nebo ukončení produktu
- Čtvrtletně u každé značky s regulovaným, bezpečnostně nebo cenově citlivým produktem

## Evidence tvrzení

Nejdřív zachyť odpovědi, pak zapisuj jeden řádek na tvrzení. U každé odpovědi zaznamenej vyhledávač, model nebo plochu, lokalitu, prompt a datum zachycení, protože tvrzení, které nedokážeš zopakovat, se těžko opravuje.

| Pole | Co do něj patří |
|---|---|
| Vyhledávač a datum | ChatGPT (se zapnutým vyhledáváním), Gemini, AI Overviews, Perplexity, Copilot, Claude; datum zachycení |
| Prompt | Přesné znění plus rodina promptů, do které patří (viz [prompt-portfolio.md](prompt-portfolio.md)) |
| Tvrzení | Věta tak, jak ji model napsal |
| Typ tvrzení | Cena, dostupnost, kompatibilita, funkce, omezení, srovnání, žebříček, doporučení, výhrada, sentiment |
| Verdikt | Jeden ze sedmi níže |
| Důkaz | Aktuální zdroj, který tvrzení potvrzuje nebo vyvrací |
| Pravděpodobný zdroj | Stránka, ze které tvrzení nejspíš pochází: vaše stránka, dokumentace, feed, profil, článek třetí strany, vlákno na fóru, nebo neznámý |
| Závažnost | Kritická, vysoká, střední, nebo nízká |
| Vlastník | Kdo zdroj opraví |

Vytáhni každé tvrzení, které by mohlo změnit nákupní rozhodnutí, včetně těch, na které se uživatel neptal. Otázka na ceny, na kterou přijde nevyžádané „ale chybí mu SSO“, jsou dvě tvrzení.

### Sedm verdiktů

1. **Přesné a aktuální**
2. **Přesné, ale neúplné**: pravdivé, ale chybí fakt, na kterém záleží (bezplatný tarif existuje, ale odpověď vynechává jeho limity)
3. **Nejednoznačné**: dá se číst jako pravdivé i nepravdivé
4. **Zastaralé**: bylo pravdivé, teď už není
5. **Nepravdivé**
6. **Subjektivní rámování**: názor podaný jako fakt („nejlepší pro malé týmy“, „složité na nastavení“)
7. **Neověřitelné**: neexistuje aktuální zdroj ani pro, ani proti

Fakta o vás ověřuj proti vlastním aktuálním produktovým materiálům a tvrzení o vnějším světě proti spolehlivým nezávislým zdrojům. Vaše preferovaná marketingová formulace není důkaz.

### Závažnost

| Úroveň | Příklady |
|---|---|
| **Kritická** | Chyby v bezpečnosti, právních otázkách, způsobilosti, ceně, dostupnosti nebo kompatibilitě, které by mohly vést ke špatnému nákupu nebo skutečné škodě |
| **Vysoká** | Nepravdivá srovnání, vymyšlená omezení, zastaralá produktová fakta v hodnotných rodinách promptů |
| **Střední** | Neúplné nebo zaujaté rámování, které by mohlo věrohodně změnit rozhodnutí |
| **Nízká** | Tón a formulace, které rozhodnutí nemění |

Závažnost váž i podle expozice: střední chyba, která se objevuje v každém běhu vašeho hlavního obchodního promptu, převáží vysokou chybu v jednom okrajovém promptu.

## Nejdřív oprav zdroj

Odpověď je až důsledkem toho, co model načetl nebo se naučil. Přepsání copy na homepage málokdy opraví tvrzení, které pochází ze zastaralé recenze třetí strany.

1. **Dohledej ho.** Vyhledej znění tvrzení, zkontroluj, které zdroje vyhledávač u té odpovědi citoval, a najdi stránku, kde chybný fakt žije.
2. **Oprav vlastní zdroje.** Správný fakt jasně uveď na stránce, která ho má vlastnit, i s datem: stránka s ceníkem, dokumentace, changelog, srovnávací stránka, centrum nápovědy. Zastaralou stránku odstraň nebo přesměruj. Aktualizuj feedy a strukturovaná data, která nesou stejný fakt. Pokud si tvé vlastní stránky odporují, vyřeš nejdřív to pomocí kontroly v [fact-consistency.md](fact-consistency.md).
3. **Oprav své profily.** Zastaralou verzi často drží G2, Capterra, marketplaces aplikací, Crunchbase, LinkedIn a katalogy partnerů (v ČR i Firmy.cz, Heureka a Zboží.cz).
4. **Třetí strany žádej jen o faktické opravy.** Pošli vydavateli správný fakt a zdroj. Nežádej je, aby odstranili oprávněnou kritiku.
5. **Otestuj znovu** stejné prompty po stanoveném období pozorování (4–8 týdnů je rozumný výchozí bod), s několika kontrolovanými variantami. Reportuj pohyb v čase; jeden čistý běh nedokazuje nic.

Nikdy neslibuj, že oprava zdroje změní odpověď. Modely se přetrénovávají a znovu načítají podle vlastních harmonogramů.

**Zakázané:** vymyšlené opravy, úpravy Wikipedie o sobě samém, astroturfingové příspěvky na fórech a tlak na vydavatele, aby stáhli férovou kritiku. Porušuje to pravidla platforem a modely jsou čím dál lepší v tom, že takové věci nezohledňují.

## Report

1. Míra přesnosti napříč kohortou, nejrizikovější narativ a hlavní problém se zdroji
2. Evidence tvrzení
3. Opravy vlastních zdrojů, každá s přesným faktem a stránkou, která ho má uvádět
4. Žádosti o opravu u třetích stran, věcné a se zdroji
5. Plán a datum opakovaného testu
6. Neznámé

Tento audit se doplňuje s prací na positioningu v [positioning-and-consensus.md](positioning-and-consensus.md): přesnost opravuje chybná fakta, positioning opravuje chybný příběh. Naplánovat ho může smyčka auditu přesnosti AI ve skillu **marketing-loops**.

---

*Původ frameworku: evidence tvrzení, sada verdiktů a škála závažnosti převzaté (přeformulované a přestrukturované) ze skillu ai-answer-accuracy-auditor od Profound pod licencí MIT a z jeho výzkumu „Parrot Problem“ (červen 2026), uvedeno.*
