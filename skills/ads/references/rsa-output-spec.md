# Specifikace výstupu Google RSA

Když uživatel chce RSA (responzivní reklamy ve vyhledávání) pro Google Ads, výstup MUSÍ splňovat tyto limity platformy a strukturální požadavky. Nevypisuj žádnou RSA, která je porušuje.

**Sklik:** Pokud uživatel chce i reklamy pro Sklik (Seznam.cz), použij stejný postup (sestavy, vylučující slova, rozšíření), ale limity znaků a počty titulků/popisků si ověř v aktuální nápovědě Skliku — nepřebírej limity Google RSA automaticky.

## Tvrdé limity na jednu RSA (vynucuj před odpovědí)

- **Titulky:** přesně **15** na RSA, každý **≤ 30 znaků** (počítej znaky včetně mezer; písmena s diakritikou jsou jeden znak). Vypisuj jako `1. ... (NN znaků)`, aby si to čtenář mohl ověřit.
- **Popisky:** přesně **4** na RSA, každý **≤ 90 znaků**.
- **Cesty:** až 2 pole cesty, každé **≤ 15 znaků**.
- **Finální URL:** uvedená, https.
- **Připnutí:** všechny připnuté pozice uveď explicitně. Výchozí = nepřipnuto, pokud uživatel nežádá jinak.
- **Mantinel účtu:** Google povoluje **max. 3 RSA na reklamní sestavu**. Když uživatel chce víc než 3, seskup je podle reklamních sestav.

## Povinné doprovodné výstupy (vždy přilož k žádosti o RSA)

1. **Struktura reklamních sestav**, označená `Struktura reklamních sestav:` — vypiš každou sestavu s tématem, cílovými klíčovými slovy (typy shody) a tím, které RSA k ní patří.
2. **Seznam vylučujících klíčových slov**, označený `Vylučující klíčová slova:` — minimálně **8** položek, s rozlišením úrovně sestavy vs. kampaně.
3. **Sitelinky** (≥ 4), **Popisky (callouts)** (≥ 4, ≤25 znaků), **Strukturované úryvky**, pokud jsou relevantní.

## Zdravotnictví / compliance CFM (když produktový kontext ukazuje na brazilskou lékařskou praxi v pt-BR)

Pokud `.agents/product-marketing.md` ukazuje na brazilskou lékařskou praxi (regulovanou CFM), jsou v titulcích, popiscích, sitelincích a popiscích (callouts) **zakázané** tyto výrazy:

- Superlativy: `#1`, `melhor`, `o melhor`, `melhor do brasil`, `top`, `referência`
- Sliby výsledků: `garantido`, `garantia`, `cura`, `cura definitiva`, `100%`, `resultado garantido`, `livre da dor`
- Srovnávací tvrzení vůči jiným lékařům/klinikám

Používej neutrální formulace: `atendimento`, `consulta`, `avaliação`, `segunda opinião`, `agende sua consulta`, `tire suas dúvidas`. Geografický modifikátor (`Porto Alegre`, `POA`, `Zona Sul POA`) je povinný tam, kde zadání určuje region.

V ČR: reklama na zdravotní služby a léčiva podléhá zákonu č. 40/1995 Sb., o regulaci reklamy, a stavovským pravidlům (ČLK). Obdobně se vyhýbej superlativům, slibům vyléčení a srovnání s jinými lékaři; při pochybnostech doporuč právní kontrolu.

## POŘADÍ výstupu (povinné — vypisuj v tomto pořadí, aby se nic neuřízlo)

1. **Struktura reklamních sestav** (krátce)
2. **Vylučující klíčová slova** (≥8, POVINNÉ — vypiš PŘED RSA, aby nevypadla, když je výstup dlouhý)
3. **Sitelinky** (≥4)
4. **Popisky (callouts)** (≥4)
5. **RSA1, RSA2, RSA3** (největší sekce, naposled — bezpečné ji elegantně zkrátit)

## Šablona výstupu (povinný tvar)

```
Struktura reklamních sestav:
- AG1 [téma]: klíčová slova (typy shody) → RSA1, RSA2
- AG2 [téma]: ...

Vylučující klíčová slova:
  Úroveň kampaně:
    - <kw>
    - <kw>
    (≥4 zde)
  Úroveň reklamní sestavy:
    - AG1: <kw>, <kw>
    - AG2: <kw>, <kw>
    (≥4 další zde — CELKEM ≥8 položek)

Sitelinky (≥4):
  - <název (≤25)> | <popis1 (≤35)> | <popis2 (≤35)> | URL

Popisky (≥4, každý ≤25 znaků):
  - <popisek>

RSA1 — [název reklamní sestavy]
  Finální URL: https://...
  Cesta1: ...   Cesta2: ...
  Titulky (15, každý ≤30 znaků):
    1. <titulek> (NN znaků)
    ...
    15. <titulek> (NN znaků)
  Popisky (4, každý ≤90 znaků):
    1. <popisek> (NN znaků)
    ...
    4. <popisek> (NN znaků)
  Připnutí: H1=žádné; H2=žádné; ...   (nebo explicitní připnutí)

RSA2 — ...
RSA3 — ...
```

## Autokontrola před odpovědí

Než výstup odešleš, v duchu projdi tento checklist:

- [ ] Každá RSA má přesně 15 titulků a přesně 4 popisky.
- [ ] Každý titulek má ≤30 znaků; každý popisek ≤90 znaků. Počty znaků jsou vypsané.
- [ ] Seznam vylučujících klíčových slov je označený a má ≥8 položek.
- [ ] Struktura reklamních sestav je označená.
- [ ] Pokud jde o zdravotnictví (CFM): žádné zakázané superlativy/sliby výsledků; geografický modifikátor tam, kde je vyžadován; jazyk je pt-BR.

Pokud některá kontrola selže, před odpovědí přepiš. Neodevzdávej neúplné RSA.
