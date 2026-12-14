# Hledání toho, co pohnulo křivkou

Fáze 7 v plném rozsahu. Nepotřebuje žádná nová data, jen dva soubory páteře, a běží přes `scripts/teardown.mjs moves`. Ukazuje, které kroky se shodovaly se zrychlením růstu. Nedokáže ukázat, které kroky ho způsobily.

## Obsah
- Vstupy
- Co skript počítá
- Čtení výstupu
- Matoucí faktory, které je třeba pojmenovat

---

## Vstupy

**`moves.csv`**, jeden řádek na každý datovaný krok:

| Sloupec | Hodnoty |
|---|---|
| `date` | `YYYY-MM-DD` (pokud je známý jen měsíc, použij 1. den měsíce) |
| `channel` | search, ai, paid, x, youtube, tiktok, instagram, linkedin, reddit, creators, sponsorship, pr, events, product-loop, referral, pricing, lifecycle, sales, infrastructure, hiring, launch |
| `kind` | launch, raise, founder-post, creator-video, ad-start, sponsorship, loop-first-seen, page-family, subdomain, tool-added, positioning-change, pricing-change, content-format, review-spike, reported-claim, hire |
| `move` | Jeden řádek: co se stalo |
| `reach` | Zhlédnutí, lajky nebo skóre, pokud jsou |
| `link` | URL důkazu |
| `evidence` | Observed nebo Inferred |

Hodnoty ve sloupcích `channel`, `kind` a `evidence` nech anglicky — skript s nimi pracuje jako s identifikátory.

**`traffic.csv`**: `month,visits,brand_searches`, jeden řádek na měsíc, od jednoho dodavatele pro celou řadu. Pokud `brand_searches` nemáš, nech ho prázdný. Prázdné buňky a chybějící měsíce se berou jako mezery, nikdy jako nula, a měsíc uvedený dvakrát je chyba.

## Co skript počítá

```bash
node scripts/teardown.mjs moves --moves moves.csv --traffic traffic.csv --out moves-vs-growth.csv
```

- **Růst:** meziměsíční změna návštěv (a brandových vyhledávání) v procentech.
- **Shluky:** krok do 42 dní od předchozího se připojí k jeho shluku. Zásluha jde shluku jako celku.
- **Nárůst na shluk:** průměrný růst za tři měsíce počínaje měsícem shluku minus průměr za tři měsíce předtím, v procentních bodech. Počítá se zvlášť pro návštěvy a brandová vyhledávání. Potřebuje všech šest měsíců: shluk blízko kteréhokoli konce řady nebo vedle mezery nedostane žádný nárůst místo částečného.
- **Hlavní shluky:** tři s největším nárůstem návštěv.
- **Vedoucí kanál:** pro každý kanál Spearmanova pořadová korelace mezi jeho měsíčním počtem kroků a růstem ve stejném měsíci, o měsíc později a o dva měsíce později. Při méně než 18 měsících dat nebo méně než 6 krocích v kanálu skript místo toho vrátí „too few to call“ (příliš málo na závěr).

Výstupem je JSON: `clusters`, `top` a `leading`. `--out` zapíše shluky i jako CSV.

## Čtení výstupu

- **Hlavní shluky:** pojmenuj každý krok v každém z nich. Nárůst je Observed, jako čísla. Tvrzení, že ho kroky způsobily, je Inferred.
- **Vedoucí kanál:** kanál, jehož aktivita koreluje s růstem o měsíc nebo dva později, je stopa, kterou stojí za to otestovat, ne zjištění. Měsíční data a překrývající se kroky z toho dělají slabý důkaz.
- **Návštěvy vs. brandová vyhledávání:**
  - Brandová vyhledávání rostou, návštěvy stojí → krok vytvořil poptávku, která dorazila jinou cestou (přímo, přes AI odpovědi, šeptandou).
  - Návštěvy rostou, brandová vyhledávání stojí → podívej se na nebrandové stránky ve vyhledávání nebo placené kanály.
  - Obojí roste → poptávka a její zachycení se pohnuly společně, což je typické po launchi nebo virálním momentu.
- **Vysoký dosah, žádný nárůst:** příspěvky nebo kampaně, které se široce rozšířily a ničím nepohnuly. Jsou dobrými kandidáty na seznam postupů k přeskočení.
- **Před vs. po inflexním bodu:** kroky, které začaly před ním, jsou silnějšími kandidáty než kroky, které začaly po něm a mohou být důsledkem růstu (větší rozpočet, víc lidí).

> U malých českých webů jsou měsíční odhady návštěvnosti od zahraničních dodavatelů často zašuměné nebo zaokrouhlené; skoky v řádu desítek procent mohou být artefaktem odhadu. Uveď to u každého nárůstu.

## Matoucí faktory, které je třeba pojmenovat

Každý report nárůstu vypíše ty, které platí:

- Investiční kolo nebo vlna v tisku ve stejných měsících
- Vzestup celé kategorie (zkontroluj křivky dvou srovnatelných firem od stejného dodavatele)
- Sezónnost (porovnej se stejným měsícem o rok dřív)
- Změna odhadu u dodavatele (náhlý skok u mnoha domén najednou)
- Přesun domény, redesign nebo velká migrace webu
