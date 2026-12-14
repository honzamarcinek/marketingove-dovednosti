# Režim Landscape

Než rozebereš kteréhokoli z nich, porovnej tři až pět konkurentů vedle sebe. Jeden rozbor ukazuje, co udělala jedna firma. Landscape ukazuje, co dělá celá kategorie, které postupy jsou samozřejmostí, které jsou sázkou jedné firmy a kde nehraje nikdo.

## Obsah
- Kdy ho spustit
- Spusť porovnání
- Přečti matici
- Přidej placené a ručně čtené sloupce
- Vyber, koho rozebrat
- Výstup Landscape

---

## Kdy ho spustit

- Uživatel jmenuje několik konkurentů nebo se ptá „co dělají všichni v mé kategorii?“
- Před plným rozborem, abys vybral firmu, kterou má největší smysl studovat.
- Když uživatel nemá jasného hlavního konkurenta a potřebuje nejdřív vidět pole.

Použij tři až pět konkurentů. Méně než tři nedají žádný vzorec; víc než šest se změní v šum.

> Na českém trhu bývá v kategorii jen pár relevantních hráčů. Pokud jsou jen dva, přidej jednoho zahraničního (např. z DACH nebo Polska) se srovnatelným modelem, ale v analýze ho odliš.

## Spusť porovnání

```bash
node <skill-dir>/scripts/teardown.mjs compare a.com b.com c.com --you yours.com --out teardowns/landscape/matrix.csv
```

Pro každou doménu `compare` zdarma přečte:

- **Skripty na homepage:** reklamní pixely, analytiku, testování, doporučovací a lifecycle nástroje (ze signatur `stack`, jen aktuální homepage)
- **DNS:** marketingové e-mailové platformy, ověření reklamních a sociálních účtů a platformy za marketingovými subdoménami
- **Sitemapu:** rodiny stránek s 10 a více stránkami (šablony, integrace, srovnání, zákazníci, lokalizovaný web)
- **Nábor:** marketingové kanály na veřejné nástěnce Greenhouse, Lever nebo Ashby (z `jobs`)

Vrací:

| Pole | Význam |
|---|---|
| `everyone` | Signály, které vykazuje každý konkurent. V této kategorii samozřejmost |
| `most` | Signály, které vykazuje aspoň polovina z nich |
| `only_one` | Signály, které vykazuje jedna firma a ostatní ne. Každý je sázka, kterou stojí za to prověřit v plném rozboru |
| `you_missing` | Signály, které vykazuje aspoň polovina z nich a uživatel ne (vyžaduje `--you`) |
| `you_unchecked` | Mezery ve zdroji, který se pro web uživatele nepodařilo přečíst (homepage, sitemapa nebo pracovní nástěnka). Neznámé, ne chybějící: zkontroluj ručně |
| `you_only` | Signály, které vykazuje uživatel a žádný konkurent ne |
| `profiles` | Pro každou firmu: titulek, pravděpodobné odvětví, velikost sitemapy, hlavní rodiny stránek, otevřené pozice podle funkce |

CSV je úplná matice: jeden řádek na signál, jeden sloupec na doménu.

## Přečti matici

- **Samozřejmosti, které uživateli chybí,** jsou prvními mezerami k uzavření, ale jen když dávají smysl pro fázi uživatele. To, že každý konkurent má Meta pixel, říká, že je kanál tady běžný, ne že by měl uživatel začít zítra.
- **Sázka jedné firmy** je nejzajímavější řádek. Ověř, zda ta firma roste rychleji než ostatní (odhady návštěvnosti od stejného dodavatele, nebo `adoption` u nástrojů pro vývojáře). Sázka plus rychlejší růst je rozbor, který spustit jako první.
- **Nedělá to nikdo** je volný pruh, nebo slepá ulička. Chybějící rodina stránek může být nevyužitá poptávka ve vyhledávání, nebo ji někdo zkusil a vzdal. Než to nazveš příležitostí, zkontroluj `sitemap-growth` nebo Wayback, zda rodina kdysi neexistovala a nebyla odstraněna, a zkontroluj objem vyhledávání.
- **Řádky s náborem předbíhají ostatní.** Konkurent, který dnes nabírá na SEO nebo partnerství, ukáže tyto rodiny stránek nebo programy za tři až šest měsíců.
- **Signály jsou Observed; strategie je Inferred.** „Má Meta pixel“ je Observed. „Inzeruje na Meta“ vyžaduje knihovnu reklam. „Reklamy na Meta pohánějí jejich růst“ vyžaduje plný rozbor.

## Přidej placené a ručně čtené sloupce

`compare` pokrývá to, co je zdarma a rychlé. Tyto sloupce přidej ručně nebo nástroji uživatele, označené zdrojem a datem:

| Sloupec | Zdroj |
|---|---|
| Odhad návštěvnosti a 12měsíční trend | Jeden dodavatel pro všechny firmy (DataForSEO, Semrush, Ahrefs nebo Similarweb) |
| Podíl nebrandového provozu a hlavní rodina stránek podle návštěvnosti | Stejný SEO nástroj |
| Aktivní reklamy podle sítě | `sc-ads` nebo odkazy do knihoven reklam z `ads` |
| Podíl hlasu v AI odpovědích | Tracker promptů z fáze 2, stejná sada promptů pro všechny |
| Ceny: vstupní cena, bezplatný tarif, trial | Stránka s ceníkem každé firmy, ve stejný den |
| Počet recenzí a hodnocení | `reviews` pro obchody s aplikacemi; G2, Capterra nebo Trustpilot ručně (v ČR i Heureka, Google recenze) |
| Positioning | `headline` z každého profilu, vedle sebe |

## Vyber, koho rozebrat

Seřaď konkurenty podle: tempa růstu (stejný dodavatel), počtu sázek `only_one`, které drží, a blízkosti ke kupujícímu uživatele. Doporuč jednu firmu k plnému rozboru a jedním řádkem řekni proč.

## Výstup Landscape

`teardowns/landscape/landscape.md`:

1. **Pole:** jeden řádek na firmu s titulkem, trendem návštěvnosti a otevřenými pozicemi
2. **Samozřejmosti:** co dělají všichni a co z toho uživateli chybí
3. **Sázky:** unikátní signály každé firmy a zda ta firma roste rychleji
4. **Volné pruhy:** co nedělá nikdo, každé ověřené proti poptávce ve vyhledávání a Wayback
5. **Kde je každý slabý:** hlavní stížnost nebo mezera u každé firmy (viz [weak-spots.md](weak-spots.md))
6. **Doporučení:** firma, kterou rozebrat jako první, a jedna mezera k uzavření tento měsíc, se skillem, který ji spustí
