# Metody cenového výzkumu

## Obsah
- Van Westendorpův měřič cenové citlivosti (Čtyři otázky, Jak analyzovat, Tipy k dotazníku, Ukázkový výstup)
- Analýza MaxDiff (Jak funguje, Ukázková otázka, Analýza výsledků, Využití MaxDiff pro balíčky)
- Dotazníky ochoty platit
- Analýza korelace využití a hodnoty

## Van Westendorpův měřič cenové citlivosti

Dotazník Van Westendorp určuje přijatelné cenové rozpětí pro váš produkt.

### Čtyři otázky

Zeptej se každého respondenta:
1. „Při jaké ceně byste považovali [produkt] za tak drahý, že byste jeho koupi vůbec nezvažovali?“ (Příliš drahé)
2. „Při jaké ceně byste považovali [produkt] za tak levný, že byste začali pochybovat o jeho kvalitě?“ (Příliš levné)
3. „Při jaké ceně byste považovali [produkt] za takový, který začíná být drahý, ale pořád byste ho mohli zvážit?“ (Drahé/horní hranice)
4. „Při jaké ceně byste považovali [produkt] za výhodnou koupi — skvělou hodnotu za peníze?“ (Levné/dobrá hodnota)

> V ČR: U B2C se ptej na cenu včetně DPH (tak ji spotřebitelé vnímají), u B2B na cenu bez DPH. V dotazníku to vždy výslovně uveď.

### Jak analyzovat

1. Odpovědi validuj v jedné měně, jednom fakturačním období a pro jeden popis produktu. Označ chybějící, nečíselné nebo nekonzistentně seřazené prahy (`too cheap ≤ cheap ≤ expensive ≤ too expensive`, tj. příliš levné ≤ levné ≤ drahé ≤ příliš drahé); vyřazení zdokumentuj, místo abys odpovědi potichu měnil.
2. Na osu x vynes kandidátní cenu a na osu y podíl respondentů. Dvě „levné“ křivky s rostoucí cenou klesají; dvě „drahé“ křivky rostou. Pro každou kandidátní cenu `p` použij:

   | Křivka | Podíl k vynesení | Směr |
   |-------|---------------|-----------|
   | Příliš levné | Respondenti, jejichž práh „příliš levné“ je na `p` nebo nad ní | Klesající |
   | Levné / dobrá hodnota | Respondenti, jejichž práh „levné“ je na `p` nebo nad ní | Klesající |
   | Drahé | Respondenti, jejichž práh „drahé“ je na `p` nebo pod ní | Rostoucí |
   | Příliš drahé | Respondenti, jejichž práh „příliš drahé“ je na `p` nebo pod ní | Rostoucí |

   Pro shodné hodnoty používej konzistentní konvenci krajních bodů a zaznamenej ji. Nepoužívej rostoucí kumulativní rozdělení pro všechny čtyři otázky: obrátí to význam „levných“ křivek. [Příklad od Sawtooth](https://sawtoothsoftware.com/resources/blog/posts/van-westendorp-pricing-sensitivity-meter) ukazuje, jak podíl „příliš levné“ s rostoucí cenou klesá.
3. Najdi průsečíky:
   - **Bod mezní lacinosti (PMC, Point of Marginal Cheapness):** „Příliš levné“ protíná „Drahé“
   - **Bod mezní drahoty (PME, Point of Marginal Expensiveness):** „Příliš drahé“ protíná „Levné“
   - **Optimální cenový bod (OPP, Optimal Price Point):** „Příliš levné“ protíná „Příliš drahé“
   - **Bod indiference (IDP, Indifference Price Point):** „Drahé“ protíná „Levné“

**Přijatelné cenové rozpětí:** od PMC do PME
**Kandidátní ceny k testování:** OPP a IDP mohou posloužit k sestavení užšího výběru; neurčují ekonomicky optimální pásmo.

Čtyři otázky měří vnímání ceny, ne pravděpodobnost nákupu. Než začneš predikovat poptávku, použij doplňkový výzkum nákupního záměru (např. rozšíření Newton-Miller-Smith s uvedenými předpoklady), choice studii nebo skutečné cenové testy. Porovnávej tržby, marži a udržení; vyšší přijatelná cena nezaručuje nezměněnou poptávku. Viz [vysvětlení metody a jejích omezení od Sawtooth](https://sawtoothsoftware.com/resources/blog/posts/van-westendorp-pricing-sensitivity-meter).

### Tipy k dotazníku
- Pro spolehlivá data potřebuješ 100–300 respondentů
- Segmentuj podle person (různá ochota platit)
- Používej realistické popisy produktu
- Zvaž přidání otázek na nákupní záměr

> V ČR: Na malém trhu může být 100–300 respondentů z jednoho segmentu obtížně dosažitelných. Raději méně segmentů s dostatečným vzorkem než mnoho segmentů s pár desítkami odpovědí.

### Ukázkový výstup

```
Výsledky analýzy cenové citlivosti:
─────────────────────────────────
Bod mezní lacinosti (PMC):    $29/měs.
Optimální cenový bod (OPP):   $49/měs.
Bod indiference (IDP):        $59/měs.
Bod mezní drahoty (PME):      $79/měs.

Kandidátní ceny k testu: $49 a $59/měs.
Současná cena: $39/měs.
Změny ceny: +25,6 % a +51,3 %
Dopad na poptávku, konverzi a churn: těmito čtyřmi otázkami neměřeno
Další krok: před zavedením ověřit nákupní chování a jednotkovou ekonomiku
```

---

## Analýza MaxDiff (Best-Worst Scaling)

MaxDiff určuje, kterých funkcí si zákazníci cení nejvíc, a slouží jako podklad pro rozhodnutí o balíčcích.

### Jak funguje

1. Sepiš 8–15 funkcí, které bys mohl zahrnout
2. Ukazuj respondentům sady po 4–5 funkcích
3. Zeptej se: „Která je NEJDŮLEŽITĚJŠÍ? Která je NEJMÉNĚ důležitá?“
4. Opakuj přes několik sad, dokud nejsou porovnány všechny funkce
5. Statistická analýza vytvoří skóre důležitosti

### Ukázková otázka v dotazníku

```
Která funkce je pro vás NEJDŮLEŽITĚJŠÍ?
Která funkce je pro vás NEJMÉNĚ důležitá?

□ Neomezený počet projektů
□ Vlastní branding
□ Prioritní podpora
□ Přístup k API
□ Pokročilá analytika
```

### Analýza výsledků

Funkce se seřadí podle skóre užitku (utility):
- Vysoký užitek = Nezbytnost (zahrnout do základního tarifu)
- Střední užitek = Odlišující prvek (použít k oddělení tarifů)
- Nízký užitek = Příjemný bonus (prémiový tarif nebo vyřadit)

### Využití MaxDiff pro balíčky

| Skóre užitku | Rozhodnutí o balíčku |
|---------------|-------------------|
| Horních 20 % | Zahrnout do všech tarifů (základní očekávání) |
| 20–50 % | Použít k odlišení tarifů |
| 50–80 % | Jen ve vyšších tarifech |
| Spodních 20 % | Zvážit vyřazení nebo prémiový doplněk |

---

## Dotazníky ochoty platit

**Přímá metoda (jednoduchá, ale zkreslená):**
„Kolik byste za [produkt] zaplatili?“

**Lépe: metoda Gabor-Granger:**
„Koupili byste [produkt] za [X Kč]?“ (Ano/Ne)
Cenu mezi respondenty obměňuj, abys sestavil křivku poptávky.

**Ještě lépe: conjoint analýza:**
Ukazuj produktové balíčky za různé ceny
Respondenti vybírají preferovanou možnost
Statistická analýza odhalí cenovou citlivost pro jednotlivé funkce

---

## Analýza korelace využití a hodnoty

### 1. Změř data o využití
Sleduj, jak zákazníci produkt používají:
- Frekvence používání funkcí
- Objemové metriky (uživatelé, záznamy, volání API)
- Výsledkové metriky (vygenerované tržby, ušetřený čas)

### 2. Dej je do souvislosti s úspěchem zákazníků
- Které vzorce využití předpovídají udržení?
- Které vzorce využití předpovídají rozšíření (expanzi)?
- Kteří zákazníci platí nejvíc a proč?

### 3. Urči prahy hodnoty
- Při jaké úrovni využití zákazníkům produkt „docvakne“?
- Při jaké úrovni využití rozšiřují?
- Při jaké úrovni využití by měla cena růst?

### Ukázková analýza

```
Analýza korelace využití a hodnoty:
─────────────────────────────────
Segment: Zákazníci s vysokým LTV (>$10k ARR)
Průměr měsíčně aktivních uživatelů: 15
Průměr projektů: 8
Průměr integrací: 4

Segment: Odešlí zákazníci (churn)
Průměr měsíčně aktivních uživatelů: 3
Průměr projektů: 2
Průměr integrací: 0

Poznatek: Hodnota koreluje s adopcí v týmu (uživatelé)
          a s hloubkou využití (integrace)

Doporučení: Cena za uživatele, integrace zamknout do vyšších tarifů
```
