# Stav smyček a logování běhů

Idempotence je skutečná jen tehdy, když si smyčka mezi běhy pamatuje, co už udělala. Tato reference určuje, kde stav žije a jak logovat běhy — aby smyčky nejednaly dvakrát, neotravovaly stejné lidi a opakovaně nehlásily stejný problém.

## Kde stav žije

Stav každé smyčky ukládej do souboru v `.agents/loops/` — stejná konvence `.agents/`, jakou repo používá pro `product-marketing.md` a `listening-sources.md`. Jeden stavový soubor na smyčku:

```
.agents/loops/<loop-name>.json     # paměť smyčky
.agents/loops/<loop-name>.log      # log běhů, pouze připisování
```

Pokud tvůj plánovač nebo platforma nabízí vlastní úložiště pro deduplikaci/kurzor, použij raději ten — jde o trvalý stav, ne o konkrétní soubor. Nikdy nedrž stav jen v paměti; smyčka, která po restartu zapomene, se bude opakovat.

## Co ukládat

Stavový soubor obsahuje vše, co smyčka potřebuje, aby se neopakovala:

```json
{
  "loop": "churn-signal",
  "last_run": "2026-07-01T09:00:00Z",
  "cursor": "2026-06-30T23:59:59Z",        // vodoznak — zpracuj jen položky novější než tohle
  "handled": ["acct_1042", "acct_1077"],    // deduplikační klíče, na které už se reagovalo
  "cooldowns": {                             // entita -> čas, od kdy je znovu způsobilá
    "acct_1042": "2026-07-15T00:00:00Z"
  },
  "in_flight": ["exp_pricing_v3"],           // akce/testy, které právě běží
  "counters": { "acct_1042_attempts": 2 }    // např. počty pokusů v dunningu/win-backu
}
```

- **cursor / vodoznak** — nejvyšší značka toho, co už bylo zpracováno (časové razítko nebo poslední ID). Smyčka se dívá jen na položky za ní.
- **handled** — deduplikační klíče položek, na které už se reagovalo, aby je opakované běhy přeskočily.
- **cooldowns** — okna potlačení pro jednotlivé entity, abys nikoho neoslovil znovu uvnitř okna.
- **in_flight** — otevřené položky (běžící testy, aktivní zásahy), aby smyčka nespustila konfliktní akci.
- **counters** — počty pokusů, které řídí podmínky ukončení (např. „po 2 win-back e-mailech přestaň“).

Drž stav malý a pročišťuj ho: staré záznamy v `handled`/`cooldown` po uplynutí jejich okna odstraň.

## Vzory idempotence

- **Vodoznak**: zpracuj jen položky novější než `cursor`; `cursor` posuň na konci úspěšného běhu. Lze bezpečně spustit znovu — nic nezpracuje dvakrát.
- **Deduplikační množina**: než na položku zareaguješ, zkontroluj její klíč v `handled`; po akci ho přidej.
- **Mapa cooldownů**: před kontaktováním entity zkontroluj `cooldowns[entity]`; po kontaktu ho nastav.
- **Pojistka in-flight**: před spuštěním akce, která se nesmí překrývat (test, zásah), zkontroluj `in_flight`.

## Logování běhů

Po každém běhu připiš jeden řádek, ať smyčka jednala, nebo ne. Je to auditní stopa a detektor smyček pro parádu.

```
2026-07-01T09:00Z  checked=312  acted=2   note="2 účty nově ohrožené, zásahy připravené"
2026-07-02T09:00Z  checked=298  acted=0   note="bez akce"
2026-07-03T09:00Z  checked=305  acted=0   note="bez akce"
```

Loguj minimálně: časové razítko, kolik položek bylo zkontrolováno, na kolik se reagovalo a krátkou poznámku. Použij to k zodpovězení dvou otázek:
- **Je to smyčka pro parádu?** Pokud je týdny každý běh `acted=0` a nikomu nechybí — nebo jedná v každém běhu (znamení, že honí šum) — přehodnoť ji.
- **Jednala dvakrát?** Dva běhy reagující na stejnou entitu znamenají, že stav deduplikace/cooldownu nefunguje.

## Bezpečný reset a backfill

- Pro **reset** smyčky vymaž `cursor`/`handled` — ale `cooldowns` ponech, aby reset nezpůsobil spam lidem, které jsi nedávno kontaktoval.
- Při **prvním běhu** (stav ještě neexistuje) nastav vodoznak na „teď“, místo abys zpracoval celou historii — jinak obešleš každou historickou položku. Pokud backfill opravdu chceš, udělej nejdřív zkušební běh (zaloguj, co *by* udělal, nic nedělej) a respektuj cooldowny.
- Nikdy neukládej surové osobní údaje do stavu ani logů běhů — používej ID nebo hashe (viz `loop-guardrails.md`).

## Konec relace: rozhodnutí a poznatky

Stavový soubor brání smyčce, aby se opakovala. Nepomáhá ale zbytku týmu ani další relaci psaní poučit se z toho, co smyčka zjistila. Každý běh, který jednal, a každou ruční pracovní relaci nad smyčkou uzavři krátkým krokem na konci relace:

1. **Zapiš do logu běhů 1–3 rozhodnutí.** Rozhodnutí je něco, co mění další postup: „pozastavena reklamní sestava na výrazy konkurence do vzniku nové landing page“, „varianta B ponechána jako kontrolní“, „Reddit vyřazen ze zdrojů pro listening“. Rutinní běhy, které nic nezměnily, řádek s rozhodnutím nedostanou; „bez akce“ v logu stačí.
2. **Poznamenej otevřené položky**, které přecházejí do dalšího běhu (test, který ještě sbírá data, čekající schválení), do `in_flight` ve stavovém souboru, aby je další běh převzal a nezačínal znovu.
3. **Navrhni poznatky, které budou platit i příští čtvrtletí.** Pokud běh přinesl lekci, která by měla změnit budoucí koncepty nebo plány, navrhni řádek do tabulky **Learnings** v `.agents/product-marketing.md` (formát a pravidla povýšení jsou ve skillu **product-marketing**). Povyšuj jen lekce podložené dokončeným testem nebo vzorcem viděným ve dvou a více bězích či kampaních. Jednorázové výsledky zůstávají v logu běhů.
4. **Návrhy ukaž uživateli.** Poznatky jsou sdílený kontext, který čte každý skill, takže se přidávají po schválení, nikdy je tiše nezapisuje plánovaný běh.
5. **Vyřaď, co běh vyvrátil.** Pokud výsledek běhu odporuje aktivnímu poznatku, navrhni ho označit jako `retired` s uvedením důvodu.

Ukázka řádku logu běhů s rozhodnutími:

```
2026-10-15T09:00Z  checked=42  acted=3  note="obměněny 2 unavené reklamy; navržen 1 poznatek"
  decision: UGC reference ponechána jako kontrolní (CTR 1,9 % vs. 1,1 %, každá 6 800 zobrazení)
  decision: pozastaven koncept statického carouselu (3 kola, bez vítěze)
  learning-proposed: „Háčky s referencemi porážejí ukázky funkcí u studených publik na Metě“ (2 kampaně)
```

Log běhů zůstává úplným záznamem. Tabulka Learnings drží krátký seznam lekcí, které by měly formovat další práci.
