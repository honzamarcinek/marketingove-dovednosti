# Průvodce velikostí vzorku

Reference pro výpočet velikosti vzorku a délky testu.

## Obsah
- Základy velikosti vzorku (potřebné vstupy, co znamenají)
- Rychlé referenční tabulky velikosti vzorku
- Kalkulačka délky testu (vzorec, příklady, pravidla minimální délky, doporučení k maximální délce)
- Online kalkulačky
- Úprava pro více variant
- Časté chyby ve velikosti vzorku
- Když jsou požadavky na velikost vzorku příliš vysoké
- Sekvenční testování
- Rychlý rozhodovací rámec

## Základy velikosti vzorku

### Potřebné vstupy

1. **Výchozí konverzní poměr**: Tvůj současný poměr
2. **Minimální detekovatelný efekt (MDE)**: Nejmenší změna, kterou má smysl detekovat
3. **Hladina statistické významnosti**: Obvykle α = 0,05 (5 %)
4. **Síla testu**: Obvykle 80 % (β = 0,20)

### Co znamenají

**Výchozí konverzní poměr**: Pokud tvoje stránka konvertuje na 5 %, to je tvůj výchozí stav.

**MDE (minimální detekovatelný efekt)**: Nejmenší zlepšení, které chceš detekovat. Nastav ho podle:
- Obchodního dopadu (je 5% nárůst smysluplný?)
- Nákladů na implementaci (stojí to za tu práci?)
- Realistických očekávání (co ukázaly minulé testy?)

**Hladina významnosti (α = 0,05)**: Pro plánovaný test a jeho předpoklady omezuje dlouhodobou pravděpodobnost zamítnutí pravdivé nulové hypotézy na 5 %. Není to pravděpodobnost, že pozorovaný rozdíl je „dílem náhody“. Opakované neupravené nahlížení nebo vícenásobná srovnání tuto chybovost nezachovají. Viz [výkladové doporučení ASA](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf).

**Síla testu (80 %)**: Znamená, že pokud existuje skutečný efekt o velikosti MDE, máš 80% šanci ho odhalit.

---

## Rychlé referenční tabulky velikosti vzorku

Všechny tabulky předpokládají α = 0,05 (oboustranně) a sílu 80 %, test dvou podílů, zaokrouhleno na dvě platné číslice. Pro přesná čísla použij kalkulačku.

### Konverzní poměr: 1 %

| Detekovaný nárůst | Vzorek na variantu | Celkový vzorek |
|----------------|-------------------|--------------|
| 5 % (1 % → 1,05 %) | 640 000 | 1 280 000 |
| 10 % (1 % → 1,1 %) | 160 000 | 320 000 |
| 20 % (1 % → 1,2 %) | 43 000 | 86 000 |
| 50 % (1 % → 1,5 %) | 7 700 | 15 400 |
| 100 % (1 % → 2 %) | 2 300 | 4 600 |

### Konverzní poměr: 3 %

| Detekovaný nárůst | Vzorek na variantu | Celkový vzorek |
|----------------|-------------------|--------------|
| 5 % (3 % → 3,15 %) | 210 000 | 420 000 |
| 10 % (3 % → 3,3 %) | 53 000 | 106 000 |
| 20 % (3 % → 3,6 %) | 14 000 | 28 000 |
| 50 % (3 % → 4,5 %) | 2 500 | 5 000 |
| 100 % (3 % → 6 %) | 750 | 1 500 |

### Konverzní poměr: 5 %

| Detekovaný nárůst | Vzorek na variantu | Celkový vzorek |
|----------------|-------------------|--------------|
| 5 % (5 % → 5,25 %) | 120 000 | 240 000 |
| 10 % (5 % → 5,5 %) | 31 000 | 62 000 |
| 20 % (5 % → 6 %) | 8 200 | 16 400 |
| 50 % (5 % → 7,5 %) | 1 500 | 3 000 |
| 100 % (5 % → 10 %) | 430 | 860 |

### Konverzní poměr: 10 %

| Detekovaný nárůst | Vzorek na variantu | Celkový vzorek |
|----------------|-------------------|--------------|
| 5 % (10 % → 10,5 %) | 58 000 | 116 000 |
| 10 % (10 % → 11 %) | 15 000 | 30 000 |
| 20 % (10 % → 12 %) | 3 800 | 7 600 |
| 50 % (10 % → 15 %) | 690 | 1 380 |
| 100 % (10 % → 20 %) | 200 | 400 |

### Konverzní poměr: 20 %

| Detekovaný nárůst | Vzorek na variantu | Celkový vzorek |
|----------------|-------------------|--------------|
| 5 % (20 % → 21 %) | 26 000 | 52 000 |
| 10 % (20 % → 22 %) | 6 500 | 13 000 |
| 20 % (20 % → 24 %) | 1 700 | 3 400 |
| 50 % (20 % → 30 %) | 290 | 580 |
| 100 % (20 % → 40 %) | 81 | 162 |

---

## Kalkulačka délky testu

### Vzorec

```
Délka (dny) = (Vzorek na variantu × Počet variant) / (Denní návštěvnost × % zařazených do testu)

Při nerovnoměrném rozdělení počítej každé rameno zvlášť:
Dny na rameno = Potřebný vzorek pro rameno / (Denní způsobilá návštěvnost × Podíl zařazených × Podíl alokace ramene)
Celková doba sběru = délka nejdelšího ramene
```

Pro zařazení a alokaci používej podíly (50 % = 0,5). Způsobilé randomizované jednotky počítej stejně jako při výpočtu velikosti vzorku; opakovaná zobrazení stránky nejsou další účastníci. Vyvážený vzorec předpokládá stejné požadavky na vzorek a rovnoměrnou alokaci.

### Příklady

**Scénář 1: Stránka s vysokou návštěvností**
- Potřeba: 10 000 na variantu (2 varianty = celkem 20 000)
- Denní návštěvnost: 5 000 návštěvníků
- 100 % zařazeno do testu
- Délka: 20 000 / 5 000 = **4 dny**

**Scénář 2: Stránka se střední návštěvností**
- Potřeba: 30 000 na variantu (celkem 60 000)
- Denní návštěvnost: 2 000 návštěvníků
- 100 % zařazeno
- Délka: 60 000 / 2 000 = **30 dní**

**Scénář 3: Nízká návštěvnost s částečným zařazením**
- Potřeba: 15 000 na variantu (celkem 30 000)
- Denní návštěvnost: 500 návštěvníků
- 50 % zařazeno do testu
- Efektivně denně: 250
- Délka: 30 000 / 250 = **120 dní** (příliš dlouho!)

**Scénář 4 (typický menší český web): stejná čísla, jiný trh**
- Výchozí poměr 3 %, chceš detekovat nárůst o 20 % → 14 000 na variantu (celkem 28 000)
- Denní návštěvnost stránky: 600 návštěvníků, ale jen ~70 % udělí souhlas s cookies testovacího nástroje (orientační předpoklad, ověř si vlastní míru souhlasu)
- Efektivně denně: ~420
- Délka: 28 000 / 420 ≈ **67 dní** → raději zvyš MDE, testuj výš ve funnelu nebo spoj CZ + SK provoz

Na malém trhu, jako je ten český, se požadovaná velikost vzorku nemění, mění se jen čas potřebný k jejímu dosažení. Scénář 3 je tu spíš pravidlem než výjimkou, proto si délku testu spočítej ještě před návrhem variant.

### Pravidla minimální délky

I s dostatečnou velikostí vzorku nech test běžet alespoň:
- **1 celý týden**: Kvůli zachycení rozdílů mezi dny v týdnu
- **2 obchodní cykly**: U B2B (vzorce pracovní dny vs. víkend)
- **Přes výplatní termíny**: U e-commerce (začátek/konec měsíce)

### Doporučení k maximální délce

Vyhni se testům delším než 4–8 týdnů:
- Efekt novosti vyprchá
- Zasáhnou vnější vlivy
- Náklady obětované příležitosti u jiných testů

---

## Online kalkulačky

### Doporučené nástroje

**Kalkulačka Evana Millera**
https://www.evanmiller.org/ab-testing/sample-size.html
- Jednoduché rozhraní
- Stojí za uložení do záložek

**Kalkulačka Optimizely**
https://www.optimizely.com/sample-size-calculator/
- Srozumitelný byznysový jazyk
- Odhady délky testu

**Kalkulačka AB Test Guide**
https://www.abtestguide.com/calc/
- Obsahuje bayesovskou možnost
- Více typů testů

**Kalkulačka délky testu VWO**
https://vwo.com/tools/ab-test-duration-calculator/
- Zaměřená na délku testu
- Vhodná pro plánování

---

## Úprava pro více variant

S více než 2 variantami (A/B/n testy) potřebuješ větší vzorek:

| Varianty | Násobitel |
|----------|------------|
| 2 (A/B) | 1× |
| 3 (A/B/C) | ~1,5× |
| 4 (A/B/C/D) | ~2× |
| 5+ | Zvaž snížení počtu variant |

**Proč?** Víc srovnání zvyšuje šanci na falešně pozitivní výsledky. Porovnáváš:
- A vs B
- A vs C
- B vs C (někdy)

Použij Bonferroniho korekci nebo nástroje, které to řeší automaticky.

---

## Časté chyby ve velikosti vzorku

### 1. Testy s nedostatečnou silou
**Problém**: Nedostatečný vzorek k odhalení realistických efektů
**Oprava**: Buď realistický v MDE, získej víc návštěvnosti, nebo netestuj

### 2. Testy s nadbytečnou silou
**Problém**: Čekání na velikost vzorku, i když už máš signifikanci
**Oprava**: To je ve skutečnosti v pořádku — k velikosti vzorku ses zavázal, dodrž ji

### 3. Špatný výchozí poměr
**Problém**: Použití nesprávného konverzního poměru pro výpočet
**Oprava**: Použij konkrétní metriku a stránku, ne průměry za celý web

### 4. Ignorování segmentů
**Problém**: Výpočet pro celou návštěvnost, pak analýza segmentů
**Oprava**: Pokud plánuješ analýzu segmentů, spočítej vzorek pro nejmenší segment

### 5. Testování příliš mnoha věcí
**Problém**: Rozdělování návštěvnosti příliš mnoha způsoby
**Oprava**: Nekompromisně prioritizuj, provozuj méně souběžných testů

---

## Když jsou požadavky na velikost vzorku příliš vysoké

Možnosti, když nemáš dost návštěvnosti:

1. **Zvyš MDE**: Smiř se s detekcí jen větších efektů (nárůst 20 %+)
2. **Sniž spolehlivost**: Použij 90 % místo 95 % (rizikové, zdokumentuj to)
3. **Sniž počet variant**: Testuj jen nejslibnější variantu
4. **Spoj návštěvnost**: Testuj napříč více podobnými stránkami (na českém trhu případně i napříč CZ a SK verzí webu)
5. **Testuj výš**: Testuj dřív ve funnelu, kde je návštěvnost vyšší
6. **Netestuj**: Rozhodni se raději na základě kvalitativních dat
7. **Delší test**: Smiř se s delší dobou trvání (týdny/měsíce)

---

## Sekvenční testování

Pokud musíš kontrolovat výsledky před dosažením velikosti vzorku:

### Co to je?
Statistická metoda, která zohledňuje opakované nahlížení do dat.

### Kdy použít
- Rizikové změny
- Potřeba zastavit špatné varianty včas
- Časově citlivá rozhodnutí

### Nástroje, které ho podporují
- Optimizely (Stats Accelerator)
- VWO (SmartStats)
- PostHog (bayesovský přístup)

### Kompromis
- Větší flexibilita předčasného ukončení
- O něco větší požadavek na velikost vzorku
- Složitější analýza

---

## Rychlý rozhodovací rámec

### Můžu tento test spustit?

```
Denní způsobilá návštěvnost (randomizační jednotky): _____
Podíl zařazených do experimentu: _____
Počet ramen (včetně kontrolního): _____
Podíl alokace pro každé rameno: _____
Výchozí konverzní poměr: _____
MDE, na kterém mi záleží: _____

Potřebný vzorek na variantu: _____ (z tabulek výše)
Vyvážená alokace: Dny = Vzorek na rameno × Počet ramen / (Denní způsobilá návštěvnost × Podíl zařazených)
Nerovnoměrná alokace: Dny = maximum přes ramena z [Potřebný vzorek pro rameno / (Denní způsobilá návštěvnost × Podíl zařazených × Alokace ramene)]
Dobu sběru zaokrouhli nahoru, pak uplatni pravidla minimální délky výše.

Pokud dny > 60: Zvaž alternativy
Pokud dny > 30: Přijatelné pro testy s vysokým dopadem
Pokud dny < 14: Pravděpodobně proveditelné
Pokud dny < 7: Snadno proveditelné, i tak zvaž delší běh
```

**Kontrola délky (ilustrativní):** při potřebě 2 000 účastníků na rameno a 1 000 způsobilých účastníků denně potřebují dvě ramena 50/50 s plným zařazením čtyři dny, ne dva. Při 50% zařazení osm dní. S plným zařazením a alokací 90/10 potřebuje menší rameno 20 dní, aby dosáhlo 2 000. Jde o odhady doby sběru; dodrž plánované obchodní cykly a pravidlo ukončení analýzy.
